---
spec_id: SPEC-026
title: "Acesso à Conversa e Resumo no Card de Pipeline via Sistema de Plugins"
product:
  - paralax-platform
capability: customer-relationship-management
scope: platform
bounded_context: "CRM (Supporting Subdomain)"
origin_module: evo-ai-frontend-community
target_repositories:
  - repo: paralax-ia/evo-ai-frontend-community
    wave: 1
    role: frontend
  - repo: paralax-ia/anero-cafe-support
    wave: 2
    role: agent
  - repo: paralax-ia/customer-support-vehicles
    wave: 2
    role: agent
  - repo: paralax-ia/paralax-support
    wave: 2
    role: agent
  - repo: paralax-ia/evo-ai-crm-community
    wave: 3
    role: backend
prompts:
  - name: anero_cafe/pipeline_classifier
    target_repo: paralax-ia/anero-cafe-support
    file: anero_cafe/pipeline_rules.py
    symbol: DEFAULT_STAGE_CLASSIFICATION_PROMPT_TEMPLATE
    description: "Instrução do classificador de estágio de pipeline do Anero Café para extrair e manter `conversation_summary` em `custom_fields`."
  - name: vehicles/pipeline_classifier
    target_repo: paralax-ia/customer-support-vehicles
    file: vehicles/pipeline_rules.py
    symbol: DEFAULT_STAGE_CLASSIFICATION_PROMPT_TEMPLATE
    description: "Instrução do classificador de estágio de pipeline de Veículos para extrair e manter `conversation_summary` em `custom_fields`."
  - name: paralax/support/pipeline_classifier
    target_repo: paralax-ia/paralax-support
    file: support/pipeline_rules.py
    symbol: DEFAULT_STAGE_CLASSIFICATION_PROMPT_TEMPLATE
    description: "Instrução do classificador de estágio de pipeline do Suporte Paralax para extrair e manter `conversation_summary` em `custom_fields`."
status: MERGED
---

# SPEC-026: Acesso à Conversa e Resumo no Card de Pipeline via Sistema de Plugins

> **Product:** `paralax-platform`  
> **Business Capability:** `customer-relationship-management`  
> **Scope:** Platform  
> **Bounded Context:** CRM (Supporting Subdomain)

## 1. Contexto e Motivação
Ao entrar em qualquer pipeline no CRM (`evo-ai-frontend-community`) e clicar em um card, a interface abre o modal de detalhes (`EditItemModal`), que não possui ação para acessar a conversa vinculada ao card — o link *"Abrir conversa"* fica oculto apenas no menu `⋮`. Além disso, os cards entram no pipeline sem qualificação da demanda do lead: `ensure_conversation_in_pipeline` cria o card com o campo **"Observações"** (`item.notes`) vazio, e `move_pipeline_item` só era chamado em trocas de estágio enviando apenas `classification.reason` (motivo da troca de etapa), sem registrar o pedido, dúvida ou demanda do cliente.

Para manter o núcleo community do CRM desacoplado e extensível para todos os clientes e pipelines, esta especificação adota a **arquitetura híbrida de plugins** combinada à padronização da qualificação da demanda em `item.notes` (**"Observações"**) e `custom_fields.conversation_summary` em todos os agentes com progressão automática de pipeline:
1. **Onda 1 (`evo-ai-frontend-community`):** Adicionar apenas dois pontos de extensão (`<PluginSlot>`) mínimos e oficiais no core e entregar o botão *"Abrir conversa"* + exibição do resumo via plugin isolado (`registerPlugin`).
2. **Onda 2 (Agentes com progressão automática de pipeline):** Atualizar `anero-cafe-support`, `customer-support-vehicles` e `paralax-support` para incluir `conversation_summary` em `CUSTOM_FIELD_KEYS`, passar o conteúdo atual de `item.notes` ao classificador LLM para consolidação incremental e gravar a qualificação da demanda tanto em `notes` (**"Observações"**) quanto em `custom_fields.conversation_summary` — inclusive quando o card permanece no mesmo estágio (ex.: entrada no pipeline ou novas mensagens de qualificação).

