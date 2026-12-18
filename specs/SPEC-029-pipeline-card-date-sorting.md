---
spec_id: SPEC-029
title: "Ordenação de Cards por Data nas Colunas do Pipeline via Sistema de Plugins"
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

# SPEC-029: Ordenação de Cards por Data nas Colunas do Pipeline via Sistema de Plugins

> **Product:** `paralax-platform`  
> **Business Capability:** `customer-relationship-management`  
> **Scope:** Platform  
> **Bounded Context:** CRM (Supporting Subdomain)

## 1. Contexto e Motivação

No Kanban de Pipelines do CRM (`evo-ai-frontend-community`), os cards de cada coluna (`PipelineStage`) são renderizados na ordem original retornada pela API (`filteredItemsByStage` em `src/pages/Customer/Pipelines/PipelineKanban.tsx`), aplicando apenas filtros (busca, responsável, status, período, etiqueta e prioridade) sem qualquer ordenação temporal.

À medida que novas conversas e mensagens chegam, os cards mais recentes são empurrados para a parte inferior de cada coluna, dificultando que o atendente identifique e responda às conversas ativas em tempo hábil.

### Abordagens Consideradas
- **Abordagem A (Controle nativo em `PipelineKanban.tsx`):** Implementar UI e lógica de ordenação diretamente no componente core do Kanban. Simples, porém acopla customizações de visualização ao núcleo community do CRM.
- **Abordagem B (Sistema de Plugins via `PluginSlot` — Escolhida):** Seguir o mesmo padrão arquitetural da [`SPEC-026`](./SPEC-026-pipeline-card-conversation-link-summary-plugin.md), adicionando apenas um ponto de extensão mínimo na toolbar do Pipeline (`pipeline.toolbar.actions`) e um gancho de ordenação de itens no `PipelineKanban.tsx`, enquanto o controle visual, a persistência da preferência (`localStorage` + `searchParams`) e a seleção de direção (*Mais recentes primeiro* ↔ *Mais antigos primeiro*) vivem em um plugin isolado (`src/plugins/pipelineSortPlugin.tsx`).

**Zero alterações no backend (`evo-ai-crm-community`):** O `PipelineItemSerializer` já serializa `conversation.last_activity_at`, `updated_at`, `entered_at` e `created_at` em cada `PipelineItem`.

## 2. Escopo e Repositórios Afetados

### `paralax-ia/evo-ai-frontend-community`
- [ ] [Onda 1] Adicionar o `SlotId` `pipeline.toolbar.actions` em `src/plugin-host/types.ts`.
- [ ] [Onda 1] Expor o contrato mínimo de ordenação no `src/pages/Customer/Pipelines/PipelineKanban.tsx`:
  - Montar `<PluginSlot id="pipeline.toolbar.actions" />` na barra superior do Kanban (ao lado do botão **Filtros**), fornecendo o contexto de ordenação (`pipelineId`, `sortDirection`, `setSortDirection`).
  - Aplicar a função pura `sortPipelineItems(items, sortDirection)` dentro de `filteredItemsByStage` para cada coluna, ordenando por `conversation.last_activity_at` com fallback em cascata `updated_at` ➔ `entered_at` ➔ `created_at` ➔ `0` e desempate determinístico por `id`.
- [ ] [Onda 1] Criar o plugin isolado `src/plugins/pipelineSortPlugin.tsx` (registrado em `src/main.tsx`) contendo:
  - Botão/seletor de ordenação com ícone `ArrowUpDown` alternando entre **Mais recentes primeiro** (`desc`, padrão ao ativar o plugin) e **Mais antigos primeiro** (`asc`).
  - Sincronização com `?sort=desc|asc` na URL (`searchParams`) e persistência em `localStorage` (chave `evo.pipeline.sortDirection`) para manter a preferência do atendente entre sessões.
- [ ] [Onda 1] Adicionar chaves de tradução i18n em `src/i18n/locales/{pt-BR,pt,en,es,fr,it}/pipelines.json`.
- [ ] [Onda 1] Cobrir a função pura `sortPipelineItems`, o plugin `pipelineSortPlugin` e a integração no `PipelineKanban` com testes unitários (`Vitest` / Testing Library).

## 3. Contratos de Interface

### `paralax-ia/evo-ai-frontend-community`

#### 3.1. Extensão do `SlotId` (`src/plugin-host/types.ts`)
```ts
export type SlotId =
  | ...
  | 'pipeline.toolbar.actions';
```

#### 3.2. Contexto do Slot e Tipo de Ordenação
```ts
export type PipelineSortDirection = 'default' | 'desc' | 'asc';

export interface PipelineToolbarSlotContext {
  pipelineId?: string;
  sortDirection: PipelineSortDirection;
  setSortDirection: (direction: PipelineSortDirection) => void;
}
```

