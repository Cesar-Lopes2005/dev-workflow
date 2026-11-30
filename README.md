# dev-workflow

Conjunto de skills, regras globais e um subagente verificador para conduzir desenvolvimento com agentes de IA em etapas verificáveis, com parada humana antes de escrever código e filtro anti-slop para documentação.

## Como o fluxo funciona

Para mudanças não triviais (features, refactors e bugs com várias partes), o trabalho segue três fases separadas por duas paradas obrigatórias de validação humana:

```mermaid
flowchart LR
    A["Pedido"] --> B["1. dev-research<br/>(somente leitura)<br/>plans/&lt;slug&gt;-research.md"]
    B --> C{"Checkpoint 1<br/>Entendimento certo?"}
    C -->|Ajustar| B
    C -->|Validado| D["2. dev-plan + show-me<br/>(design + visual)<br/>plans/&lt;slug&gt;-plan.md"]
    D --> E{"Checkpoint 2<br/>Plano aprovado?"}
    E -->|Ajustar| D
    E -->|Aprovado| F["3. dev-implement<br/>(fatia por fatia +<br/>freio anti-drift)"]
    F --> G["Fim de sessão (sob pedido)<br/>invalid-states / sweep"]
```

- **1. Research (`dev-research`)**: lê o código real sem editar nada, cita `arquivo:linha` para cada fato, mapeia raio de impacto e para para confirmar entendimento e responder dúvidas abertas.
- **2. Plan (`dev-plan` + `show-me`)**: aplica análise de acoplamento e modelagem de dados, gera um plano autocontido em `plans/<slug>-plan.md` (para rodar em contexto limpo) e mostra um resumo visual curto no chat antes de pedir aprovação.
- **3. Implement (`dev-implement`)**: executa o plano aprovado fatia por fatia, roda build e testes reais em cada etapa, atualiza o status do plano (`em andamento` -> `concluído`) e para imediatamente se o código contradizer alguma premissa (**freio anti-drift**).
- **Mudanças pequenas**: dispensam criar arquivos em `plans/`, mas continuam pedindo plano curto com visualização enxuta via `show-me` e confirmação antes de editar.
- **Documentação e comunicação (`no-slop-doc`)**: sempre que for preparar resumo técnico, documentação ou mensagem para o time ou cliente, garante primeiro que quem assina entende cada ponto (com perguntas prováveis) e depois aplica um filtro contra AI slop antes de enviar.

## O que tem no repositório

| Caminho | Papel | Quando usar |
| --- | --- | --- |
| `skills/dev-research/SKILL.md` | Mapeia o problema em modo somente leitura em `plans/<slug>-research.md` | Antes de planejar features, refactors ou bugs não triviais |
| `skills/dev-plan/SKILL.md` | Desenha a solução, checa acoplamento e gera `plans/<slug>-plan.md` + visual | Depois de validar o research, antes de tocar em código |
| `skills/dev-implement/SKILL.md` | Executa o plano aprovado em fatias verificadas com freio anti-drift | Somente depois de aprovar o plano |
| `skills/show-me/SKILL.md` | Mostra diffs, árvores, diagramas Mermaid, pseudocódigo ou HTML focado | Durante o plano ou sempre que um visual explicar melhor que texto |
| `skills/no-slop-doc/SKILL.md` | Monta briefing para dominar o assunto, roteiro guiado e revisão anti-slop | Ao escrever documentação, alinhamentos ou atualizações para outras pessoas |
| `skills/invalid-states/SKILL.md` | Revisa tipos, schemas, migrations e estado de UI em busca de estados impossíveis | Ao fim de uma sessão que criou ou mudou estruturas de dados |
| `skills/sweep/SKILL.md` | Caça TODOs, planos, regras e notas desatualizados e poda histórico resolvido ou duplicação em documentos vivos, sem alterar nada sem prova ou aprovação | Ao fim de uma sessão, no fechamento do dia ou antes de commitar documentação |
| `agents/sweep-verifier.md` | Subagente verificador somente leitura chamado pelo `sweep` para checar fatos sem viés | Instalado junto com a skill `sweep` |
| `rules/CLAUDE.md` | Regras globais completas (fonte da verdade, postura, fluxo, comunicação, orquestração, commits, Linear e fim de sessão) | Base para `~/.claude/CLAUDE.md` no Claude Code |
| `rules/AGENTS.md` | Regras globais enxutas (postura sobre prazos, fluxo de 3 fases e comunicação técnica clara) | Base para `~/.gemini/AGENTS.md` no Antigravity ou outros agentes |

