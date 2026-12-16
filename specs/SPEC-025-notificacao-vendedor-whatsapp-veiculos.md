---
spec_id: SPEC-025
title: "Notificação de Vendedor via WhatsApp no Transbordo de Leads (Brasília Automóveis)"
product:
  - customer-support-vehicles
  - paralax-platform
capability: customer-relationship-management
scope: product
bounded_context: "CRM & Transbordo de Atendimento (Supporting Subdomain)"
origin_module: customer-support-vehicles
target_repositories:
  - repo: paralax-ia/customer-support-vehicles
    wave: 1
    role: ai-agent
  - repo: paralax-ia/argocd
    wave: 1
    role: gitops
prompts:
  - name: vehicles/vehicle_search_agent_instruction
    target_repo: paralax-ia/customer-support-vehicles
    file: vehicles/prompts.py
    symbol: INSTRUCTION
    description: "Instrução de sistema do agente Brasília Automóveis atualizada para acionar transfer_to_mobile_attendant ao transferir leads para o vendedor"
status: IMPLEMENTED
---

# SPEC-025: Notificação de Vendedor via WhatsApp no Transbordo de Leads (Brasília Automóveis)

> **Product:** `customer-support-vehicles` | `paralax-platform`  
> **Business Capability:** `customer-relationship-management`  
> **Scope:** Product (adoção da capacidade de plataforma `SPEC-007` no agente Brasília Automóveis)  
> **Bounded Context:** CRM & Transbordo de Atendimento (Supporting Subdomain)  
> **Status:** IMPLEMENTED  
> **Referência de Plataforma:** `SPEC-007` (`paralax-evo-crm` — `transfer_to_mobile_attendant`)

---

## 1. Contexto e Motivação

A concessionária **Brasília Automóveis** não possui mais um operador exclusivo acompanhando continuamente a interface web do CRM. Atualmente, o agente `customer-support-vehicles` utiliza apenas `request_human_handoff`, que altera o status da conversa no CRM para `"open"` — o que faz com que leads aguardando atendimento (simulação de financiamento, dúvidas detalhadas sobre veículos, verificação de estoque ou pedido explícito de vendedor) fiquem sem aviso ativo no celular da equipe comercial.

### Abordagens Consideradas
1. **Abordagem 1 (Escolhida):** Reutilizar `transfer_to_mobile_attendant` já disponível no SDK `paralax-evo-crm>=0.2.26` (`SPEC-007`) diretamente no `customer-support-vehicles`, preservando a guarda de horário comercial (`out_of_office`) e configurando um único número de destino via variável de ambiente `ATTENDANT_PHONE_NUMBER` no `argocd`.
   - *Motivo:* Entrega imediata sem necessidade de release prévio na Onda 1 (`paralax-evo-crm`), reutilizando o contrato já validado em produção no `anero-cafe-support`.
2. **Abordagem 2 (Descartada neste ciclo):** Alterar previamente o cabeçalho de notificação em `paralax-evo-crm` (Onda 1) antes de integrar no agente (Onda 2).
   - *Motivo:* Adicionaria um ciclo extra de release no SDK apenas por ajuste cosmético no rótulo da notificação.

### Objetivos e Não-Objetivos
- **Objetivos:**
  - Notificar automaticamente um único número de WhatsApp de vendedor (`ATTENDANT_PHONE_NUMBER`) com resumo estruturado do lead sempre que ocorrer transbordo durante o horário comercial.
  - Preservar integralmente a regra de horário de expediente (`out_of_office`): fora do expediente, o agente não dispara notificação imediata nem abre a conversa, informando que a loja está fechada e oferecendo retorno no próximo dia útil.
  - Manter configuração 100% 12-Factor via variáveis de ambiente no `argocd` (`ENABLE_MOBILE_HANDOFF` e `ATTENDANT_PHONE_NUMBER`).
- **Não-Objetivos:**
  - Roteamento/rodízio entre múltiplos vendedores.
  - Alterações no SDK `paralax-evo-crm` nesta entrega.

