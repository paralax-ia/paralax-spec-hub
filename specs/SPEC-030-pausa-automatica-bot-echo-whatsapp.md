---
spec_id: SPEC-030
title: "Pausa Automática do Agente por Echo do WhatsApp Business Oficial (Coexistence) com Reativação por Inatividade"
product:
  - paralax-platform
capability: omnichannel-messaging
scope: platform
bounded_context: "Omnichannel Messaging & Bot Orchestration (Supporting Subdomain)"
origin_module: paralax-evo-crm
target_repositories:
  - repo: paralax-ia/paralax-evo-crm
    wave: 1
    role: library
  - repo: paralax-ia/customer-support-vehicles
    wave: 2
    role: agent
  - repo: paralax-ia/duo-dermato-support
    wave: 2
    role: agent
  - repo: paralax-ia/anero-cafe-support
    wave: 2
    role: agent
  - repo: paralax-ia/paralax-support
    wave: 2
    role: agent
  - repo: paralax-ia/argocd
    wave: 3
    role: gitops
prompts: []
status: COMPLETED
---

# SPEC-030: Pausa Automática do Agente por Echo do WhatsApp Business Oficial (Coexistence) com Reativação por Inatividade

> **Product:** `paralax-platform`  
> **Business Capability:** `omnichannel-messaging`  
> **Scope:** Platform  
> **Bounded Context:** Omnichannel Messaging & Bot Orchestration (Supporting Subdomain)

## 1. Contexto e Motivação

Quando um atendente humano entra em uma conversa diretamente pelo aplicativo **WhatsApp Business no celular** (via **WhatsApp Cloud API Oficial / Coexistence**), a Meta envia o evento `smb_message_echoes` ao Evo CRM. O CRM registra a mensagem na conversa (`message_type: "outgoing"`, `sender: nil`, `content_attributes.whatsapp_echo_message: true`), mas **mantém o status da conversa em `pending`**. Como resultado, o agente de IA continua ativo e respondendo simultaneamente ao atendente humano, gerando respostas conflitantes para o cliente.

Esta especificação define uma solução **100% contida na camada própria da Paralax (`paralax-evo-crm` + `argocd`)**, **sem qualquer alteração de código** no `evo-ai-crm-community` nem no `evo-bot-runtime`:

1. No startup do agente (`register_in_crm=True`), o `paralax-evo-crm` registra automaticamente a rota de webhook `POST {prefix}/webhooks/crm-echo` no servidor FastAPI do agente e garante de forma idempotente o cadastro do Account Webhook (`message_created`) no CRM.
2. Ao receber um evento `message_created` com `content_attributes.whatsapp_echo_message == true`, o agente executa uma **validação estrita e fail-closed de propriedade do canal (`inbox_id`)**, garantindo que **nunca** altere o status de uma conversa pertencente a outro canal/bot.
3. Quando o canal pertence ao próprio agente e a conversa está `pending`, o agente altera o status no CRM para **`open`** (pausando o bot nativamente) e agenda no Redis uma **reativação automática por inatividade** (*sliding window*) que retorna a conversa para **`pending`** após `CRM_ECHO_PAUSE_TTL_SECONDS` sem novas mensagens do celular — desde que a conversa ainda esteja `open` (nunca reabrindo conversas já `resolved`).

### Decisões de Arquitetura (Approaches Avaliadas)
- **Escolhida — Rota de Webhook embutida em `paralax-evo-crm` com registro automático no startup:** Zero alteração no CRM e no `evo-bot-runtime`, zero novo microsserviço no cluster, reação imediata ao echo do celular e isolamento garantido por `inbox_id` via API do CRM.
- **Descartadas:**
  - *Alterar `evo-bot-runtime` ou `evo-ai-crm-community`:* Rejeitada por restrição explícita de não manter forks/customizações adicionais no ecossistema do CRM.
  - *Consulta sob demanda ao histórico do CRM antes de cada turno LLM:* Adiciona latência em toda mensagem de cliente e não pausa a conversa até o cliente enviar nova mensagem.
  - *Novo microsserviço central de automações:* Adiciona custo operacional de um novo deployment quando os próprios agentes já possuem FastAPI + `CRMAPIClient` + Redis via `paralax-evo-crm`.

---

## 2. Escopo e Repositórios Afetados

### paralax-ia/paralax-evo-crm
- [x] [Onda 1] Adicionar métodos no `CRMAPIClient` (`client.py`):
  - `ensure_account_webhook(account_id, url, subscriptions=["message_created"])` para registro/atualização idempotente via `GET/POST/PUT /api/v1/accounts/{account_id}/webhooks`.
  - `get_inbox_agent_bot(account_id, inbox_id)` consultando `GET /api/v1/accounts/{account_id}/inboxes/{inbox_id}/agent_bot`.
  - `get_conversation_status(account_id, conversation_id)` para verificar o status atual antes da reativação automática.
