---
name: dev-research
description: Fase 1 do pipeline de desenvolvimento (Research). Explora o código em modo somente leitura para mapear arquivos, fluxos, contratos, dependências, raio de impacto e dúvidas abertas antes de desenhar qualquer solução, gerando um documento de research em `plans/<slug>-research.md`. Use antes de planejar features, refactors ou bugs não triviais, ou quando pedirem para pesquisar/mapear o problema. Não edita código nem propõe solução.
---

# Research — Entendimento do problema

A maioria dos erros caros nasce de entender mal o problema, não de errar a implementação. O papel desta fase é comprimir o codebase real em um documento curto, confiável e verificável — separando completamente o **espaço do problema** do **espaço da solução**.

Três garantias sustentam esta skill:

- **Somente leitura.** Não edite código de produção, não escreva código de solução e não proponha arquitetura aqui.
- **Só fatos verificados.** Toda afirmação sobre o sistema deve citar `arquivo:linha` ou símbolo real. O que não foi comprovado vira dúvida aberta, nunca palpite.
- **Parada obrigatória.** O checkpoint humano ao fim do research é a intervenção de maior alavancagem do processo: validar o entendimento agora evita erro em cascata no plano e no código.

## Procedimento

### 1. Verifique contexto prévio

Antes de mergulhar nos arquivos:

- Leia planos ou specs existentes (`plans/`, `docs/`, `specs/`) que toquem o mesmo tema. Não leia `archive/`.
- Se houver integração com tracker de issues (ex.: Linear) e o pedido for uma feature nova sem issue vinculada, confira issues abertas para apontar sobreposição ou conflito cedo.
- Delimite o escopo pedido: o que está dentro e o que claramente está fora.

### 2. Mapeie o terreno real no código

Se o ambiente suportar subagentes de leitura/busca em paralelo, use-os para explorar áreas independentes e manter o contexto principal limpo.

Levante apenas o necessário para entender o problema com precisão:

- **Pontos de entrada e fluxo atual**: onde a ação começa, por quais módulos passa e onde termina (UI, rotas, serviços, jobs, banco, integrações).
- **Raio de impacto e acoplamentos**: código compartilhado (ex.: múltiplos clientes/tenants, stores globais, hooks, tabelas compartilhadas), efeitos colaterais e consumidores indiretos.
- **Estruturas de dados e contratos**: tipos, schemas, DTOs, tabelas/migrations, validações na borda e invariantes já existentes (ou ausentes).
- **Convenções locais**: como o repositório resolve problemas equivalentes hoje e quais comandos reais rodam build, lint e testes.
- **Lacunas e incertezas**: comportamentos ambíguos, regras de negócio que não estão no código, ou decisões que pertencem ao usuário.

### 3. Escreva o documento de research

Salve em `plans/<slug>-research.md` (ou siga a pasta de planos já adotada pelo repositório). Para tarefas pequenas em que o usuário preferir não criar arquivo, entregue a mesma estrutura direto no chat.

Não inclua esse arquivo em commits de código, a menos que o usuário peça.

```markdown
# Research: <título curto>

- **Status:** em revisão
- **Data:** <YYYY-MM-DD>
- **Issue / Referência:** <id ou "—">

## 1. Escopo do problema
- **Objetivo:** <o que precisa ser resolvido, sem antecipar implementação>
- **Fora de escopo:** <o que não será tocado>
- **Sobreposições / conflitos:** <planos ou issues relacionadas, se houver>

## 2. Mapa de arquivos e fluxo atual
- `<arquivo:linha>` — <responsabilidade>
- ...

<fluxo resumido de entrada -> processamento -> saída>

## 3. Raio de impacto e acoplamentos
- <módulos, endpoints, tabelas, estados compartilhados ou clientes afetados>

## 4. Contratos, dados e invariantes
- <tipos, schemas, constraints e regras atuais relevantes>

## 5. Convenções e verificação local
- **Padrões existentes a respeitar:** <referência `arquivo:linha`>
- **Comandos de verificação:** `<build / test / lint>`

## 6. Dúvidas abertas e riscos
- [ ] <pergunta objetiva que precisa de resposta antes de planejar>
```

### 4. Apresente e pare (Checkpoint 1)

No chat:

- Mostre um resumo curto de **como o sistema funciona hoje na prática** em linguagem direta (use a skill `show-me` se um mapa visual do fluxo deixar o terreno mais claro). Sempre que citar função, tabela ou arquivo no chat, explique o que ele faz; deixe o detalhamento técnico de `arquivo:linha` no documento de research.
- Aponte o link para `plans/<slug>-research.md`.
- Liste as dúvidas abertas de forma numerada e direta.

**Pare aqui e espere.** Não avance para `dev-plan` nem edite código antes de o usuário confirmar o entendimento e responder às dúvidas. Quando validado, atualize `Status:` para `validado` (ou siga direto para `dev-plan` incorporando as correções do usuário).