---

## 2. Escopo e Repositórios Afetados

### paralax-ia/customer-support-vehicles
- [x] Expor configurações 12-Factor em `vehicles/config.py`:
  - `ATTENDANT_PHONE_NUMBER: str = Field(default="", validation_alias=AliasChoices("ATTENDANT_PHONE_NUMBER", "VEHICLES_ATTENDANT_PHONE_NUMBER"))`
  - `ENABLE_MOBILE_HANDOFF: bool = Field(default=True, validation_alias="ENABLE_MOBILE_HANDOFF")`
- [x] Implementar a tool `transfer_to_mobile_attendant` em `vehicles/tools/handoff.py`, com verificação prévia de `out_of_office` (mesma regra de negócio de `request_human_handoff`), fallback automático para `request_human_handoff` quando `ENABLE_MOBILE_HANDOFF=false` e delegação para `paralax.evo.crm.transfer_to_mobile_attendant`.
- [x] Registrar `transfer_to_mobile_attendant` na lista de tools do agente em `vehicles/agent.py` (e exportar em `vehicles/tools/__init__.py` se aplicável).
- [x] Atualizar `vehicles/prompts.py` (`INSTRUCTION`, estritamente em inglês) orientando o agente a utilizar `transfer_to_mobile_attendant` (com fallback `request_human_handoff`) nos cenários de transbordo para vendedor, informando o motivo (`reason`) e veículos de interesse (`items_of_interest`).
- [x] Criar/atualizar testes unitários em `tests/unit/tools/test_handoff.py` sob TDD com docstrings `Business Rule:`.

### paralax-ia/argocd
- [x] Adicionar as variáveis de ambiente `ENABLE_MOBILE_HANDOFF` (`"true"`) e `ATTENDANT_PHONE_NUMBER` no manifesto `prod/customer-support-v2-vehicles/patch-env.yaml`.
- [x] Garantir integridade dos manifestos com validação Kustomize / testes do repositório `argocd`.

---

## 3. Contratos de Interface

### paralax-ia/customer-support-vehicles

#### Configuração (`vehicles/config.py`)
```python
ATTENDANT_PHONE_NUMBER: str = Field(
    default="",
    validation_alias=AliasChoices(
        "ATTENDANT_PHONE_NUMBER",
        "VEHICLES_ATTENDANT_PHONE_NUMBER",
    ),
)
ENABLE_MOBILE_HANDOFF: bool = Field(
    default=True,
    validation_alias="ENABLE_MOBILE_HANDOFF",
)
```

#### Tool ADK (`vehicles/tools/handoff.py`)
```python
@observe(capture_input=False, capture_output=False)
async def transfer_to_mobile_attendant(
    ctx: ToolContext,
    action_type: str = "purchase",
    reason: str = "Customer requested salesperson assistance",
    items_of_interest: list[str] | None = None,
    target_phone_number: str | None = None,
) -> dict[str, Any]:
    """Transfers the lead to the dealership salesperson's WhatsApp with a structured summary."""
```
- **Regra de horário comercial:** Se `ctx.session.state.get("out_of_office")` for `True`, retorna `{"success": False, "out_of_office": True, "schedule_summary": ..., "message": ...}` sem chamar `sdk_transfer_to_mobile_attendant`.
- **Durante expediente:** Delega para `sdk_transfer_to_mobile_attendant(ctx=ctx, action_type=action_type, reason=reason, items_of_interest=items_of_interest, target_phone_number=target_phone_number, crm_api=crm_api, config=config)`.

### paralax-ia/argocd

#### Manifesto (`prod/customer-support-v2-vehicles/patch-env.yaml`)
```yaml
        - name: ENABLE_MOBILE_HANDOFF
          value: "true"
        - name: ATTENDANT_PHONE_NUMBER
          value: "<NUMERO_WHATSAPP_VENDEDOR>"
```
*(O número real em formato E.164 — ex.: `55619XXXXXXXX` — será preenchido conforme informado pelo operador antes do merge/deploy.)*