- [x] [Onda 1] Criar módulo dedicado `paralax/evo/crm/echo_pause.py` com:
  - Validador fail-closed de propriedade de canal (`InboxOwnershipValidator`) com cache curto por `inbox_id` (`CRM_ECHO_INBOX_CACHE_TTL_SECONDS`).
  - Handler do evento `message_created` (`EchoPauseHandler`) com filtro estrito (`message_type == "outgoing"`, `content_attributes.whatsapp_echo_message is True`, `conversation.status == "pending"`).
  - Gerenciador de timer de inatividade no Redis (`EchoPauseScheduler`) com *sliding window* (`crm_echo_pause:{account_id}:{conversation_id}`) e worker assíncrono de reativação (`open` ➔ `pending`).
- [x] [Onda 1] Integrar no `router.py` (quando `register_in_crm=True` e `CRM_ECHO_PAUSE_ENABLED=true`):
  - Registrar rota `POST {prefix}/webhooks/crm-echo`.
  - Executar `ensure_account_webhook` no startup do agente (junto à rotina de registro do bot).
  - Iniciar/encerrar o loop de monitoramento de expiração no ciclo de vida (`lifespan`) do FastAPI.
- [x] [Onda 1] Criar suíte completa de testes unitários TDD (`tests/unit/test_echo_pause.py`) com docstrings `Business Rule:` cobrindo todos os cenários de isolamento de canal, fail-closed, sliding window e reativação.

### paralax-ia/customer-support-vehicles
- [x] [Onda 2] Atualizar dependência `paralax-evo-crm` (`>=0.2.37`) via `uv lock --upgrade-package paralax-evo-crm && uv sync` para habilitar o registro automático do bot e do webhook de echo no startup do FastAPI (`POST {prefix}/webhooks/crm-echo`).
- [x] [Onda 2] Remover a chamada legada de registro do bot (`crm_register_bot.sh`) do `scripts/entrypoint.sh` (migrando o registro para o ciclo de startup do `paralax-evo-crm`).

### paralax-ia/duo-dermato-support
- [x] [Onda 2] Atualizar dependência `paralax-evo-crm` (`>=0.2.37`) via `uv lock --upgrade-package paralax-evo-crm && uv sync` para habilitar o registro automático do bot e do webhook de echo no startup do FastAPI (`POST {prefix}/webhooks/crm-echo`).
- [x] [Onda 2] Remover a chamada legada de registro do bot (`crm_register_bot.sh`) do `scripts/entrypoint.sh`.

### paralax-ia/anero-cafe-support
- [x] [Onda 2] Atualizar dependência `paralax-evo-crm` (`>=0.2.37`) via `uv lock --upgrade-package paralax-evo-crm && uv sync` para habilitar o registro automático do bot e do webhook de echo no startup do FastAPI (`POST {prefix}/webhooks/crm-echo`).
- [x] [Onda 2] Remover a chamada legada de registro do bot (`crm_register_bot.sh`) do `scripts/entrypoint.sh`.

### paralax-ia/paralax-support
- [x] [Onda 2] Atualizar dependência `paralax-evo-crm` (`>=0.2.37`) via `uv lock --upgrade-package paralax-evo-crm && uv sync` para habilitar o registro automático do bot e do webhook de echo no startup do FastAPI (`POST {prefix}/webhooks/crm-echo`).
- [x] [Onda 2] Remover a chamada legada de registro do bot (`crm_register_bot.sh`) do `scripts/entrypoint.sh`.

### paralax-ia/argocd
- [x] [Onda 3] Externalizar declarativamente nos manifestos dos agentes (12-Factor, proibido hardcode) **após** a migração dos agentes na Onda 2:
  - `CRM_ECHO_PAUSE_ENABLED` (`"true"` / `"false"`, default `"false"`).
  - `CRM_ECHO_PAUSE_TTL_SECONDS` (ex.: `"1800"` para 30 minutos).
  - `CRM_ECHO_INBOX_CACHE_TTL_SECONDS` (ex.: `"60"`).
  - `CRM_ECHO_WEBHOOK_BASE_URL` (URL interna do serviço do agente alcançável pelo CRM no cluster).

---

## 3. Contratos de Interface

### paralax-ia/paralax-evo-crm

