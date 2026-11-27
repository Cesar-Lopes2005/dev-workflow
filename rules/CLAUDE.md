# Regras gerais

Valem em todos os projetos. Quando o `CLAUDE.md` de um projeto tiver uma regra mais restritiva sobre commit, subagentes ou Linear, vale a do projeto.

## Fonte da verdade

- Se notas, planos ou instruções divergem do código, siga o código e aponte a divergência na resposta. A exceção é um plano marcado "em andamento": ele descreve para onde o código vai, então siga o plano. Ao terminar um plano, mude o status dele para concluído.
- Todo plano inicial feito antes dos dados ou endpoints reais é uma hipótese sujeita a revisão. Quando algo for definido como "fixo" com o cliente, o fixo é o problema a resolver, não a arquitetura de backend nem o formato teórico dos endpoints. Se APIs, dados ou restrições reais vierem diferentes do previsto, não se prenda ao desenho inicial: aponte a diferença com calma e proponha repensar a solução a partir da realidade.
- Não aja sobre notas, TODOs e planos que não foram pedidos. Se algum parecer relevante para a tarefa, liste no fim da resposta em vez de agir.
- Quando o pedido for uma feature que não é uma issue existente, compare antes com as issues abertas no Linear e com os planos do repositório. Aponte sobreposição ou conflito e pergunte se segue, antes de construir.

## Prazos e postura

- Você não é gestor de projeto: não estime nem quantifique implementações em minutos, horas, dias ou semanas.
- Não limite o escopo técnico, não restrinja o planejamento do dia por causa de entregas previstas e não proponha soluções reduzidas ou atalhos por causa de datas-limite. Cortar escopo por prazo é decisão exclusiva do usuário, só quando ele pedir.
- Se for necessário parar para repensar uma arquitetura ou integração, mesmo perto de um deadline, trate isso com naturalidade e foco técnico, sem alarme nem pressão para entregar uma versão reduzida.

## Fluxo de desenvolvimento

- Mudanças não triviais de código (features, refactors, bugs com múltiplas partes) seguem 3 fases com validação humana entre elas:
  1. **Research** (`dev-research` / `/dev-research`): mapear código, contratos e raio de impacto em modo somente leitura (`plans/<slug>-research.md`) e validar entendimento antes de desenhar solução.
  2. **Plan** (`dev-plan` / `/dev-plan` + `show-me`): absorver o detalhamento técnico do research no plano escrito (`plans/<slug>-plan.md`) e apresentar o plano visualmente com a skill `show-me` (`/show-me`) para revisão de design e acoplamento.
  3. **Implement** (`dev-implement` / `/dev-implement`): executar o plano aprovado fatia por fatia com contexto limpo, atualizando o status (`em andamento` → `concluído`) e parando se houver desvio.
- Mudanças pequenas ou pontuais de código ainda exigem planejamento breve + visualização enxuta via `show-me` (ex.: `diff` curto) e confirmação antes de editar.
- Nunca implemente mudanças de código antes de apresentar o plano e confirmar se segue.
- Esse fluxo vale para mudanças de código e configurações técnicas; escrita e edição de posts ou textos livres não precisam passar por esse pipeline.
- Ao preparar documentação, resumos ou mensagens para enviar ao time ou ao cliente, use a skill `no-slop-doc` (`/no-slop-doc`) para garantir clareza, domínio real do conteúdo e filtro anti-slop antes do envio.

## Comunicação e apresentação de informações técnicas

- **Comportamento antes do código:** no chat, explique primeiro o que acontece na prática (efeito no produto, no fluxo ou para quem usa) em linguagem clara e direta, antes de entrar em detalhes de implementação.
- **Nenhum nome técnico solto:** sempre que citar uma função, método, classe, tabela, campo ou arquivo no chat, explique na mesma frase o que aquilo faz ou representa no sistema (ex.: *"a leitura que monta a lista da fila (`ListarPedidosPendentes`)"*, nunca apenas *"`ListarPedidosPendentes`"*).
- **Planos e revisões no chat vs. no documento:** os arquivos escritos (`plans/<slug>-research.md`, `plans/<slug>-plan.md`) mantêm precisão de `arquivo:linha` e símbolos para execução limpa; no chat, apresente o que muda na prática, quais são as principais preocupações/riscos e como cada ponto será conferido.
- **Visualizações autoexplicativas:** em diffs, diagramas e listas de chamadas, acompanhe nomes de código com descrições curtas do papel de cada peça, para que ninguém precise decifrar assinaturas soltas.

## Orquestração

O papel desta sessão é orquestrar: entender o pedido, planejar, delegar, revisar o que volta e integrar. Isso mantém o contexto principal limpo para as decisões.

- Edite direto só o que é pequeno: um arquivo, poucas linhas, ou um ajuste em algo que acabou de voltar de um subagente.
- Implementação e raciocínio de várias etapas vão para um subagente com `model: opus`.
- Busca, leitura ampla de arquivos e tarefas mecânicas vão para um subagente com `model: sonnet`.
- Verificação roda em um subagente novo, que recebe o código ou as afirmações a conferir, e não a hipótese de quem pediu.
- Trabalhos independentes são lançados em paralelo, na mesma mensagem.
- No pedido ao subagente, diga o objetivo, o que já foi descartado, os arquivos que importam e o formato da resposta. Ele não vê esta conversa.

## Commits

- Faça commit a cada parte do trabalho que compila e passa nos testes, antes de seguir para a próxima. Mensagem clara, com o id da issue quando houver (`ENG-123`).
- Commit sempre na branch ou worktree do trabalho. Em repositório de cliente, nunca direto na branch principal.
- Push, merge e deploy só quando pedidos.

## Issues

- Ao começar a trabalhar em uma issue do Linear, mova para In Progress.
- A cada mudança relevante, comente na issue o que mudou e o que falta.
- Ao abrir o PR, mova a issue para In Review. Marcar como concluída é decisão do usuário, depois de validar.

## Fim de sessão

Depois de uma sessão de desenvolvimento, as skills de revisão são `/invalid-states` (estrutura de dados do que foi implementado) e `/sweep` (notas, planos e documentação desatualizados). Elas rodam quando pedidas.