#### 3.3. Regra de Resolução de Timestamp (`sortPipelineItems`)
Para cada `PipelineItem`, o timestamp de referência (em milissegundos epoch) é resolvido na seguinte ordem de precedência:
1. `item.conversation?.last_activity_at` (aceitando epoch em segundos, milissegundos ou string ISO-8601)
2. `item.updated_at`
3. `item.entered_at`
4. `item.created_at`
5. `0` (fallback seguro quando nenhum campo temporal está presente)

Regras de ordenação:
- `direction === 'default'`: preserva a ordem original retornada pela API (sem mutar o array).
- `direction === 'desc'`: maior timestamp primeiro (**mais recentes no topo**).
- `direction === 'asc'`: menor timestamp primeiro (**mais antigos no topo**).
- **Desempate determinístico:** quando dois cards possuem o mesmo timestamp, desempata por `String(a.id).localeCompare(String(b.id))`.
- **Imutabilidade:** `sortPipelineItems` nunca muta o array `items` recebido.

#### 3.4. Viabilidade Técnica e Compatibilidade de SDKs / APIs Externas
- **Dependências Externas / SDKs:** Nenhuma dependência nova. Reutiliza `@evoapi/design-system`, `lucide-react` (`ArrowUpDown`), `react-router-dom` (`useSearchParams`) e o `plugin-host` existente (`SPEC-026`).
- **Protocolo e Modo de Execução:** 100% client-side em memória sobre os itens já carregados por `GET /api/v1/pipelines/:id`.
- **Limitações Conhecidas e Paridade de Recursos:**
  - [x] `PipelineItemSerializer` já retorna `conversation.last_activity_at`, `updated_at`, `entered_at` e `created_at`.
  - [x] Não interfere no drag-and-drop entre colunas nem nos filtros existentes (`search`, `assignee`, `status`, `dateFrom`, `dateTo`, `label`, `priority`, `period`).
- **Estratégia de Spike (Onda 0):** Não aplicável (arquitetura de `PluginSlot` já validada em produção pela `SPEC-026`).
- **Plano de Fallback Arquitetural:** Caso o plugin não esteja registrado, `sortDirection` permanece `'default'` e o Kanban mantém o comportamento original sem regressão.

### 3.5. Governança de Prompts (SPEC-PROMPT-01)
Nenhum prompt de LLM criado ou alterado nesta spec (`prompts: []`).

## 4. Critérios de Aceitação (Gherkin)

- **Cenário 1: Ordenação padrão com cards mais recentes no topo ao abrir o Pipeline**
  - **Dado** que o `pipelineSortPlugin` está registrado e uma coluna possui cards com `conversation.last_activity_at` em datas distintas
  - **Quando** o atendente abre o Pipeline sem preferência prévia salva
  - **Então** o controle de ordenação é exibido na toolbar com estado *"Mais recentes primeiro"* (`desc`) e os cards de cada coluna são exibidos do mais recente no topo para o mais antigo na base.

- **Cenário 2: Alternância para mais antigos primeiro**
  - **Dado** que o atendente está visualizando o Pipeline ordenado do mais recente para o mais antigo (`desc`)
  - **Quando** ele alterna a ordenação para *"Mais antigos primeiro"* (`asc`)
  - **Então** todos os cards em cada coluna são reordenados do timestamp mais antigo para o mais recente, a URL é atualizada com `?sort=asc` e a preferência é salva em `localStorage`.

- **Cenário 3: Fallback temporal para leads sem conversa vinculada**
  - **Dado** que uma coluna contém um card do tipo lead sem `conversation` (`conversation` ausente/nulo) e outro card com `conversation.last_activity_at`
  - **Quando** a ordenação por data (`desc` ou `asc`) é aplicada
  - **Então** o card sem conversa utiliza o fallback `updated_at` ➔ `entered_at` ➔ `created_at` sem lançar erro e é posicionado corretamente em relação aos demais cards.

- **Cenário 4: Preservação de filtros e persistência entre recarregamentos**
  - **Dado** que o atendente selecionou a ordenação `asc` e aplicou filtros de busca ou responsável
  - **Quando** ele recarrega a página ou limpa os filtros ativos
  - **Então** a ordenação escolhida permanece preservada e aplicada sobre os cards filtrados de cada coluna.

## 5. Plano de Rollout e Compatibilidade

- **Versionamento SemVer:** `MINOR` em `evo-ai-frontend-community` (adição retrocompatível de `SlotId` e plugin isolado).
- **Compatibilidade:** 100% retrocompatível; sem migrações de banco ou alterações na API Rails (`evo-ai-crm-community`).
- **Rollout:** Implementação em Onda 1 (`evo-ai-frontend-community`) com TDD (`Vitest`), validação completa via `just verify` / `npm run test` + `npm run build` e entrega via PR + pipeline GitOps padrão.