#### 3.1.1. Variáveis de Ambiente (12-Factor — Sem Conflito com `mobile_handoff`)
| Variável | Tipo | Default | Descrição |
| :--- | :--- | :--- | :--- |
| `CRM_ECHO_PAUSE_ENABLED` | bool | `false` | Habilita o registro automático do webhook de echo e a pausa automática do bot. |
| `CRM_ECHO_PAUSE_TTL_SECONDS` | int | `1800` | Tempo de inatividade (em segundos) após o último echo do celular para retornar a conversa de `open` para `pending`. |
| `CRM_ECHO_INBOX_CACHE_TTL_SECONDS` | int | `60` | TTL do cache de mapeamento `inbox_id -> agent_bot` para evitar chamadas repetitivas ao CRM. |
| `CRM_ECHO_WEBHOOK_BASE_URL` | str | `""` | Base URL interna do agente para compor `{CRM_ECHO_WEBHOOK_BASE_URL}{prefix}/webhooks/crm-echo` no registro automático. |

#### 3.1.2. Endpoint HTTP do Agente
- **Rota:** `POST {prefix}/webhooks/crm-echo`
- **Payload esperado (Webhook nativo `message_created` do Evo CRM):**
  ```json
  {
    "event": "message_created",
    "message_type": "outgoing",
    "content_attributes": {
      "whatsapp_echo_message": true
    },
    "conversation": {
      "id": 1234,
      "status": "pending",
      "account_id": 1
    },
    "inbox": {
      "id": 42
    }
  }
  ```
- **Resposta:** Sempre `200 OK` com `{"status": "ignored", "reason": "..."}` ou `{"status": "paused", "conversation_id": 1234, "ttl_seconds": 1800}` para evitar retries desnecessários do CRM em eventos filtrados.

#### 3.1.3. Regra de Validação Fail-Closed de Propriedade do Canal (`InboxOwnershipValidator`)
Para um evento com `inbox.id = X`, o agente **SÓ** pode alterar o status da conversa se **TODAS** as condições abaixo forem verdadeiras:
1. `event == "message_created"` e `message_type == "outgoing"`.
2. `content_attributes.get("whatsapp_echo_message") is True`.
3. `inbox.id` e `conversation.id` estão presentes e válidos.
4. A consulta `GET /api/v1/accounts/{account_id}/inboxes/{inbox_id}/agent_bot` (ou seu valor em cache dentro de `CRM_ECHO_INBOX_CACHE_TTL_SECONDS`) retorna:
   - Um objeto `agent_bot` não nulo;
   - Vínculo `agent_bot_inbox` ativo (`status == "active"` ou `active == True`);
   - Identidade correspondente ao próprio agente: `agent_bot.id == self.agent_bot_id` (e, quando `outgoing_url` configurada, compatível com a URL do agente).
5. Em caso de **qualquer falha** na consulta à API do CRM (timeout, HTTP 4xx/5xx, JSON inválido), o validador retorna `False` (**fail-closed**) e **nunca** altera o status da conversa.

#### 3.1.4. Chave Redis e Reativação Automática (*Sliding Window*)
- **Chave Redis:** `crm_echo_pause:{account_id}:{conversation_id}`
- **Valor JSON:** `{"account_id": 1, "conversation_id": 1234, "inbox_id": 42, "agent_bot_id": 7, "expires_at": <epoch_ts>}`
- **Comportamento:**
  - Echo recebido com conversa `pending`: chama `toggle_conversation_status(..., status="open")` e grava/renova `expires_at = now + CRM_ECHO_PAUSE_TTL_SECONDS`.
  - Novo echo recebido enquanto a conversa já está `open` e existe pausa ativa do agente no Redis: **renova** `expires_at = now + CRM_ECHO_PAUSE_TTL_SECONDS` (*sliding window*).
  - Quando `now >= expires_at`: o worker consulta o status atual da conversa no CRM.
    - Se `status == "open"`: chama `toggle_conversation_status(..., status="pending")` e remove a chave do Redis.
    - Se `status != "open"` (ex.: `"resolved"`, `"snoozed"`, `"pending"`): **não altera o status** e remove a chave do Redis.

### paralax-ia/customer-support-vehicles
- [ ] [Onda 2] Atualizar dependência `paralax-evo-crm` (`>=0.2.36`) via `uv lock --upgrade-package paralax-evo-crm && uv sync` para habilitar o endpoint `POST {prefix}/webhooks/crm-echo`.

### paralax-ia/duo-dermato-support
- [ ] [Onda 2] Atualizar dependência `paralax-evo-crm` (`>=0.2.36`) via `uv lock --upgrade-package paralax-evo-crm && uv sync` para habilitar o endpoint `POST {prefix}/webhooks/crm-echo`.