## 2. Escopo e Repositórios Afetados

### `paralax-ia/evo-ai-frontend-community`
- [x] [Onda 1] Adicionar os novos `SlotId`s `pipeline.card.body` e `pipeline.itemModal.headerActions` em `src/plugin-host/types.ts`.
- [x] [Onda 1] Montar `<PluginSlot id="pipeline.card.body" />` em `src/pages/Customer/Pipelines/PipelineKanban.tsx` e `<PluginSlot id="pipeline.itemModal.headerActions" />` em `src/components/pipelines/EditItemModal.tsx`.
- [x] [Onda 1] Criar o plugin isolado `src/plugins/pipelineConversationPlugin.tsx` (registrado em `src/main.tsx`) contendo:
  - Botão *"Abrir conversa"* no cabeçalho do `EditItemModal` (navegando para `/conversations/:uuid` e fechando o modal).
  - Exibição do resumo da conversa no card do pipeline (resolvendo `custom_fields.conversation_summary` ➔ `custom_fields.summary` ➔ `custom_fields.order_summary` ➔ `item.notes`) e atalho rápido *"Abrir conversa"* no card.
- [x] [Onda 1] Cobrir o plugin e os slots com testes unitários (`Vitest` / Testing Library).

### `paralax-ia/anero-cafe-support`
- [x] [Onda 2] Incluir `"conversation_summary"` em `CUSTOM_FIELD_KEYS` em `anero_cafe/pipeline_rules.py` e aceitar `current_notes: str = ""` em `classify_pipeline_stage_with_llm` / `build_stage_classification_prompt`.
- [x] [Onda 2] Atualizar `DEFAULT_STAGE_CLASSIFICATION_PROMPT_TEMPLATE` (e sincronizar `anero_cafe/pipeline_classifier` no Langfuse) instruindo o LLM a consolidar em `custom_fields.conversation_summary` um resumo objetivo (1–2 frases em português) da demanda, pedido ou dúvida atual do cliente, preservando informações relevantes de `current_notes`.
- [x] [Onda 2] Atualizar `after_agent_pipeline_callback` (e `sync_conversation_pipeline`) para sincronizar `notes` (**"Observações"**) e `custom_fields.conversation_summary` via `move_pipeline_item` tanto na mudança de estágio quanto quando houver novo resumo/qualificação no mesmo estágio (evitando `PATCH` redundante quando nada mudou).
- [x] [Onda 2] Cobrir com testes unitários (`Business Rule:`) validando preenchimento de `notes` e `conversation_summary` na entrada/mesmo estágio, consolidação incremental e mudança de estágio.

### `paralax-ia/evo-ai-crm-community`
- [ ] [Onda 3] Adicionar `latest_notes_for(items)` em `app/serializers/pipeline_item_serializer.rb` (batch query sem N+1 sobre `pipeline_stage_movements`) e expor `:notes` em `PipelineItemSerializer.serialize` e `serialize_collection`.
- [ ] [Onda 3] Pré-carregar `notes_by_item = PipelineItemSerializer.latest_notes_for(active_items)` em `app/serializers/pipeline_serializer.rb` para manter `GET /api/v1/pipelines/:id` sem N+1.
- [ ] [Onda 3] Cobrir serialização de `notes` (unitária e batch) com testes RSpec.

