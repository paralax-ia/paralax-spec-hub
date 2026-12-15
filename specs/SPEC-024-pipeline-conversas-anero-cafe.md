---
spec_id: SPEC-024
title: "Pipeline de Vendas Automatizado nas Conversas do Agente Anero Café"
product:
  - anero-cafe-support
  - paralax-platform
capability: customer-relationship-management
scope: product-specific
bounded_context: "Atendimento, Varejo PF/Atacado B2B & Funil de Vendas Anero Café (Supporting Subdomain)"
origin_module: anero-cafe-support
target_repositories:
  - repo: paralax-ia/anero-cafe-support
    wave: 1
    role: ai-agent
  - repo: paralax-ia/argocd
    wave: 2
    role: gitops
prompts:
  - name: anero_cafe/pipeline_classifier
    target_repo: paralax-ia/anero-cafe-support
    file: anero_cafe/pipeline_rules.py
    symbol: DEFAULT_STAGE_CLASSIFICATION_PROMPT_TEMPLATE
    label: production
    description: "Prompt do classificador LLM especializado em avaliar a última interação da conversa e a sequência ordenada de estágios do CRM para decidir avanço, regressão ou manutenção de etapa no funil Anero café - atendimento."
status: COMPLETED
---

# SPEC-024: Pipeline de Vendas Automatizado nas Conversas do Agente Anero Café

> **Product:** `anero-cafe-support` | `paralax-platform`  
> **Business Capability:** `customer-relationship-management`  
> **Scope:** Product-Specific (Atendimento e Vendas Anero Café)  
> **Bounded Context:** Atendimento, Varejo PF/Atacado B2B & Funil de Vendas Anero Café (Supporting Subdomain)

## 1. Contexto e Motivação

Os agentes `customer-support-vehicles` (`SPEC-014`) e `paralax-support` já realizam a movimentação automática de cards no pipeline de vendas do CRM ao final de cada turno de atendimento usando classificação estruturada via LLM.

O agente `anero-cafe-support` ainda não possuía essa automação, exigindo atualização manual dos cards no pipeline **`Anero café - atendimento`** no CRM. Esta especificação estende o padrão consolidado para o `anero-cafe-support` de forma 12-Factor, controlada por variáveis de ambiente no `argocd`.

## 2. Escopo e Repositórios Afetados

### `paralax-ia/anero-cafe-support`
- [x] [Onda 1] Criar módulo `anero_cafe/pipeline_rules.py` com classificação autônoma via LLM (`classify_pipeline_stage_with_llm`, `sync_conversation_pipeline`, `get_ordered_pipeline_stages`, `resolve_current_stage_name`, `extract_last_interaction`, `build_stage_classification_prompt`, `parse_llm_classification_response`).
- [x] [Onda 1] Adicionar variáveis 12-Factor `ENABLE_SALES_PIPELINE` (default `False`) e `SALES_PIPELINE_NAME` (default `""`) em `anero_cafe/config.py`.
- [x] [Onda 1] Implementar `after_agent_pipeline_callback` em `anero_cafe/shared_libraries/callbacks.py` e conectá-lo ao `root_agent` em `anero_cafe/agent.py`.
- [x] [Onda 1] Adicionar suíte de testes unitários TDD em `tests/unit/test_pipeline_rules.py`.

### `paralax-ia/argocd`
- [x] [Onda 2] Declarar `ENABLE_SALES_PIPELINE: "true"` e `SALES_PIPELINE_NAME: "Anero café - atendimento"` em `prod/anero-cafe-support/patch-env.yaml`.

## 3. Contratos de Interface

### `paralax-ia/anero-cafe-support`
- **Configuração (`anero_cafe/config.py`):**
  - `ENABLE_SALES_PIPELINE: bool = False` (`validation_alias="ENABLE_SALES_PIPELINE"`)
  - `SALES_PIPELINE_NAME: str = ""` (`validation_alias="SALES_PIPELINE_NAME"`)
- **Callback (`anero_cafe/shared_libraries/callbacks.py`):**
  - `after_agent_pipeline_callback(callback_context: CallbackContext) -> None`: sincroniza o card da conversa via `crm_api.ensure_conversation_in_pipeline` e `crm_api.move_pipeline_item` quando `ENABLE_SALES_PIPELINE` está ativo e o LLM detecta mudança de estágio.
