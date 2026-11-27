---
name: sweep
description: Procura o que está desatualizado no projeto e pode confundir a IA (TODOs no código, planos e specs, linhas do CLAUDE.md e de arquivos de regras, memória, status de issues), confere cada item contra o código e o histórico do git com um subagente verificador, e apresenta uma lista do que arquivar, atualizar ou cortar, sem mudar nada antes da aprovação. Use ao fim de uma sessão de desenvolvimento ou quando pedirem para limpar notas, documentação ou TODOs antigos. Não use para revisar código, corrigir bugs, nem para escrever documentação nova.
---

# Sweep

Notas, planos e TODOs antigos são lidos pela IA como se fossem instruções atuais. O trabalho aqui é achar o que deixou de ser verdade e tirar do caminho, com prova e com aprovação.

Duas garantias sustentam a skill, e as duas existem porque apagar texto certo é pior do que deixar texto velho:

- Nada é chamado de desatualizado sem prova no código ou no histórico do git. Sem prova, fica como está.
- Nada é alterado antes de o usuário aprovar a lista.

## Escopo

Pelo argumento da chamada:

- `sessao` (padrão quando houver trabalho recente): só o que se relaciona aos arquivos tocados na sessão. Descubra quais são com `git status` e `git diff --name-only` contra a base da branch.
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

Não leia a pasta `archive/`. Ela guarda o que já foi arquivado e está fora do alcance de propósito.

De cada fonte, extraia afirmações verificáveis, copiadas como estão, com arquivo e linha. "O endpoint X retorna Y" é verificável. "O código deve ser limpo" não é; deixe de fora.

Se a lista passar de umas 40 afirmações, diga quantas são e pergunte se segue com todas ou reduz o escopo.

### 2. Verifique com o subagente

Lance o subagente `sweep-verifier` com a lista numerada de afirmações e a origem de cada uma. Só isso: não diga de quais você desconfia nem o que acha que mudou, porque ele precisa começar sem opinião. Para listas grandes, divida em lotes e lance em paralelo.

Não faça essa conferência você mesmo. Quem reuniu as afirmações já tem palpite, e é esse viés que o subagente separado evita.

### 3. Monte a proposta

Só os itens OUTDATED viram proposta de mudança. Para cada um, escolha:

- **Arquivar**: documento ou plano inteiro que não vale mais. Vai para `archive/`, mantendo o caminho relativo.
- **Atualizar**: a afirmação tem conserto simples (um caminho, um nome, um status). Mostre o antes e o depois.
- **Cortar**: linha ou TODO sem valor histórico.

Itens UNPROVEN não mudam. Liste à parte os que têm conflito entre uma decisão registrada e o código, porque quem decide qual dos dois está certo é o usuário.

### 4. Apresente e pare

```
## Sweep: <escopo>

Conferidas: <n> afirmações. Atuais: <n>. Desatualizadas: <n>. Sem prova: <n>.

### Proposta
1. [ARQUIVAR | ATUALIZAR | CORTAR] <arquivo:linha>
   Diz: <a afirmação>
   Evidência: <o que o verificador achou>
   Mudança: <o que será feito>

### Conflitos para você decidir
- <arquivo:linha>: <a decisão registrada> x <o que o código faz>

### Deixado como está
<n> itens sem prova.
```

Pare aqui e espere. O usuário pode aprovar tudo, parte ou nada.

### 5. Aplique o que foi aprovado

- Faça só as mudanças aprovadas, exatamente como listadas.
- Status de issue no Linear só muda se o item foi aprovado; comente na issue o motivo.
- Na primeira vez que arquivar algo em um projeto, crie `archive/` e ofereça adicionar a regra que bloqueia a leitura dela em `.claude/settings.json` do projeto:
  ```json
  { "permissions": { "deny": ["Read(./archive/**)"] } }
  ```
  Preserve o que já existir no arquivo. Sem essa regra o material arquivado continua sendo lido em buscas.
- Faça um commit só com as mudanças do sweep, separado do trabalho da sessão.

Entradas de memória e o `CLAUDE.md` global (`~/.claude/CLAUDE.md`) entram na proposta como qualquer outro item, mas nunca são alterados sem estarem na lista aprovada.