### `paralax-ia/customer-support-vehicles`
- [x] [Onda 2] Incluir `"conversation_summary"` em `CUSTOM_FIELD_KEYS` em `vehicles/pipeline_rules.py` e aceitar `current_notes: str = ""` em `classify_pipeline_stage_with_llm` / `build_stage_classification_prompt`.
- [x] [Onda 2] Atualizar `DEFAULT_STAGE_CLASSIFICATION_PROMPT_TEMPLATE` (e sincronizar `vehicles/pipeline_classifier` no Langfuse) instruindo o LLM a consolidar em `custom_fields.conversation_summary` um resumo objetivo (1–2 frases em português) da demanda, interesse ou negociação do cliente, preservando informações relevantes de `current_notes`.
- [x] [Onda 2] Atualizar `after_agent_pipeline_callback` (e `sync_conversation_pipeline`) para sincronizar `notes` (**"Observações"**) e `custom_fields.conversation_summary` via `move_pipeline_item` tanto na mudança de estágio quanto quando houver novo resumo/qualificação no mesmo estágio (evitando `PATCH` redundante quando nada mudou).
- [x] [Onda 2] Cobrir com testes unitários (`Business Rule:`) validando preenchimento de `notes` e `conversation_summary` na entrada/mesmo estágio, consolidação incremental e mudança de estágio.

### `paralax-ia/evo-ai-crm-community`
- [ ] [Onda 3] Adicionar `latest_notes_for(items)` em `app/serializers/pipeline_item_serializer.rb` (batch query sem N+1 sobre `pipeline_stage_movements`) e expor `:notes` em `PipelineItemSerializer.serialize` e `serialize_collection`.
- [ ] [Onda 3] Pré-carregar `notes_by_item = PipelineItemSerializer.latest_notes_for(active_items)` em `app/serializers/pipeline_serializer.rb` para manter `GET /api/v1/pipelines/:id` sem N+1.
- [ ] [Onda 3] Cobrir serialização de `notes` (unitária e batch) com testes RSpec.

### `paralax-ia/paralax-support`
- [x] [Onda 2] Incluir `"conversation_summary"` em `CUSTOM_FIELD_KEYS` em `support/pipeline_rules.py` e aceitar `current_notes: str = ""` em `classify_pipeline_stage_with_llm` / `build_stage_classification_prompt`.
- [x] [Onda 2] Atualizar `DEFAULT_STAGE_CLASSIFICATION_PROMPT_TEMPLATE` (e sincronizar `paralax/support/pipeline_classifier` no Langfuse) instruindo o LLM a consolidar em `custom_fields.conversation_summary` um resumo objetivo (1–2 frases em português) da demanda, dúvida ou qualificação do lead, preservando informações relevantes de `current_notes`.
- [x] [Onda 2] Atualizar `after_agent_pipeline_callback` (e `sync_conversation_pipeline`) para sincronizar `notes` (**"Observações"**) e `custom_fields.conversation_summary` via `move_pipeline_item` tanto na mudança de estágio quanto quando houver novo resumo/qualificação no mesmo estágio (evitando `PATCH` redundante quando nada mudou).
- [x] [Onda 2] Cobrir com testes unitários (`Business Rule:`) validando preenchimento de `notes` e `conversation_summary` na entrada/mesmo estágio, consolidação incremental e mudança de estágio.

### `paralax-ia/evo-ai-crm-community`
- [ ] [Onda 3] Adicionar `latest_notes_for(items)` em `app/serializers/pipeline_item_serializer.rb` (batch query sem N+1 sobre `pipeline_stage_movements`) e expor `:notes` em `PipelineItemSerializer.serialize` e `serialize_collection`.
- [ ] [Onda 3] Pré-carregar `notes_by_item = PipelineItemSerializer.latest_notes_for(active_items)` em `app/serializers/pipeline_serializer.rb` para manter `GET /api/v1/pipelines/:id` sem N+1.
- [ ] [Onda 3] Cobrir serialização de `notes` (unitária e batch) com testes RSpec.

## 3. Contratos de Interface

