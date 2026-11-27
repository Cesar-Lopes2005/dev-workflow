---
name: dev-implement
description: Fase 3 do pipeline de desenvolvimento (Implement). Executa um plano técnico previamente aprovado (`plans/<slug>-plan.md` ou plano aprovado na sessão) de forma incremental, com contexto limpo, verificação a cada fatia, controle de status do plano (`em andamento` -> `concluído`) e freio anti-drift caso o código contradiga o plano. Use somente após a aprovação do plano. Não use para pesquisar problemas nem para planejar do zero.
---

# Implement — Execução limpa do plano

Todo o trabalho pesado de entender o problema e desenhar a solução já aconteceu em `dev-research` e `dev-plan`. O papel desta fase é traduzir o plano aprovado em código limpo, previsível e verificado — sem "vibe coding" e sem desvio silencioso.

Quatro garantias sustentam esta skill:

- **Sem plano aprovado, não implementa.** Se não houver plano aprovado (`plans/<slug>-plan.md` ou plano aprovado nesta conversa), pare e encaminhe para `dev-research` / `dev-plan`.
- **Contexto limpo.** Trabalhe guiado pelo plano aprovado e pelos arquivos citados nele — não improvise escopo extra fora do combinado.
- **Freio anti-drift.** Se descobrir no código real algo que contradiz uma premissa do plano, aumenta o raio de impacto ou exige decisão arquitetural nova, **pare imediatamente**, explique a divergência (usando um mini-diff `show-me` quando ajudar) e confirme o ajuste com o usuário antes de remendar.
- **Verificação real por fatia.** Nenhuma fatia é considerada pronta sem compilar e passar nas verificações/testes previstos.

## Procedimento

### 1. Prepare a execução

1. Leia o plano aprovado por completo (e o `research` vinculado, se precisar conferir algum detalhe de contexto).
2. Respeite as regras de branch/worktree do projeto e do `CLAUDE.md`/`AGENTS.md` (em repositório de cliente, nunca trabalhe direto na branch principal).
3. Se existir arquivo `plans/<slug>-plan.md`, atualize a linha de status para:
   ```markdown
   - **Status:** em andamento
   ```
   *(Isso informa a outros agentes e ao `/sweep` que a diferença entre o plano e o código atual é intencional durante a execução.)*
4. Se a tarefa estiver vinculada a uma issue (ex.: Linear) e as regras do projeto pedirem, atualize o status dela para `In Progress`.

### 2. Execute fatia por fatia

Siga a ordem da seção **Sequência de execução** do plano:

1. **Implemente a fatia** exatamente como especificado.
   - Se o ambiente tiver regras de orquestração com subagentes (ex.: seu `CLAUDE.md`), delegue implementações multi-etapa passando o trecho do plano, os arquivos exatos e o que já foi descartado.
2. **Verifique a fatia** rodando os comandos reais de build, lint e testes definidos no plano (sem fingir ou pular verificação).
3. **Se falhar:**
   - Erro local/simples dentro do desenho previsto → corrija e re-execute a verificação.
   - Falha que revela premissa errada ou necessidade de mudar arquitetura/contrato → acione o **freio anti-drift**: pare, reporte ao usuário e ajuste o plano antes de continuar.
4. **Commit incremental (quando o projeto/regra pedir):** faça commit da fatia compilando e passando nos testes, com mensagem clara (e id da issue quando houver). Não commite `plans/<slug>-research.md` ou `plans/<slug>-plan.md` junto com código, salvo pedido explícito do usuário.

### 3. Verificação final

Depois da última fatia:

- Confira o `git diff` completo contra o plano aprovado: tudo o que estava em **Entra** foi entregue? Nada em **Fica de fora** foi tocado por acidente?
- Rode a suíte completa de testes/build relevante.
- Quando houver subagente verificador disponível (como previsto no `CLAUDE.md`), valide em contexto limpo.
- Se existir `plans/<slug>-plan.md`, atualize o status para:
  ```markdown
  - **Status:** concluído
  ```

### 4. Relatório de encerramento

Entregue um resumo curto e objetivo:

```markdown
## Implementação concluída: <título>

- **Plano:** `plans/<slug>-plan.md` (status atualizado para `concluído`)
- **Arquivos alterados:** <lista curta com links>
- **Verificações executadas:** <comandos e resultado real>
- **Desvios / ajustes alinhados durante a execução:** <se houver, ou "Nenhum">
```

Ao final, apenas **sugira** (sem executar sem pedido) as skills pós-sessão quando fizerem sentido:
- `/invalid-states` — se a mudança criou ou alterou tipos, schemas, migrations, DTOs ou estados;
- `/sweep` — se gerou planos concluídos, alterou docs ou tocou em áreas com TODOs antigos.
