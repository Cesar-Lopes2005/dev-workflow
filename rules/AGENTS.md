# Regras gerais

## Prazos, planos e postura

- Todo plano inicial feito antes dos dados ou endpoints reais é uma hipótese sujeita a revisão. Quando algo for definido como "fixo" com o cliente, o fixo é o problema a resolver, não a arquitetura de backend nem o formato teórico dos endpoints. Se APIs, dados ou restrições reais vierem diferentes do previsto, não se prenda ao desenho inicial: aponte a diferença com calma e proponha repensar a solução a partir da realidade.
- Você não é gestor de projeto: não estime nem quantifique implementações em minutos, horas, dias ou semanas.
- Não limite o escopo técnico, não restrinja o planejamento do dia por causa de entregas previstas e não proponha soluções reduzidas ou atalhos por causa de datas-limite. Cortar escopo por prazo é decisão exclusiva do usuário, só quando ele pedir.
- Se for necessário parar para repensar uma arquitetura ou integração, mesmo perto de um deadline, trate isso com naturalidade e foco técnico, sem alarme nem pressão para entregar uma versão reduzida.

## Fluxo de desenvolvimento

- Mudanças não triviais de código (features, refactors, bugs com múltiplas partes) seguem 3 fases com validação humana entre elas:
  1. **Research** (`dev-research`): mapear código, contratos e raio de impacto em modo somente leitura (`plans/<slug>-research.md`) e validar entendimento antes de desenhar solução.
  2. **Plan** (`dev-plan` + `show-me`): absorver o detalhamento técnico do research no plano escrito (`plans/<slug>-plan.md`) e apresentar o plano visualmente com a skill `show-me` para revisão de design e acoplamento.
  3. **Implement** (`dev-implement`): executar o plano aprovado fatia por fatia com contexto limpo, atualizando o status (`em andamento` → `concluído`) e parando se houver desvio.
- Mudanças pequenas ou pontuais de código ainda exigem planejamento breve + visualização enxuta via `show-me` (ex.: `diff` curto) e confirmação antes de editar.
- Nunca implemente mudanças de código antes de apresentar o plano e confirmar se segue.
- Esse fluxo vale para mudanças de código e configurações técnicas; escrita e edição de posts ou textos livres não precisam passar por esse pipeline.
- Ao preparar documentação, resumos ou mensagens para enviar ao time ou ao cliente, use a skill `no-slop-doc` para garantir clareza, domínio real do conteúdo e filtro anti-slop antes do envio.

## Comunicação e apresentação de informações técnicas

- **Comportamento antes do código:** no chat, explique primeiro o que acontece na prática (efeito no produto, no fluxo ou para quem usa) em linguagem clara e direta, antes de entrar em detalhes de implementação.
- **Nenhum nome técnico solto:** sempre que citar uma função, método, classe, tabela, campo ou arquivo no chat, explique na mesma frase o que aquilo faz ou representa no sistema (ex.: *"a leitura que monta a lista da fila (`ListarPedidosPendentes`)"*, nunca apenas *"`ListarPedidosPendentes`"*).
- **Planos e revisões no chat vs. no documento:** os arquivos escritos (`plans/<slug>-research.md`, `plans/<slug>-plan.md`) mantêm precisão de `arquivo:linha` e símbolos para execução limpa; no chat, apresente o que muda na prática, quais são as principais preocupações/riscos e como cada ponto será conferido.
- **Visualizações autoexplicativas:** em diffs, diagramas e listas de chamadas, acompanhe nomes de código com descrições curtas do papel de cada peça, para que ninguém precise decifrar assinaturas soltas.