## Regras de comunicação técnica

Os dois arquivos em `rules/` incluem quatro regras para evitar respostas difíceis de ler no chat:

- **Comportamento antes do código**: explicar primeiro o efeito prático no sistema ou para quem usa, antes de descer para implementação.
- **Nenhum nome técnico solto**: sempre que citar função, tabela, campo ou arquivo no chat, explicar na mesma frase o que aquilo faz no sistema.
- **Detalhe no documento, síntese no chat**: `arquivo:linha` e assinaturas ficam em `plans/<slug>-research.md` e `plans/<slug>-plan.md`; o chat foca no que muda na prática, nos riscos e em como conferir cada ponto.
- **Visualizações autoexplicativas**: diffs, árvores e diagramas vêm com descrições curtas do papel de cada peça.

## Como instalar

Clone o repositório em uma pasta local:

```bash
git clone https://github.com/Cesar-Lopes2005/dev-workflow.git
cd dev-workflow
```

Depois copie os arquivos para o diretório da ferramenta que você usa. Se já tiver um `CLAUDE.md` ou `AGENTS.md` pessoal, mescle o conteúdo em vez de sobrescrever.

### Claude Code

macOS / Linux:

```bash
mkdir -p ~/.claude/skills ~/.claude/agents
cp -r skills/* ~/.claude/skills/
cp agents/sweep-verifier.md ~/.claude/agents/
cp rules/CLAUDE.md ~/.claude/CLAUDE.md
```

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills", "$HOME\.claude\agents" | Out-Null
Copy-Item -Recurse -Force "skills\*" "$HOME\.claude\skills\"
Copy-Item -Force "agents\sweep-verifier.md" "$HOME\.claude\agents\"
Copy-Item -Force "rules\CLAUDE.md" "$HOME\.claude\CLAUDE.md"
```

### Antigravity

macOS / Linux:

```bash
mkdir -p ~/.gemini/config/skills
cp -r skills/* ~/.gemini/config/skills/
cp rules/AGENTS.md ~/.gemini/AGENTS.md
```

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config\skills" | Out-Null
Copy-Item -Recurse -Force "skills\*" "$HOME\.gemini\config\skills\"
Copy-Item -Force "rules\AGENTS.md" "$HOME\.gemini\AGENTS.md"
```

### Outros agentes compatíveis com `SKILL.md` (Codex, Cursor etc.)

Você pode copiar a pasta `skills/` para `~/.agents/skills/` (ou para a pasta de skills do seu projeto) e usar `rules/AGENTS.md` como base de instruções globais. Se usar o instalador da CLI `skills`:

```bash
npx skills add Cesar-Lopes2005/dev-workflow
```

## Uso no dia a dia

Exemplos de como acionar o fluxo em uma tarefa real:

- **Começar uma tarefa maior**: `/dev-research` (ou pedir para pesquisar o problema usando a skill `dev-research`)
- **Desenhar a solução depois de validar o research**: `/dev-plan`
- **Executar o plano aprovado**: `/dev-implement`
- **Entender um fluxo ou arquitetura visualmente**: `/show-me`
- **Preparar documentação ou mensagem para time ou cliente**: `/no-slop-doc`
- **Revisar o que mudou ao fim da sessão ou no fechamento do dia**: `/invalid-states` e `/sweep` (escopos `sessao`, `fechamento` ou `projeto`)

## O que vale adaptar ao seu contexto

Este repositório reflete o meu setup real de trabalho. Alguns trechos são preferências pessoais que você pode manter ou ajustar sem quebrar o restante do fluxo:

- **Canvas estilo n8n na `skills/show-me/SKILL.md`**: inclui uma instrução para desenhar arquiteturas de agentes de IA em HTML interativo no formato de nós do n8n. Se você preferir outros diagramas, basta remover esse bloco.
- **Linear e modelos em `rules/CLAUDE.md`**: as seções de orquestração e issues citam subagentes com `model: opus` e `model: sonnet` e o fluxo de status do Linear (`ENG-123`). Troque pelos modelos e pelo tracker do seu time se usar outras ferramentas.
- **Pasta `plans/` nos projetos**: por padrão, `plans/<slug>-research.md` e `plans/<slug>-plan.md` não entram nos commits de código. Adicionar `plans/` no seu `.gitignore` global evita incluir planos por engano em PRs.