### paralax-ia/anero-cafe-support
- [ ] [Onda 2] Atualizar dependência `paralax-evo-crm` (`>=0.2.36`) via `uv lock --upgrade-package paralax-evo-crm && uv sync` para habilitar o endpoint `POST {prefix}/webhooks/crm-echo`.

### paralax-ia/paralax-support
- [ ] [Onda 2] Atualizar dependência `paralax-evo-crm` (`>=0.2.36`) via `uv lock --upgrade-package paralax-evo-crm && uv sync` para habilitar o endpoint `POST {prefix}/webhooks/crm-echo`.

### paralax-ia/argocd
- Adicionar as env vars `CRM_ECHO_PAUSE_ENABLED`, `CRM_ECHO_PAUSE_TTL_SECONDS`, `CRM_ECHO_INBOX_CACHE_TTL_SECONDS` e `CRM_ECHO_WEBHOOK_BASE_URL` nos `ConfigMap` / `Deployment` dos agentes habilitados.

### 3.1. Viabilidade Técnica e Compatibilidade de SDKs / APIs Externas
- **Dependências Externas / SDKs:** `httpx`, `fastapi`, `redis>=5.0` (já presentes no `paralax-evo-crm`).
- **APIs do Evo CRM validadas no código-fonte:**
  - `POST/GET/PUT /api/v1/accounts/{account_id}/webhooks` (`config/routes.rb:341`).
  - `GET /api/v1/accounts/{account_id}/inboxes/{inbox_id}/agent_bot` (`app/controllers/api/v1/inboxes_controller.rb:152-160`).
  - `POST /api/v1/accounts/{account_id}/conversations/{conversation_id}/toggle_status` (já implementado em `CRMAPIClient.toggle_conversation_status`).
  - Payload `message_created` com `content_attributes.whatsapp_echo_message: true` (`app/services/whatsapp/conversation_sync_service.rb:261-286` e `app/models/message.rb:214-231`).
- **Estratégia de Spike (Onda 0):** Não necessária — todos os contratos do CRM foram verificados diretamente no código-fonte.

### 3.5. Governança de Prompts (SPEC-PROMPT-01)
- Nenhum prompt de LLM criado ou alterado nesta spec (`prompts: []`).

---

## 4. Critérios de Aceitação (Gherkin)

### Isolamento Estrito de Canal (Validação de Negócio Obrigatória)
- **Cenário 1: Canal pertencente a outro bot — nunca alterar status**
  - **Dado** que o agente está registrado no CRM com `agent_bot_id = 10`
  - **E** o canal `inbox_id = 99` está vinculado ao `agent_bot_id = 20` (outro agente)
  - **Quando** chega um webhook `message_created` com `whatsapp_echo_message: true` para `inbox_id = 99` e conversa `pending`
  - **Então** o agente deve retornar `200 OK` com `status = "ignored"`
  - **E** **não** deve chamar `toggle_conversation_status` nem gravar chave no Redis.

- **Cenário 2: Canal sem nenhum bot vinculado — nunca alterar status**
  - **Dado** que o canal `inbox_id = 55` não possui `agent_bot` vinculado (`data: null`)
  - **Quando** chega um webhook `message_created` com `whatsapp_echo_message: true` para `inbox_id = 55`
  - **Então** o agente deve retornar `200 OK` com `status = "ignored"`
  - **E** **não** deve chamar `toggle_conversation_status`.

- **Cenário 3: Canal com o mesmo bot, porém vínculo inativo/desabilitado — nunca alterar status**
  - **Dado** que o canal `inbox_id = 42` possui `agent_bot_id = 10`, mas `agent_bot_inbox` está inativo (`status: "inactive"`)
  - **Quando** chega um webhook `message_created` com `whatsapp_echo_message: true` para `inbox_id = 42`
  - **Então** o agente deve retornar `200 OK` com `status = "ignored"`
  - **E** **não** deve chamar `toggle_conversation_status`.

- **Cenário 4: Falha/timeout na consulta de propriedade do canal (Fail-Closed) — nunca alterar status**
  - **Dado** que a chamada `GET /inboxes/42/agent_bot` falha com timeout ou HTTP `500`
  - **Quando** chega um webhook `message_created` com `whatsapp_echo_message: true` para `inbox_id = 42`
  - **Então** o validador deve falhar fechado (fail-closed), registrar log de erro estruturado e retornar `200 OK` com `status = "ignored"`
  - **E** **não** deve chamar `toggle_conversation_status`.

