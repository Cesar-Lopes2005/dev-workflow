---
name: no-slop-doc
description: Orienta a montagem de documentação, resumos técnicos e mensagens para enviar ao time ou ao cliente sem AI slop. Primeiro garante que o autor entenda o que está comunicando e saiba explicar cada ponto (incluindo perguntas prováveis de quem vai ler), depois ajuda a estruturar ou refinar a mensagem com clareza, fatos verificados e filtro anti-slop. Use sempre que for preparar documentação, relatório, alinhamento, explicação técnica ou atualização para enviar a outras pessoas. Não envia nada automaticamente nem substitui rotinas fechadas de resumo automático.
---

# Documentação e mensagens sem AI slop

Mandar texto gerado por IA sem dominar o conteúdo cria *workslop*: parece bem escrito, mas cobra tempo caro de quem lê e corrói a confiança em quem enviou. O papel desta skill não é cuspir um texto pronto para você copiar no escuro, e sim **garantir que você entenda o assunto, saiba explicar cada linha em voz alta e monte uma comunicação curta, honesta e útil para quem recebe**.

## Princípios de referência

Esta skill operacionaliza quatro referências práticas sobre qualidade e comunicação com IA:

- **No AI Slop Manifesto** (`slopmanifesto.com`): slop acontece quando gastamos menos esforço produzindo algo do que pedimos para quem lê gastar entendendo (*assimetria*). Priorize *entendimento acima de velocidade* e só assine aquilo pelo qual você responde.
- **Please Stop the Slop** (Tejas Kumar, `tej.as/blog/please-stop-the-slop`): o humano lidera as escolhas (*AI-assisted*, não *AI-generated*); toda mensagem precisa passar no **Teste da Troca** (*Swap Test*: se funcionaria colada em outro projeto ou cliente, está genérica demais) e num **lint de prosa** contra tiques típicos de LLM.
- **Vibe Coding Our Way to Disaster** (Jake Nations / Rich Hickey): pensar no problema não se terceiriza; separe fatos, decisões e responsabilidades antes de escrever.
- **Why Software Factories Fail** (Dex Horthy / HumanLayer): quando um fluxo, arquitetura ou mudança técnica for denso, um esquema visual enxuto (no estilo da skill `show-me`) comunica melhor do que muros de texto.

## Garantias

- **Nunca invente fatos.** Métricas, causas, prazos, decisões e garantias precisam vir do código, do histórico ou do que o autor informou. O que falta vira lacuna explícita para o autor preencher.
- **Nunca envie ou poste automaticamente.** Entregue o material para revisão humana; quem decide enviar é sempre o autor.
- **Proteja o que é sensível.** Nunca coloque credenciais, tokens, dados pessoais de clientes/leads ou stack traces internos em documentação ou mensagem externa.
- **O autor lidera a voz.** Por padrão, oriente e estruture para o autor montar com as próprias palavras; só redija o texto completo quando o autor pedir ou mandar o rascunho dele para refinar.

## Procedimento

### 1. Levante fatos reais e defina o público

Antes de escrever qualquer mensagem:

1. **Verifique a base factual:** leia o código, `git diff`, PR, plano, issue ou notas fornecidas. Separe claramente:
   - **Confirmado:** o que está provado nos fatos;
   - **Pendente de confirmação sua:** decisões de negócio, prazos, impacto acordado ou contexto que só quem participou da conversa sabe.
2. **Enquadre a comunicação** (se não estiver claro, pergunte em no máximo 2 linhas objetivas):
   - **Quem lê:** time técnico interno, consultor/gestão ou cliente final?
   - **Para que serve:** informar andamento, explicar uma decisão técnica, documentar entrega ou pedir uma decisão/ação específica?
   - **O que fica de fora:** detalhes internos que só geram ruído para esse público.

### 2. Briefing para você dominar o assunto (antes de redigir)

Entregue primeiro um **briefing curto voltado para você** (não para o destinatário), garantindo domínio real do conteúdo:

- **O que está acontecendo na prática:** explicação direta em linguagem humana do que mudou, por que foi feito assim, quais limites existem e qual risco ainda fica aberto. Se houver fluxo, arquitetura ou troca de estrutura, use um visual enxuto no estilo `show-me` (árvore de arquivos, fluxo curto ou tabela) para consolidar seu entendimento.
- **Perguntas que o time ou o cliente provavelmente vão fazer (2 a 4):** antecipe as dúvidas mais prováveis de quem ler e traga o raciocínio objetivo de resposta para cada uma, para que você consiga explicar tudo sem depender da IA na hora da conversa.
- **Lacunas que só você decide:** liste explicitamente o que precisa de escolha humana (ex.: se convém expor certo detalhe técnico agora, qual prazo informar ou quem é o dono do próximo passo).

**Parada rápida:** quando o assunto for técnico ou sensível para cliente, confirme com o autor se o entendimento fechou e se o recorte está certo antes de gerar a versão final da mensagem. Se o autor já trouxe tudo alinhado e pediu direto para estruturar ou refinar, siga para a Etapa 3 mantendo o bloco curto de "Pontos para saber explicar" junto da entrega.

### 3. Montagem guiada (dois modos)

Escolha o modo conforme o pedido do autor:

- **Modo Guia (padrão quando o autor quer montar a mensagem):** entregue uma estrutura enxuta para ele escrever com a própria voz:
  - **Abertura direta** (o fato principal ou a decisão na primeira frase, sem aquecimento);
  - **Contexto concreto** (fatos verificados traduzidos para a linguagem do público);
  - **Impacto, limites ou riscos** (só o que importa para quem lê);
  - **Próximo passo claro** (quem faz o quê, se houver ação esperada).
  Em cada bloco, coloque apenas os pontos factuais verificados e sugestões curtas de frase-âncora, deixando espaço claro onde entra a escolha do autor.
- **Modo Refino (quando o autor enviar o rascunho dele ou pedir o texto montado):** lapide mantendo a voz natural dele, cortando gordura, traduzindo jargão quando o destinatário não for técnico e sinalizando entre colchetes `[CONFIRMAR: ...]` qualquer ponto que dependa de conferência humana.

### 4. Filtro Anti-Slop (lint obrigatório antes de entregar)

Revise a saída contra estes cinco critérios antes de mostrar ao autor:

1. **Assimetria (Slop Manifesto):** quem lê gasta menos esforço para entender do que gastamos preparando? Corte qualquer parágrafo que só repete o que já foi dito.
2. **Teste da Troca (Tejas Kumar):** essa mensagem funcionaria colada em outro projeto ou cliente? Se sim, está genérica; substitua por detalhes concretos deste caso.
3. **Substância contra Workslop:** a mensagem realmente destrava entendimento ou decisão, ou só parece "profissional"? Todo documento técnico ou atualização precisa deixar claro o estado real, o que mudou e o que vem depois.
4. **Lint de tiques de IA:**
   - Sem travessões (`—`) como recurso de estilo.
   - Sem fórmulas prontas de modelo ("não é X, é Y", "isso importa porque", "olhando para frente", "vale destacar que", "de forma estratégica", "robusto", "eleva o patamar", "garantindo alinhamento").
   - Sem anunciar a resposta antes de dá-la ("O ponto central aqui é simples:") e sem frase final artificial coroando a anterior ("E é exatamente isso que muda o jogo.").
   - Sem jargão de código vazado para cliente não técnico (em vez de citar endpoint, exceção ou arquivo, explique o efeito no processo real).
5. **Teste da ligação:** revise a entrega perguntando se o autor consegue explicar cada afirmação ali em uma ligação de 5 minutos. Se algum termo técnico não foi explicado no briefing da Etapa 2, simplifique na mensagem ou explique antes para o autor.

## Formato da entrega

Entregue em blocos limpos e separados para não misturar o que é **para você** com o que é **para enviar**:

```markdown
### 1. Para você dominar antes de enviar
- **Resumo real:** <2 a 4 linhas diretas (+ visual show-me se ajudar)>
- **Perguntas prováveis e como responder:**
  - *<pergunta 1>* -> <explicação direta>
  - *<pergunta 2>* -> <explicação direta>
- **Falta confirmar com você:** <lacunas ou "Nenhuma">

### 2. Roteiro da mensagem (ou rascunho refinado)
<estrutura guiada ou texto pronto para o autor revisar e ajustar com a própria voz>

### 3. Checagem anti-slop
- **Público:** <destinatário considerado>
- **O que ficou de fora de propósito:** <ruído técnico ou sensível cortado>
- **Ponto de atenção antes de enviar:** <o que conferir antes de mandar>
```