### `paralax-ia/evo-ai-frontend-community`
- **`SlotId` (`src/plugin-host/types.ts`):**
  - `'pipeline.card.body'`: recebe `componentProps = { item: PipelineItem; pipeline?: Pipeline; stage?: PipelineStage; onOpenConversation?: (uuid: string) => void }`.
  - `'pipeline.itemModal.headerActions'`: recebe `componentProps = { item: PipelineItem; onClose?: () => void; onOpenConversation?: (uuid: string) => void }`.
- **Resolução do resumo da conversa (`resolveConversationSummary(item: PipelineItem): string | null`):**
  1. `item.custom_fields?.conversation_summary`
  2. `item.custom_fields?.summary`
  3. `item.custom_fields?.order_summary`
  4. `item.notes`
  - Retorna `null` se nenhum campo possuir texto não-vazio após `.trim()`.

### `paralax-ia/anero-cafe-support`, `paralax-ia/customer-support-vehicles`, `paralax-ia/paralax-support`
- **Contrato de `notes` ("Observações") e `custom_fields`:**
  - Chave canônica: `conversation_summary: str` (resumo objetivo de 1–2 frases em português descrevendo o pedido, dúvida ou demanda do cliente, consolidando `current_notes` quando já existir).
  - Deve estar presente na tupla `CUSTOM_FIELD_KEYS` de `pipeline_rules.py` de cada agente para não ser descartada no filtro de metadados.
  - **Sincronização de `item.notes` ("Observações"):**
    - Quando `stage_changed` for `True` **ou** `conversation_summary` for não-vazio e diferente do `item.notes` atual (comparação normalizada com `.strip()`), o agente deve chamar `crm_api.move_pipeline_item(...)` usando o `target_stage.id` (se houve troca de etapa) ou o `item.pipeline_stage_id` atual (se permaneceu na mesma etapa).
    - O parâmetro `notes` enviado ao CRM deve receber `conversation_summary` (usando `classification.reason` apenas como fallback caso `conversation_summary` venha vazio em uma troca de estágio).
    - Se nem o estágio nem o resumo mudaram, nenhuma chamada `PATCH` redundante deve ser enviada ao CRM.

### `paralax-ia/evo-ai-crm-community`
- **Contrato de `PipelineItemSerializer.serialize`:**
  - Deve retornar a chave `:notes` (`String | nil`) preenchida com o `notes` do `PipelineStageMovement` mais recente do item (quando presente).
  - Em coleções (`serialize_collection` e `PipelineSerializer`), deve utilizar batch loading via `PipelineItemSerializer.latest_notes_for(items)` em uma única consulta SQL (`DISTINCT ON (pipeline_item_id)` ordenado por `created_at DESC, id DESC`), evitando queries N+1.

### 3.1. Viabilidade Técnica e Compatibilidade de SDKs / APIs Externas
- **Dependências Externas / SDKs:** Nenhuma nova dependência. `paralax-evo-crm` já envia `notes` e `custom_fields` em `move_pipeline_item` e aceita `notes` via `ConfigDict(extra="allow")` no `PipelineItem`. O backend Rails já persiste `notes` em `stage_movements` via `persist_notes`, bastando projetá-lo em `PipelineItemSerializer` para fechar o ciclo de leitura no `EditItemModal` e nos agentes.
- **Compatibilidade:** Totalmente retrocompatível; quando nenhum plugin está registrado nos novos slots, `<PluginSlot>` renderiza `null`.

### 3.5. Governança de Prompts (SPEC-PROMPT-01)
- **Prompt 1:** `anero_cafe/pipeline_classifier`
  - **Repositório:** `paralax-ia/anero-cafe-support`
  - **Arquivo Local / Fallback:** `anero_cafe/pipeline_rules.py` (`DEFAULT_STAGE_CLASSIFICATION_PROMPT_TEMPLATE`)
  - **Papel:** Classificador de estágio de pipeline e extração de `custom_fields` (incluindo `conversation_summary`)
  - **Idioma:** Estritamente em inglês (instruindo saída do resumo em português para o operador do CRM)