### 3.1. Viabilidade Técnica e Compatibilidade de SDKs / APIs Externas
- **Dependências Externas / SDKs:** `paralax-evo-crm>=0.2.26` já instalado em `customer-support-vehicles/pyproject.toml`, exportando `transfer_to_mobile_attendant`.
- **Protocolo e Modo de Execução:** Function Calling assíncrono via Google ADK + chamadas HTTP assíncronas ao `evo-crm` via sidecar Outbound Proxy (`http://localhost:5000`).
- **Limitações Conhecidas e Paridade de Recursos:**
  - [x] A API/SDK suporta chamadas de ferramentas (Function Calling) no modo especificado.
  - [x] O ciclo de vida da sessão, lock Redis (`crm_handoff:{id}`) e transição para `"open"` após entrega ao cliente já são suportados nativamente pelo SDK.
- **Plano de Fallback Arquitetural:** Em caso de falha na notificação `crm_api.notify_phone`, o SDK mantém resiliência, entrega confirmação ao cliente e registra a conversa no CRM sem quebrar o atendimento.

### 3.5. Governança de Prompts (SPEC-PROMPT-01)
- **Prompt:** `vehicles/vehicle_search_agent_instruction`
- **Repositório:** `paralax-ia/customer-support-vehicles`
- **Arquivo Local / Fallback:** `vehicles/prompts.py` (constante `INSTRUCTION`)
- **Papel:** Instrução de sistema do agente Brasília Automóveis
- **Idioma:** Estritamente em inglês
- **Ciclo Langfuse:** Atualização do fallback local + promoção concluída para `production` na **versão 32** (`vehicles/vehicle_search_agent_instruction`).

---

## 4. Critérios de Aceitação (Gherkin)

- **Cenário 1: Transbordo para vendedor durante o horário comercial**
  - **Dado** que a concessionária está aberta (`out_of_office = False`) e `ATTENDANT_PHONE_NUMBER` está configurado
  - **Quando** o cliente solicita atendimento de um vendedor (ex.: simulação de financiamento, detalhes indisponíveis ou negociação) e o agente aciona `transfer_to_mobile_attendant`
  - **Então** o SDK dispara a notificação estruturada para o WhatsApp configurado em `ATTENDANT_PHONE_NUMBER`, envia confirmação ao cliente, muda a conversa para `"open"` e ativa o lock de handoff no Redis.

- **Cenário 2: Tentativa de transbordo fora do horário comercial**
  - **Dado** que a concessionária está fechada (`out_of_office = True`)
  - **Quando** `transfer_to_mobile_attendant` é invocada
  - **Então** nenhuma notificação WhatsApp é enviada ao vendedor, o SDK não é chamado e a tool retorna `success = False` com `out_of_office = True` e orientação para oferecer retorno no próximo dia útil.

- **Cenário 3: Configuração 12-Factor no ArgoCD**
  - **Dado** o manifesto `prod/customer-support-v2-vehicles/patch-env.yaml`
  - **Quando** o deployment é renderizado via Kustomize
  - **Então** as variáveis `ENABLE_MOBILE_HANDOFF` e `ATTENDANT_PHONE_NUMBER` estão presentes no container `prod-customer-support-v2-vehicles`.

---

## 5. Plano de Rollout e Compatibilidade
1. Aprovação da `SPEC-025` (Gate 2) no `paralax-spec-hub`.
2. Implementação com TDD em `customer-support-vehicles` (branch `feat/spec-025-mobile-handoff`), validação `just verify` e abertura de PR.
3. Atualização do manifesto em `argocd` (branch `feat/spec-025-vehicles-mobile-handoff`) com o número de WhatsApp do vendedor e abertura de PR.
4. Promoção do prompt `vehicles/vehicle_search_agent_instruction` para `production` no Langfuse no fechamento da spec.
