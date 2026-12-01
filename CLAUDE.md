# Release Notes — Mapa do Projeto

Projeto: gerador/publicador de release notes da Naja.
Arquivo versionado: `index.html` (frontend). Os workflows n8n são gerenciados diretamente na instância e não estão no repositório (`.gitignore` cobre `*.json`).

> **Regra de manutenção:** sempre que qualquer arquivo do projeto for alterado, atualizar este `CLAUDE.md` imediatamente — linhas, funções, nós ou seções afetadas. O mapa deve refletir o estado atual do código. Não espere ser solicitado.

---

## index.html (1237 linhas; os números de linha das tabelas HTML/JS abaixo estão aproximados — use as funções como referência)

### CSS (L9–L509)

| Seção | Linhas | O que contém |
|---|---|---|
| CSS Variables (`:root`) | L11–L38 | Todas as variáveis de cor, radius, shadow |
| Header | L51–L93 | `.header-text`, `.logo-wrap` |
| Card | L94–L130 | `.card`, `.card-title`, `.step-num` |
| Form | L131–L187 | `.field-group`, `.select-wrapper`, `.step-row` |
| Buttons | L188–L249 | `.btn`, `.btn-primary`, `.btn-success`, `.btn-secondary`, `.spinner` |
| Tabs | L250–L279 | `.tabs`, `.tab-btn`, `.tab-panel` |
| Editor | L280–L326 | `.editor-toolbar`, `.editor-label`, `.version-badge`, `.editor-meta` |
| Preview / Toggle | L327–L398 | `.preview-toolbar`, `.view-toggle`, `.toggle-btn`, `.html-preview-wrap`, `iframe` |
| Alerts | L399–L415 | `.alert`, `.alert-success`, `.alert-error`, `.alert-warning` |
| Status Grid | L416–L439 | `.status-grid`, `.status-item`, `.status-dot` (estados: ok/fail/loading) |
| Misc | L440–L466 | `.divider`, `.action-row`, `.char-count`, `.spinner-inline` |
| Comunicado Google Chat | após Misc | `.enc-hint`, `.chat-preview-wrap`, `.chat-bubble` (prévia estilo chat), `.enc-empty` |

### HTML (L512–L639)

