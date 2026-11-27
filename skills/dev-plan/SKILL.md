---
name: dev-plan
description: Fase 2 do pipeline de desenvolvimento (Plan). Absorve o detalhamento técnico do research validado, aplica análise de simplicidade e acoplamento (Simple vs. Easy), e produz duas camadas complementares antes de qualquer código: um plano técnico escrito autocontido em `plans/<slug>-plan.md` e uma apresentação visual concisa usando a skill `show-me`. Use após validar o research ou antes de implementar mudanças. Não edita código de produção.
---

# Plan — Design Thinking + Camada Visual (`show-me`)

Planejar é separar **o que** vai ser construído e **como as peças se encaixam** do ato mecânico de escrever código. Um bom plano funciona ao mesmo tempo para o humano revisar o design rápido e para uma sessão limpa de implementação executar sem adivinhar.

Quatro garantias sustentam esta skill:

- **Não edita código de produção.** Esta fase só produz design e especificação.
- **Absorve fatos do research.** Todo caminho, símbolo e contrato vem do `plans/<slug>-research.md` validado (ou de leitura direta verificada). Nunca invente caminhos nem deixe passos vagos como "ajustar lógica".
- **Radar de acoplamento (Simple vs. Easy).** Prefira designs simples (responsabilidades separadas, poucas dependências cruzadas) em vez de atalhos fáceis que emaranham módulos (*complecting*).
- **Camada dupla obrigatória.** O plano sempre combina:
  1. **Apresentação visual via skill `show-me`** no chat — para entendimento rápido e revisão de design sem muro de texto.
  2. **Plano técnico escrito em `plans/<slug>-plan.md`** — contexto completo, preciso e autocontido para a fase `dev-implement` rodar com contexto limpo.

## Pré-condição

Procure o `plans/<slug>-research.md` validado da tarefa (ou um research validado nesta conversa).

- Se a tarefa **não for trivial** e não existir research ainda: avise o usuário e recomende rodar `dev-research` primeiro — ou, se o usuário pediu para planejar direto, faça um levantamento somente leitura antes de desenhar e explicite as premissas verificadas.
- Se a tarefa **for pequena/pontual**: você pode manter o plano enxuto direto no chat (sem obrigar criar arquivo), preservando a visualização `show-me` + lista clara do que muda e confirmação antes de editar.

## Procedimento

### 1. Aplique o Radar de Acoplamento

Antes de detalhar arquivos, responda internamente (e registre o essencial no plano):

- **Separação de responsabilidades:** alguma função, módulo ou estado está misturando dois assuntos que deveriam ficar separados?
- **Modelagem de dados:** a mudança introduz campos opcionais soltos, booleanos combinados ou dados duplicados que criam estados inválidos? Se sim, corrija o desenho agora (união discriminada, enum, constraint, derivação).
- **Raio de impacto:** o que o research mostrou como compartilhado ou sensível está protegido? O que fica explicitamente intocado?
- **Alternativa simples vs. fácil:** há uma abordagem mais simples de manter mesmo que dê um pouco mais de clareza inicial? Por que as alternativas foram descartadas?

### 2. Escreva o Plano Técnico (`plans/<slug>-plan.md`)

O documento precisa ser explícito o suficiente para que outro desenvolvedor — ou um agente em **contexto zerado** — execute sem reler o histórico desta conversa. Não inclua o arquivo em commits de código, a menos que o usuário peça.

```markdown
# Plan: <título curto>

- **Status:** aguardando aprovação
- **Data:** <YYYY-MM-DD>
- **Research:** `plans/<slug>-research.md`
- **Issue / Referência:** <id ou "—">

## 1. Objetivo e não-objetivos
- **Entra:** <resultado concreto esperado>
- **Fica de fora:** <limites explícitos para evitar aumento de escopo>

## 2. Decisões de design e Radar de Acoplamento
- **Abordagem escolhida:** <visão clara em poucos bullets>
- **Separação de responsabilidades:** <como evitamos emaranhar módulos/estados>
- **Alternativas descartadas e trade-offs:** <o que não foi escolhido e por quê>

## 3. Estruturas de dados, contratos e invariantes
- <tipos, schemas, payloads, migrations e invariantes garantidas>

## 4. Mudanças por arquivo
### `<caminho/do/arquivo>` `[criar | editar | remover]`
- **Responsabilidade:** <papel deste arquivo na mudança>
- **Alterações exatas:** <funções, tipos, props, queries ou rotas que mudam, com referência `arquivo:linha` quando aplicável>

## 5. Sequência de execução (fatias incrementais)
Cada fatia deve deixar o projeto compilando e verificável antes da próxima.

1. **Fatia 1 — <nome curto>**
   - Arquivos: `<lista>`
   - O que fazer: <passos concretos>
   - Verificação: `<comando de teste/build ou checagem objetiva>`
2. **Fatia 2 — <nome curto>**
   - ...

## 6. Riscos, edge cases e rollback
- <casos de borda, impacto em dados/clientes existentes e como reverter se necessário>
```

### 3. Monte a Camada Visual com `show-me`

Leia/siga a skill `show-me` para apresentar o plano no chat de forma visual, concisa e escaneável. Escolha **apenas as menores visualizações** que deixam a mudança clara (sem sobrecarregar):

- `diff` de árvore de arquivos (o que cria, altera ou remove);
- `diff` de fluxo, árvore de chamadas, componentes ou estados (quando a estrutura ao redor já existe);
- diagrama Mermaid (quando há interação entre módulos, dados ou sequência de eventos);
- pseudocódigo curto (para lógica ou regras não óbvias);
- artefato HTML focado (apenas quando houver UI, layout ou comparação densa demais para texto/Mermaid).

Acompanhe cada bloco visual de texto curto e direto destacando:
- **o que o plano muda na prática** em linguagem acessível (sem exigir leitura de código para entender o objetivo);
- **as principais preocupações/riscos** da mudança e **como cada uma será conferida**;
- o resumo das decisões de design / acoplamento;
- o link para `plans/<slug>-plan.md` (contexto técnico completo);
- quaisquer trade-offs ou perguntas que dependam de decisão humana.

No chat, sempre que citar nome de função, classe, tabela ou arquivo, explique brevemente o que ele faz no sistema; deixe as assinaturas detalhadas e `arquivo:linha` concentrados no `plans/<slug>-plan.md`.

### 4. Apresente e pare (Checkpoint 2)

**Pare aqui e espere.** Não implemente nada antes de o usuário aprovar o plano.

- Se o usuário pedir ajustes: atualize `plans/<slug>-plan.md` e reapresente apenas o que mudou (usando `diff` via `show-me`).
- Só quando aprovado a tarefa avança para `dev-implement`.