- **Cenário 5: Payload malformado ou sem `inbox.id` / `conversation.id`**
  - **Dado** que chega um webhook `message_created` com `whatsapp_echo_message: true` sem `inbox.id` ou sem `conversation.id`
  - **Quando** o endpoint `/webhooks/crm-echo` processa o payload
  - **Então** deve retornar `200 OK` com `status = "ignored"` e **não** chamar a API do CRM.

- **Cenário 6: Mensagem no canal do agente que NÃO é echo do celular (bot, CRM web ou incoming)**
  - **Dado** que o canal `inbox_id = 42` pertence ao agente ativo (`agent_bot_id = 10`)
  - **Quando** chega um webhook `message_created` com `message_type: "incoming"`, ou `message_type: "outgoing"` sem `whatsapp_echo_message: true`
  - **Então** o agente deve retornar `200 OK` com `status = "ignored"` e **não** alterar o status da conversa.

### Pausa e Reativação Automática por Inatividade
- **Cenário 7: Echo do celular em conversa `pending` no canal do agente — pausa imediata**
  - **Dado** que o canal `inbox_id = 42` pertence ao agente ativo (`agent_bot_id = 10`) e `CRM_ECHO_PAUSE_TTL_SECONDS = 1800`
  - **Quando** chega um webhook `message_created` com `message_type: "outgoing"`, `whatsapp_echo_message: true` e `conversation.status: "pending"`
  - **Então** o agente deve chamar `toggle_conversation_status(conversation_id, status="open")`
  - **E** gravar a chave `crm_echo_pause:{account_id}:{conversation_id}` no Redis com expiração em 1800s.

- **Cenário 8: Novo echo do celular durante a pausa — renovação do TTL (Sliding Window)**
  - **Dado** que existe uma pausa ativa no Redis para a conversa `1234` (status `open`) no canal do agente
  - **Quando** chega um novo webhook `message_created` com `whatsapp_echo_message: true` para a mesma conversa
  - **Então** o agente **não** precisa chamar `toggle_conversation_status` novamente
  - **E** deve renovar `expires_at` no Redis para `now + CRM_ECHO_PAUSE_TTL_SECONDS`.

- **Cenário 9: Expiração do TTL com conversa ainda `open` — reativação automática**
  - **Dado** que a chave `crm_echo_pause:{account_id}:{conversation_id}` expirou (`now >= expires_at`)
  - **E** a consulta ao CRM confirma que a conversa `1234` ainda está com status `open`
  - **Quando** o worker de reativação executa
  - **Então** deve chamar `toggle_conversation_status(1234, status="pending")` e remover a chave do Redis.

- **Cenário 10: Expiração do TTL com conversa já `resolved` — não reabrir**
  - **Dado** que a chave `crm_echo_pause:{account_id}:{conversation_id}` expirou
  - **E** o atendente já marcou a conversa `1234` como `resolved` no CRM
  - **Quando** o worker de reativação executa
  - **Então** **não** deve chamar `toggle_conversation_status` e deve apenas remover a chave do Redis.

- **Cenário 11: Registro idempotente do webhook no startup do agente**
  - **Dado** que o agente inicia com `register_in_crm=True` e `CRM_ECHO_PAUSE_ENABLED=true`
  - **Quando** o webhook para `{CRM_ECHO_WEBHOOK_BASE_URL}{prefix}/webhooks/crm-echo` já existir na conta do CRM
  - **Então** o `CRMAPIClient` não deve criar duplicata (deve reutilizar/atualizar o registro existente garantindo `subscriptions: ["message_created"]`).

---

## 5. Plano de Rollout e Compatibilidade

1. **Onda 1 (`paralax-evo-crm`):** Implementar em branch dedicada com TDD (`just verify` 100% verde) o registro automático do bot (`BotRegistrationLifecycle`) e do webhook de echo (`EchoPauseLifecycle`), abrir PR e publicar versão **MINOR** no Artifact Registry. Como `CRM_ECHO_PAUSE_ENABLED` tem default `"false"`, a mudança é 100% retrocompatível.
2. **Onda 2 (Agentes):** Atualizar `paralax-evo-crm` (`>=0.2.37`) nos 4 agentes (`customer-support-vehicles`, `duo-dermato-support`, `anero-cafe-support`, `paralax-support`) e remover o registro legado de bot do `scripts/entrypoint.sh`.
3. **Onda 3 (`argocd`):** Somente após os agentes da Onda 2 estarem atualizados e publicados, habilitar `CRM_ECHO_PAUSE_ENABLED="true"` + `CRM_ECHO_PAUSE_TTL_SECONDS` nos manifestos do `argocd`.
