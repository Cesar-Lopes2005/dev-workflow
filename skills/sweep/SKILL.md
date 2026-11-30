---
name: sweep
description: Procura o que está desatualizado no projeto e pode confundir a IA (TODOs no código, planos e specs, linhas do CLAUDE.md e de arquivos de regras, memória, status de issues) e audita acúmulo de histórico resolvido e duplicação em documentos vivos. Confere fatos contra o código e o histórico do git com um subagente verificador, e apresenta uma lista do que arquivar, atualizar, enxugar ou cortar, sem mudar nada antes da aprovação. Use ao fim de uma sessão de desenvolvimento, no fechamento do dia, antes de publicar ou commitar documentação, ou quando pedirem para limpar notas, documentação ou TODOs antigos. Não use para revisar código, corrigir bugs, nem para escrever documentação nova.
---

# Sweep

Notas, planos e TODOs antigos são lidos pela IA como se fossem instruções atuais. Documentos vivos que acumulam histórico resolvido e repetições também incham o contexto e escondem o estado vigente. O trabalho aqui é achar o que deixou de ser verdade e o que virou peso morto, e tirar do caminho com prova e com aprovação.

Duas garantias sustentam a skill, e as duas existem porque apagar texto certo é pior do que deixar texto velho:

- Nada é chamado de desatualizado (`OUTDATED`) sem prova do `sweep-verifier` no código ou no histórico do git. Sem prova, fica como está.
- Nada é alterado, arquivado, enxugado ou cortado antes de o usuário aprovar a lista.

## Escopo

Pelo argumento da chamada:

- `sessao` (padrão quando houver trabalho recente): só o que se relaciona aos arquivos tocados na sessão. Descubra quais são com `git status` e `git diff --name-only` contra a base da branch.
- `fechamento`: usado ao encerrar o dia/sessão ou antes de publicar ou commitar documentação. Combina a verificação factual do escopo `sessao` com a auditoria obrigatória de acúmulo e enxugamento dos documentos vivos de coordenação e contexto (etapa 2.5).
- `projeto`: o repositório inteiro.

Se não ficar claro, use `sessao` e diga isso no relatório.

## Procedimento

### 1. Reúna as afirmações

Procure, dentro do escopo:

- **TODOs no código**: `TODO`, `FIXME`, `HACK`, `XXX`, e comentários que citam bug, issue ou data.
- **Planos e specs**: `specs/`, `docs/`, `plans/`, arquivos `PLAN*.md`, `TODO*.md`, `NOTES*.md`, e a linha de status de cada um.
- **Instruções para a IA**: `CLAUDE.md` do projeto e de subpastas, `.claude/rules/`, skills do projeto.
- **Memória**: o diretório de memória deste projeto, se existir.
- **Issues**: quando a sessão trabalhou em issues do Linear, o status de cada uma. Leia pelo Linear; não infira o status pelo nome da branch.

Não leia `archive/` nem a pasta de histórico já adotada pelo projeto (ex.: `planejamento/arquivo/`). Ela guarda o que já foi arquivado e está fora do alcance de propósito.

De cada fonte, extraia afirmações verificáveis, copiadas como estão, com arquivo e linha. "O endpoint X retorna Y" é verificável. "O código deve ser limpo" não é; deixe de fora.

Se a lista passar de umas 40 afirmações, diga quantas são e pergunte se segue com todas ou reduz o escopo.

### 2. Verifique com o subagente

Lance o subagente `sweep-verifier` com a lista numerada de afirmações e a origem de cada uma. Só isso: não diga de quais você desconfia nem o que acha que mudou, porque ele precisa começar sem opinião. Para listas grandes, divida em lotes e lance em paralelo.

Não faça essa conferência você mesmo. Quem reuniu as afirmações já tem palpite, e é esse viés que o subagente separado evita.

### 2.5. Audite acúmulo e histórico resolvido

Etapa **obrigatória** no escopo `fechamento` e **opcional** em `sessao` e `projeto` (execute também quando notar inchaço claro nos documentos tocados).

Mesmo quando todas as linhas continuam tecnicamente verdadeiras, documentos vivos acumulam peso morto que compete por atenção no contexto da IA. Inspecione os documentos vivos relevantes (ponto de retomada/coordenação, guias vivos, checklists, índices) em busca de:

- **Histórico já resolvido:** checkboxes `[x]` antigos e blocos "Resolvido"/"Concluído" de baixa importância, cujo histórico já está preservado no git ou na pasta de arquivo.
- **Duplicação e empilhamento cronológico:** o mesmo assunto repetido entre seções do mesmo arquivo ou entre o resumo de retomada e documentos de contexto. Proponha reescrever o estado vigente no lugar em vez de empilhar atualizações cronológicas.
- **Listas longas de arquivados e referências temporais vencidas:** relações extensas de planos ou itens já arquivados e marcações relativas caducas ("hoje", "amanhã", "segunda-feira").

**Trava de segurança (nunca propor cortar):**
- decisões arquiteturais vigentes;
- regras de negócio (`R-NN`);
- contratos ativos;
- riscos abertos;
- pendências ainda não concluídas.

Em caso de dúvida, preserve.

### 3. Monte a proposta

Na checagem factual (etapa 2), só os itens `OUTDATED` comprovados pelo `sweep-verifier` viram proposta de mudança. Na auditoria de acúmulo (etapa 2.5), os trechos de histórico resolvido ou duplicação viram proposta de `ENXUGAR`. Para cada item, escolha:

- **Arquivar**: documento ou plano inteiro que não vale mais. Respeite a pasta de histórico já adotada pelo projeto quando ela existir (ex.: `planejamento/arquivo/`) em vez de criar uma pasta `archive/` duplicada; só use `archive/` quando o projeto ainda não tiver pasta de histórico, mantendo o caminho relativo.
- **Atualizar**: a afirmação `OUTDATED` tem conserto simples (um caminho, um nome, um status). Mostre o antes e o depois.
- **Enxugar**: poda de histórico resolvido, duplicação, listas longas de arquivados ou referências temporais vencidas em documento vivo (etapa 2.5). Mostre o que sai e a redução esperada de linhas (ex.: `~60 → ~40 linhas`).
- **Cortar**: linha ou TODO `OUTDATED` sem valor histórico.

Itens `UNPROVEN` não mudam. Liste à parte os que têm conflito entre uma decisão registrada e o código, porque quem decide qual dos dois está certo é o usuário.

### 4. Apresente e pare

```
## Sweep: <escopo>

Conferidas: <n> afirmações. Atuais: <n>. Desatualizadas: <n>. Sem prova: <n>.
Auditoria de acúmulo: <n> sugestões de enxugamento (ou "não executada").

### Proposta
1. [ARQUIVAR | ATUALIZAR | ENXUGAR | CORTAR] <arquivo:linha>
   Diz / Acúmulo: <a afirmação verificada ou o trecho de histórico/duplicação>
   Evidência / Motivo: <o que o verificador achou ou por que é peso morto>
   Mudança: <o que será feito; em ENXUGAR, mostrar o que sai e a redução esperada, ex.: ~60 → ~40 linhas>

### Conflitos para você decidir
- <arquivo:linha>: <a decisão registrada> x <o que o código faz>

### Deixado como está
<n> itens sem prova.
```

Pare aqui e espere. O usuário pode aprovar tudo, parte ou nada.

### 5. Aplique o que foi aprovado

- Faça só as mudanças aprovadas, exatamente como listadas.
- Status de issue no Linear só muda se o item foi aprovado; comente na issue o motivo.
- Ao arquivar algo em um projeto:
  - se o projeto já tiver uma pasta de histórico (ex.: `planejamento/arquivo/`), arquive lá sem criar `archive/` duplicada e, caso ainda não exista bloqueio em `.claude/settings.json`, ofereça adicionar a regra `deny` apontando para o caminho real dela (ex.: `Read(./planejamento/arquivo/**)`);
  - se o projeto ainda não tiver pasta de histórico, crie `archive/` na primeira vez e ofereça adicionar a regra que bloqueia a leitura dela em `.claude/settings.json` do projeto:
    ```json
    { "permissions": { "deny": ["Read(./archive/**)"] } }
    ```
  Preserve o que já existir no arquivo. Sem essa regra o material arquivado continua sendo lido em buscas.
- Antes do commit separado do sweep/fechamento, confira no `git diff --cached` que nenhuma credencial, segredo ou dado pessoal real (PII) entrou em arquivos versionados. Se encontrar algo sensível, pare e remova antes de commitar.
- Faça um commit só com as mudanças do sweep/fechamento, separado do trabalho da sessão.

Entradas de memória e o `CLAUDE.md` global (`~/.claude/CLAUDE.md`) entram na proposta como qualquer outro item, mas nunca são alterados sem estarem na lista aprovada.