- **Regras de Pipeline (`anero_cafe/pipeline_rules.py`):**
  - `PipelineStageClassification` (Pydantic BaseModel): saída estruturada JSON do LLM contendo `previous_stage_name`, `target_stage_name`, `stage_changed`, `reason` e `custom_fields`.
  - Tolerância a falhas: exceções `CRMAPIError` e erros transitórios de LLM são logados como warning sem interromper a entrega da resposta ao cliente.

### `paralax-ia/argocd`
- **Manifesto (`prod/anero-cafe-support/patch-env.yaml`):**
  - `ENABLE_SALES_PIPELINE: "true"`
  - `SALES_PIPELINE_NAME: "Anero café - atendimento"`

### 3.1. Viabilidade Técnica e Compatibilidade de SDKs / APIs Externas
- **Dependências Externas / SDKs:** `paralax-evo-crm>=0.2.27` (`ensure_conversation_in_pipeline`, `move_pipeline_item`), `google-genai`, `google-adk`, `paralax-agents-common` (`get_langfuse`).
- **Protocolo e Modo de Execução:** Assíncrono (`async/await`) executado no `after_agent_callback` do ADK, utilizando Structured Outputs (`response_mime_type="application/json"`, `response_schema=PipelineStageClassification`).
- **Plano de Fallback Arquitetural:** Em caso de indisponibilidade do Langfuse, o classificador usa `DEFAULT_STAGE_CLASSIFICATION_PROMPT_TEMPLATE`. Em caso de erro do CRM ou LLM, o turno segue normalmente sem impactar o atendimento.

### 3.5. Governança de Prompts (SPEC-PROMPT-01)
- **Prompt:** `anero_cafe/pipeline_classifier`
- **Repositório:** `paralax-ia/anero-cafe-support`
- **Arquivo Local / Fallback:** `anero_cafe/pipeline_rules.py` (constante `DEFAULT_STAGE_CLASSIFICATION_PROMPT_TEMPLATE`)
- **Papel:** Classificador LLM de estágio do funil de atendimento e vendas da Anero Café (PF e B2B)
- **Idioma:** Estritamente em inglês
- **Variáveis:** `{{stages_list}}`, `{{previous_stage}}`, `{{last_interaction}}`
- **Ciclo Langfuse SSOT:** Criado como `draft` durante a execução da spec e promovido para `production` no fechamento (`Gate 5`).

## 4. Critérios de Aceitação (Gherkin)

- **Cenário 1: Feature flag desativada**
  - **Dado** que `ENABLE_SALES_PIPELINE` é `False`
  - **Quando** um turno de conversa é finalizado no `anero-cafe-support`
  - **Então** `after_agent_pipeline_callback` atua como no-op sem chamar o CRM nem o LLM.

- **Cenário 2: Avanço ou regressão automática de estágio**
  - **Dado** que `ENABLE_SALES_PIPELINE` é `True` e `SALES_PIPELINE_NAME` é `"Anero café - atendimento"`
  - **Quando** o cliente avança ou regride no funil durante a última interação
  - **Então** o card da conversa é garantido no pipeline do CRM e movido para o estágio decidido pelo LLM com justificativa em `notes` e metadados em `custom_fields`.

- **Cenário 3: Resiliência a erros do CRM**
  - **Dado** que o CRM retorna `CRMAPIError` durante a sincronização do pipeline
  - **Quando** `after_agent_pipeline_callback` é executado
  - **Então** o erro é registrado em log de warning e a resposta do agente ao cliente não é afetada.

## 5. Plano de Rollout e Compatibilidade

1. **Onda 1 (`anero-cafe-support`):** Merge do PR #66 e publicação de nova release SemVer (`minor`).
2. **Onda 2 (`argocd`):** Merge do PR #43 ativando `ENABLE_SALES_PIPELINE="true"` e `SALES_PIPELINE_NAME="Anero café - atendimento"` em produção.
3. **Fechamento (Gate 5):** Promoção do prompt `anero_cafe/pipeline_classifier` para `production` no Langfuse.