| Elemento | Linhas | IDs relevantes |
|---|---|---|
| Header | L515–L524 | — |
| **Card 1** — Seleção | L526–L561 | `card-select`, `app-select`, `version-select`, `btn-gerar` ("Carregar release notes"), `spinner-versoes`, `spinner-gerar`, `alert-select` |
| Opções de app (pastas do ClickUp; o webhook de versões lista as lists da pasta) | L544–L549 | values: `901318416890` (Naja Core), `901318780002` (Serviços Delphi), `901318321791` (C#), `1400690000002908` (Naja Core Web), `901318416922` (Web (rails)). Opções com `data-supabase="false"` (Serviços Delphi, C#, Naja Core Web, Web (rails)) não gravam no Supabase — só Google Chat + descrição no ClickUp |
| **Card 2** — Editor | L561–L618 | `card-editor`, `version-label`, `char-count`, `btn-publicar`, `spinner-publicar`, `alert-editor` |
| Abas do editor | L574–L577 | tab "Texto do release notes" / "Comunicado por cliente (Google Chat)" |
| Preview iframe | L594–L597 | `html-preview`, `preview-placeholder`, `preview-frame` |
| Textarea (editor) | L600 | `editor` |
| Painel comunicado GChat | após `tab-rn` | `tab-enc`, toggle `btn-chat-preview`/`btn-chat-code`, botão "Restaurar texto padrão", `chat-preview`, textarea `chat-editor` |
| Ações do card 2 | após os dois `tab-panel` (visíveis nas duas abas) | `action-row` (`btn-publicar`, `btn-rascunho`, `btn-forcar`, Cancelar), `alert-editor` |
| **Card 3** — Confirmação | L620–L638 | `card-confirm`, `alert-publicacao`, `alert-icon`, `alert-msg` |
| Status integrações | L630–L632 | `status-supabase`, `status-movidesk` (ClickUp), `status-gchat` |

### JavaScript (L643–L1007)

| Função / Constante | Linhas | O que faz |
|---|---|---|
| `WEBHOOK_VERSOES` | L644 | URL do webhook para buscar versões por `list_id` |
| `WEBHOOK_GERAR` | L645 | URL do webhook para gerar o release notes |
| `WEBHOOK_RASCUNHO` | junto às constantes | URL do webhook `salvar-rascunho-release-notes` |
| `WEBHOOK_IMAGEM` | junto às constantes | URL do webhook `upload-imagem-release-notes` |
| `WEBHOOK_PUBLICAR` | L646 | URL do webhook para publicar |
| `onAppChange()` | L650–L696 | Carrega versões no select ao trocar aplicação; chama `WEBHOOK_VERSOES` |
| `trocarAba(aba, event)` | L697–L702 | Alterna entre as abas do editor |
| `gerarReleaseNotes(force)` | L703–L754 | Chama `WEBHOOK_GERAR` com `{task_id, version, force}`. `force=false` (btn-gerar, card 1): n8n devolve o texto já salvo na descrição da lista (`existing: true`) ou gera um novo. `force=true` (`btn-forcar` "Gerar novo texto", no `action-row` do card 2, pede confirmação se o editor tem texto): sempre gera novo. Preenche editor/preview; chama `gerarEncaminhamentos()` |
| `montarMensagemChat(tasks, version)` + helpers `textoRnTarefa`, `classificacaoTarefa`, const `BLOCO_TODOS` | após `gerarReleaseNotes` | Monta a mensagem do Google Chat em formato sóbrio (sem linhas divisórias; emojis só em 🟢 Melhorias / 🔴 Correções): cabeçalho `*Release Notes X*`, data, resumo; depois `*CLIENTE*` (tag `c:`) → `_Módulo_` + linha em branco → `🟢 *Melhorias:*` (sempre primeiro) / `🔴 *Correções:*` → itens `•`. Cada item = `texto_rn` da tarefa (fallback: título), sem link. Tarefas sem tag `c:` vão no bloco "Liberações que envolvem todos os clientes", que aparece por último |
| `ORDEM_MODULOS` / `normalizarModulo` / `compararModulos` | junto a `BLOCO_TODOS` | Ordem fixa dos módulos no comunicado (operacionais → administrativos: Agenda, Atendimento, Mapa de Atendimento, PEP, Laudo Médico, Centro Cirúrgico, Unidade de Internação, Faturamento, Financeiro, Estoque, Compras, CRM, Nota Fiscal, Naja BI). Comparação ignora acento/maiúsculas; módulos fora da lista vêm depois em ordem alfabética e "Geral" por último |
| `gerarEncaminhamentos(tasks, version)` | idem | Preenche `chat-editor` com `montarMensagemChat` e atualiza a prévia |
| `restaurarMensagemChat()` | idem | Descarta edições (com confirmação) e remonta a mensagem |
| `chatToHtml(text)` / `syncChatPreview()` / `setChatViewMode(mode)` | idem | Prévia com a formatação do GChat (`*negrito*`, `_itálico_`, `~tachado~`, código, links `<url\|texto>`) e alternância prévia/edição |
| `publicar()` | L801–L860 | Chama `WEBHOOK_PUBLICAR`; envia `content` (HTML para Supabase), `text` (plain text para ClickUp), `mensagem_gchat` (texto do `chat-editor`) e `salvar_supabase` (false quando a opção do `app-select` tem `data-supabase="false"`; nesse caso o status Supabase mostra "não se aplica"); bloqueia se o comunicado estiver vazio; atualiza status indicators |
| `salvarRascunho()` | ver `index.html` (antes de `setStatus`) | Botão `btn-rascunho` (card 2): POST em `WEBHOOK_RASCUNHO` `{task_id, version, text}`; grava só na descrição da list do ClickUp, sem Supabase/GChat |
| `inserirImagens(files)` / `inserirNoEditor(trecho)` | antes de `setStatus` | Upload de imagens (botão `btn-imagem`, Ctrl+V no documento, drag-and-drop em `#tab-rn`) para `WEBHOOK_IMAGEM` (FormData, campo `file`, resposta `{url}`); insere `![alt](url)` no cursor. Limite 5 MB; png/jpeg/gif/webp |
| `setStatus(id, state, label)` | L861–L866 | Atualiza visual do status (ok/fail/loading) |
| `escapeHtml(str)` | L867–L873 | Escapa caracteres HTML especiais |
| `applyInlineFormat(str)` | L874–L880 | Formata negrito/itálico markdown inline |
| `textToHtml(text)` (também converte linha `![alt](https://...)` em `<img>`) | L881–L928 | Converte texto plain (markdown-like) em HTML para o iframe |
| `syncPreview()` | L929–L952 | Renderiza conteúdo do editor no iframe |
| `setViewMode(mode)` | L953–L973 | Alterna entre visualização preview e código |
| `updateCount()` | L974–L978 | Atualiza contador de caracteres |
| `mostrarAlerta(id, tipo, msg)` | L979–L985 | Exibe alerta (success/warning/error) |
| `resetar()` | L986–L1006 | Limpa tudo e volta ao estado inicial |

---

## Contrato do webhook `gerar-release-notes` (n8n — precisa ser ajustado na instância)

Request: `{ task_id, version, force }`. Resposta esperada: `{ content, tasks, existing }`.
- `force=false`: o n8n deve ler a descrição da list no ClickUp; se tiver texto, retornar `content` = texto salvo, `existing: true` (e `tasks` para os encaminhamentos). Se vazia, gerar normalmente (`existing: false`).
- `force=true`: ignorar a descrição e sempre gerar.

---

## Workflow n8n — Gerar release notes (`DEV - Gerar release notes.json`, local, ignorado pelo git)

```
Receber Solicitação ─► Buscar Tasks no Clickup ─► Formatar Dados e Prompt ─► Buscar Lista no Clickup ─► Já existe texto salvo?
                                                                                  ├─[true]─► Montar Resposta Texto Salvo ─► Retornar Resultado
                                                                                  └─[false]─► Claude — Gerar Release Notes ─► Extrair Texto Gerado ─► Retornar Resultado
                                                                                                         └─► Preparar Payload de Log ─► Registrar Uso de Tokens
```

- `Buscar Lista no Clickup`: GET `/list/{task_id}`; `content` = descrição da list (continueOnFail).
- `Já existe texto salvo?`: true se `body.force !== true` e `content` não vazio.
- O nó Claude lê o body de `$('Formatar Dados e Prompt')` (não mais de `$json`).
- `Formatar Dados e Prompt` define `ORDEM_MODULOS` (mesma lista do frontend), ordena `formatted` por módulo nessa ordem e inclui no prompt a regra "Ordene os modulos EXATAMENTE nesta ordem…" (módulos fora da lista depois, em ordem alfabética). Ao mudar a ordem, alterar nos dois lugares (n8n e `index.html`).
- `Formatar Dados e Prompt` devolve em cada task: `id`, `url` (link ClickUp), `titulo`, `classificacao`, `modulo`, `plataforma`, `texto_rn`, `descricao`, `tags` — o frontend usa `texto_rn` no comunicado do GChat (`url` não é usado atualmente).
- Modelo: `claude-haiku-5-5` (const `modelo` em `Formatar Dados e Prompt`), `max_tokens: 16000`. Haiku 5.5 tem thinking adaptativo ligado por padrão, então `Extrair Texto Gerado` concatena só os blocos `type === 'text'` (não usa `content[0]`) e lança erro se `stop_reason` for `refusal` ou `max_tokens`.

---

## Workflow n8n — Salvar rascunho (`DEV - Salvar Rascunho Release Notes.json`, local, ignorado pelo git)

```
Receber Rascunho (POST /salvar-rascunho-release-notes) ─► Atualizar Descrição no ClickUp (PUT /list/{task_id}, content = body.text) ─► Preparar Resposta ({clickup: bool}) ─► Retornar Confirmação (CORS)
```

---

## Workflow n8n — Upload de imagem (`DEV - Upload Imagem Release Notes.json`, local, ignorado pelo git)

```
Receber Imagem (POST /upload-imagem-release-notes, multipart `file`) ─► Gerar Nome do Arquivo ─► Enviar para Supabase Storage (bucket `release-notes-images`) ─► Montar URL Pública ─► Retornar URL ({url})
```
Requer substituir `SEU_PROJETO` pelo ref do projeto Supabase (2 nós) e criar o bucket público `release-notes-images`.

---

## Workflow n8n — Publicar Release Notes

Os arquivos JSON dos workflows não estão no repositório. A documentação abaixo serve como referência para manutenção diretamente no n8n.

### Nós (nodes)

| Nó | Tipo | O que faz |
|---|---|---|
| `Receber Publicação` | Webhook POST | Recebe payload em `/publicar-release-notes` |
| `Montar Mensagem Google Chat` | Code | **Primeiro nó a executar.** Se `body.mensagem_gchat` vier preenchido (texto revisado no app), usa-o como está; senão (fallback) monta o resumo por cliente/módulo a partir de `tasks` |
| `Verificar Release Existente` | Supabase getAll | Busca em `release_notes` pelo campo `version` |
| `Release já existe?` | IF | Verifica se `$json.id` existe (true = atualizar, false = criar) |
| `Atualizar Release` | Supabase update | Atualiza `content` (HTML) e `published_at` pelo `id` |
| `Criar Release` | Supabase insert | Insere `version`, `title`, `content` (HTML) |
| `Atualizar Descrição no ClickUp Atualizar` | HTTP PUT | PUT `/list/{task_id}`; campo `content` = `body.text` (plain text) |
| `Atualizar Descrição no ClickUp Criar` | HTTP PUT | PUT `/list/{task_id}`; campo `description` = `body.text` (plain text) |
| `Notificar Google Chat` | HTTP POST | Executa logo após `Montar Mensagem Google Chat`; envia `mensagem` ao GChat; body via `JSON.stringify(...)` para escapar `\n` |
| `Salvar no Supabase?` | IF | true se `body.salvar_supabase !== false` → segue para o Supabase; false → ramo "Só Chat" |
| `Atualizar Descrição no ClickUp Só Chat` | HTTP PUT | Igual aos outros PUT do ClickUp, no ramo sem Supabase |
| `Preparar Resposta Final Só Chat` | Code | Retorna `{ supabase: null, clickup: true, gchat: true }` |
| `Retornar Confirmação Só Chat` | Respond to Webhook | Resposta com headers CORS |
| `Preparar Resposta Final Atualizar` | Code | Retorna `{ supabase: true, clickup: true }` |
| `Preparar Resposta Final Criar` | Code | Retorna `{ supabase: true, clickup: true }` |
| `Retornar Confirmação Atualizar` | Respond to Webhook | Resposta com headers CORS |
| `Retornar Confirmação Criar` | Respond to Webhook | Resposta com headers CORS |

### Fluxo

```
Receber Publicação
  └─► Montar Mensagem Google Chat ─► Notificar Google Chat ─► Salvar no Supabase?
                                           ├─[false]─► ClickUp Só Chat ─► Preparar Só Chat ─► Retornar Só Chat
                                           └─[true]─► Verificar Release Existente ─► Release já existe?
                                           ├─[true]─► Atualizar Release ─► ClickUp Atualizar ─► Preparar Atualizar ─► Retornar Atualizar
                                           └─[false]─► Criar Release    ─► ClickUp Criar     ─► Preparar Criar     ─► Retornar Criar
```

### Payload recebido pelo webhook

| Campo | Conteúdo |
|---|---|
| `version` | string da versão |
| `title` | `"Release Notes {version}"` |
| `content` | HTML gerado pelo frontend (vai para o Supabase) |
| `text` | plain text do editor (vai para o ClickUp) |
| `task_id` | ID da list no ClickUp |
| `tasks` | array com dados das tasks (usado só no fallback do nó de montagem do GChat) |
| `mensagem_gchat` | texto final do comunicado, revisado/editado na aba "Comunicado por cliente (Google Chat)" |
| `salvar_supabase` | `false` para Serviços Delphi, C#, Naja Core Web e Web (rails) (pula o Supabase); `true` só para Naja Core |

---

## Como fazer manutenções

Indique o que quer mudar e onde. Exemplos:

- "alterar cor de destaque" → CSS Variables, `index.html:L11`
- "adicionar nova aplicação no select" → `index.html:L544–L549` (usar o ID da pasta do ClickUp; `data-supabase="false"` se não deve ir para o Supabase)
- "mudar URL do webhook de publicar" → `index.html:L646`
- "mudar comportamento do botão publicar" → `index.html:L801–L860` (função `publicar()`)