- **Prompt 2:** `vehicles/pipeline_classifier`
  - **Repositório:** `paralax-ia/customer-support-vehicles`
  - **Arquivo Local / Fallback:** `vehicles/pipeline_rules.py` (`DEFAULT_STAGE_CLASSIFICATION_PROMPT_TEMPLATE`)
  - **Papel:** Classificador de estágio de pipeline e extração de `custom_fields` (incluindo `conversation_summary`)
  - **Idioma:** Estritamente em inglês
- **Prompt 3:** `paralax/support/pipeline_classifier`
  - **Repositório:** `paralax-ia/paralax-support`
  - **Arquivo Local / Fallback:** `support/pipeline_rules.py` (`DEFAULT_STAGE_CLASSIFICATION_PROMPT_TEMPLATE`)
  - **Papel:** Classificador de estágio de pipeline e extração de `custom_fields` (incluindo `conversation_summary`)
  - **Idioma:** Estritamente em inglês

## 4. Critérios de Aceitação (Gherkin)
- **Cenário 1: Acessar a conversa a partir do modal de detalhes do card**
  - **Dado** um card de pipeline vinculado a uma conversa com `conversation.uuid`
  - **Quando** o usuário clicar no card (abrindo o `EditItemModal`) e clicar no botão "Abrir conversa"
  - **Então** o modal deve fechar e a aplicação deve navegar para `/conversations/<uuid>`.

- **Cenário 2: Acessar a conversa diretamente pelo atalho no card do pipeline**
  - **Dado** um card de pipeline vinculado a uma conversa com `conversation.uuid`
  - **Quando** o usuário clicar no atalho "Abrir conversa" no card
  - **Então** a aplicação deve navegar para `/conversations/<uuid>` sem abrir o modal de edição do card.

- **Cenário 3: Exibir o resumo da conversa no card do pipeline**
  - **Dado** um card de pipeline que possua resumo em `custom_fields.conversation_summary`, `custom_fields.summary`, `custom_fields.order_summary` ou `notes`
  - **Quando** o card for renderizado no Kanban
  - **Então** o plugin deve exibir o bloco de resumo da conversa no corpo do card.

- **Cenário 4: Card de lead sem conversa vinculada**
  - **Dado** um card de pipeline do tipo `contact` (`conversation` ausente ou sem `uuid`)
  - **Quando** o card ou o modal de detalhes for renderizado
  - **Então** o botão "Abrir conversa" não deve ser exibido.

- **Cenário 5: Agentes com progressão automática qualificam a demanda em `Observações` (`notes`) e `conversation_summary`**
  - **Dado** uma interação atendida por `anero-cafe-support`, `customer-support-vehicles` ou `paralax-support` com `ENABLE_SALES_PIPELINE=true`
  - **Quando** o classificador de pipeline avaliar a conversa (mesmo que o card permaneça no estágio inicial sem mudar de etapa)
  - **Então** `notes` ("Observações") e `custom_fields["conversation_summary"]` devem ser atualizados no CRM com o resumo consolidado da demanda do cliente e exibidos automaticamente no card do Kanban.

- **Cenário 6: Consolidação incremental sem chamadas redundantes**
  - **Dado** um card de pipeline que já possui `notes` preenchido
  - **Quando** o cliente envia uma nova mensagem que não altera nem o estágio nem a qualificação da demanda
  - **Então** o agente não deve disparar chamada `PATCH` redundante ao CRM.

## 5. Plano de Rollout e Compatibilidade
- **Onda 1:** `evo-ai-frontend-community` (`feat/spec-026-pipeline-conversation-plugin`, PR #6).
- **Onda 2:** Atualização dos 3 agentes (`anero-cafe-support`, `customer-support-vehicles`, `paralax-support`) com sincronização `draft` ➔ `production` dos 3 prompts no Langfuse SSOT ao concluir a spec.
