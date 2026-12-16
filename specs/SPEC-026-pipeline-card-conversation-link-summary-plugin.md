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
prompts: []
status: APPROVED
---

# SPEC-026: Acesso à Conversa e Resumo no Card de Pipeline via Sistema de Plugins

> **Product:** `paralax-platform`  
> **Business Capability:** `customer-relationship-management`  
> **Scope:** Platform  
> **Bounded Context:** CRM (Supporting Subdomain)

## 1. Contexto e Motivação
Ao entrar em qualquer pipeline no CRM (`evo-ai-frontend-community`) e clicar em um card, a interface abre o modal de detalhes (`EditItemModal`), que não possui ação para acessar a conversa vinculada ao card — o link *"Abrir conversa"* fica oculto apenas no menu `⋮`. Além disso, o card no Kanban exibe apenas a última mensagem crua da conversa, não exibindo o resumo da conversa (`conversation_summary` / `summary` / `order_summary` / `notes`).

Para manter o núcleo community do CRM desacoplado e extensível para todos os clientes e pipelines, esta especificação adota a **arquitetura híbrida de plugins**:
1. Adicionar apenas dois pontos de extensão (`<PluginSlot>`) mínimos e oficiais no core do `evo-ai-frontend-community`.
2. Entregar o botão *"Abrir conversa"* (no modal de detalhes e no card) e a exibição do resumo da conversa no card através de um plugin isolado registrado via `registerPlugin`.

## 2. Escopo e Repositórios Afetados

### `paralax-ia/evo-ai-frontend-community`
- [ ] [Onda 1] Adicionar os novos `SlotId`s `pipeline.card.body` e `pipeline.itemModal.headerActions` em `src/plugin-host/types.ts`.
- [ ] [Onda 1] Montar `<PluginSlot id="pipeline.card.body" />` em `src/pages/Customer/Pipelines/PipelineKanban.tsx` e `<PluginSlot id="pipeline.itemModal.headerActions" />` em `src/components/pipelines/EditItemModal.tsx`.
- [ ] [Onda 1] Criar o plugin isolado `src/plugins/pipelineConversationPlugin.tsx` (registrado em `src/main.tsx`) contendo:
  - Botão *"Abrir conversa"* no cabeçalho do `EditItemModal` (navegando para `/conversations/:uuid` e fechando o modal).
  - Exibição do resumo da conversa no card do pipeline (resolvendo `custom_fields.conversation_summary` ➔ `custom_fields.summary` ➔ `custom_fields.order_summary` ➔ `item.notes`) e atalho rápido *"Abrir conversa"* no card.
- [ ] [Onda 1] Cobrir o plugin e os slots com testes unitários (`Vitest` / Testing Library).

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

### 3.1. Viabilidade Técnica e Compatibilidade de SDKs / APIs Externas
- **Dependências Externas / SDKs:** Nenhuma nova dependência. Reutiliza `src/plugin-host` (`PluginSlot`, `registerPlugin`) e `react-router-dom` (`useNavigate`).
- **Compatibilidade:** Totalmente retrocompatível; quando nenhum plugin está registrado nos novos slots, `<PluginSlot>` renderiza `null`.

### 3.5. Governança de Prompts (SPEC-PROMPT-01)
- **Prompts afetados:** Nenhum (`prompts: []`). Esta especificação atua exclusivamente na camada de interface de plugins do frontend do CRM, sem alterações em prompts ou instruções de agentes LLM.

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

## 5. Plano de Rollout e Compatibilidade
- Publicação em branch dedicada `feat/spec-026-pipeline-conversation-plugin` no repositório `evo-ai-frontend-community` com PR referenciando `Ref: SPEC-026`.
- Sem breaking changes para pipelines ou clientes existentes.
