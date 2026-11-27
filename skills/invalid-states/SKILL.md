---
name: invalid-states
description: Revisa as estruturas de dados tocadas na sessão (tipos, classes, schemas, migrations, DTOs, estado de frontend) em busca de estados inválidos, isto é, combinações de valores que a estrutura permite mas que não deveriam existir, e relata cada uma com a correção sugerida. Use ao fim de uma sessão de desenvolvimento, depois de modelar ou alterar dados, ou quando pedirem para conferir invalid states ou a modelagem de uma feature. Só relata; não altera código. Não use para revisar lógica, performance ou estilo.
---

# Estados inválidos

Um estado inválido é uma combinação de valores que a estrutura aceita e que o domínio não admite:

```js
const pedido = { status: "cancelado", dataEntrega: "2026-09-30" }
```

Ele importa mais em código escrito com IA porque se multiplica. Cada função que toca o dado precisa tratar a combinação impossível, e o próximo trecho gerado copia o padrão. Consertar a estrutura remove a necessidade desse código; consertar as funções não.

Esta skill só relata. Mudar estrutura de dados afeta migrations, APIs e clientes, e essa decisão é do usuário.

## Escopo

Por padrão, as estruturas tocadas na sessão: `git diff` contra a base da branch, mais as mudanças não commitadas. Se o usuário indicar um arquivo, módulo ou feature, use isso.

Procure as estruturas no diff, não o diff inteiro:

- tipos, interfaces, classes, records, structs e enums;
- schemas de validação e DTOs de API;
- tabelas, colunas, constraints e migrations;
- estado de componentes e stores no frontend.

Quando uma estrutura do diff depende de outra que não mudou, leia a outra também. Estado inválido costuma morar na relação entre as duas.

Se o diff não tocar em nenhuma estrutura de dados, diga isso em uma linha e encerre.

## O que procurar

Para cada estrutura, pergunte quais combinações de valores ela permite e quais delas o domínio aceita. Os padrões que mais produzem estado inválido:

- **Campos que só fazem sentido em um status.** `dataEntrega` em pedido cancelado, `motivoRecusa` em proposta aprovada. Opcionais soltos ao lado de um campo de status são o sinal.
- **Booleanos que se combinam.** `isLoading`, `isError` e `isSuccess` juntos admitem oito combinações quando três ou quatro são reais.
- **O mesmo fato guardado duas vezes.** `total` ao lado da lista de itens, `status` ao lado de `canceladoEm`, contador ao lado da coleção. Os dois podem divergir.
- **Opcionais que andam juntos.** Dois campos que ou existem os dois ou nenhum, modelados como opcionais independentes.
- **Texto livre onde há um conjunto fechado.** `status: string` em vez de enum ou união.
- **Nulo com mais de um sentido.** `null` significando "não carregado", "não se aplica" e "vazio" no mesmo campo.
- **Regra que só existe no código.** Unicidade, ordem entre datas, valor não negativo ou referência obrigatória conferidos na aplicação e ausentes no banco ou no tipo.
- **Relações que admitem órfãos ou ciclos.** Chave estrangeira sem constraint, item sem dono, pai e filho que podem apontar um para o outro.
- **Sentinelas.** `-1`, string vazia ou data zero representando ausência.

A lista orienta a busca; não é um checklist a preencher. Uma estrutura sem nenhum desses padrões está bem, e dizer isso é um resultado válido.

Antes de relatar, confirme que o estado é mesmo alcançável: há caminho no código que o produz, ou nada impede que o banco ou a API o recebam? Se um tipo, constraint ou validação na borda já o barra, não é achado.

## O que sugerir

A correção preferida é a que torna o estado impossível de representar, não a que o detecta depois:

- união discriminada ou um tipo por status, com os campos de cada caso dentro dele;
- um enum no lugar de vários booleanos;
- derivar o valor em vez de guardá-lo;
- agrupar opcionais dependentes em um objeto opcional;
- constraint no banco (`CHECK`, `NOT NULL`, `UNIQUE`, chave estrangeira).

Use o que a linguagem do projeto oferece. Onde ela não tem união discriminada, sugira o equivalente: hierarquia selada, construtores privados com fábricas, ou a constraint no banco.

Validação em tempo de execução entra como segunda opção, quando mudar a estrutura custa demais agora. Diga que é contorno.

## Relatório

```
## Estados inválidos: <escopo>

Estruturas analisadas: <lista curta>

### 1. <estrutura>: <o estado em uma frase>
Onde: <arquivo:linha>
Exemplo: <valores concretos que formam o estado inválido>
Como acontece: <o caminho que produz, ou o que deixa de impedir>
Custo hoje: <código que já existe para lidar com isso, se houver>
Sugestão: <a mudança de estrutura, com o trecho antes e depois>
Impacto da mudança: <migration, API, clientes afetados>

### Sem achados
<estruturas analisadas em que nada foi encontrado>
```

Ordene pelo estrago: primeiro o que já gera código defensivo ou pode corromper dados persistidos, depois o que é só risco.

Explique cada achado partindo do **efeito prático no sistema ou no usuário** antes de mostrar código, e traduza em linguagem simples toda função, método, campo ou status citado no relatório.

Não invente achados para preencher o relatório. Se o usuário pedir para aplicar uma sugestão, isso passa a ser uma tarefa de implementação normal, fora desta skill.
