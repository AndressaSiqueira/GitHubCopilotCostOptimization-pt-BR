# Desafio 05 - Gerenciamento da janela de contexto (REMOVER)

[< Desafio anterior](./Desafio-04.md) - **[Início](../README.md)** - [Próximo desafio >](./Desafio-06.md)

## Pré-requisitos

- Localize os [arquivos iniciais do CityScout NYC](./Resources/Challenge-02-NYCApp/). **Não é necessário concluir o Desafio 02**
- Conheça as opções de sessão do Desafio 04. Ele ajuda na preparação, mas não é obrigatório para esta atividade
- Confira com o instrutor como executar o projeto no ambiente do workshop; os arquivos fornecidos são trechos de rotas e dados

## Introdução

A **janela de contexto** é o espaço que o modelo tem para considerar mensagens, instruções, anexos e resultados de ferramentas. Conforme a conversa avança, esse espaço fica mais ocupado e há mais histórico para processar a cada pedido.

Um histórico longo ou cheio de informações que não ajudam na tarefa pode prejudicar a resposta. Isso não acontece sempre nem a partir de uma porcentagem fixa. Você vai comparar uma conversa sem gerenciamento manual com outra em que decide quando resumir ou recomeçar, anotando qualidade e uso disponível.

## Descrição

Você vai adicionar **quatro funcionalidades ao CityScout NYC** e repetir o trabalho em duas sessões: A, sem gerenciar o contexto manualmente, e B, escolhendo quando resumir ou iniciar outra conversa. As tarefas passam por eventos, restaurantes e bairros para que você observe o que muda ao trocar de assunto.

### A tarefa: adicione quatro funcionalidades ao CityScout

No [projeto NYC](./Resources/Challenge-02-NYCApp/), implemente estas funcionalidades na ordem:

- **Funcionalidade 1 – Filtrar restaurantes:** Em `GET /restaurants`, permita filtrar por `borough`, por `cuisine` ou pelos dois (por exemplo, `/restaurants?borough=Brooklyn&cuisine=Mexican`). Sem filtros, retorne a lista completa.
- **Funcionalidade 2 – Mostrar um bairro e seus restaurantes:** Adicione `GET /neighborhoods/:name`. A resposta deve trazer o objeto do bairro e, dentro dele, uma lista dos restaurantes desse bairro. Relacione os dados de `neighborhoods.ts` e `restaurants.ts`.
- **Funcionalidade 3 – Paginar as três listas:** Adicione `?page=N&limit=N` a `/events/free-this-week`, `/restaurants` e `/neighborhoods`. Sem esses parâmetros, use página 1 e limite 10. Retorne `{ page, limit, total, data }`.
- **Funcionalidade 4 – Validar entradas e tratar erros:** Em todas as rotas, retorne `400 Bad Request` para parâmetros de consulta inválidos e `404 Not Found` para recursos não encontrados.

As tarefas envolvem vários arquivos. Ao concluir cada funcionalidade, você terá um ponto de parada para avaliar se vale manter, resumir ou recomeçar a conversa.

### Preparação: o mesmo original para A e B

1. Comece com uma cópia limpa dos arquivos iniciais. Confira se `/events/free-this-week` já retorna eventos gratuitos dos próximos sete dias, em ordem de data e no formato `{ count, events }`, como na Parte 2 do Desafio 02. Se precisar, ajuste apenas essa rota com o instrutor antes de começar. Não é necessário reorganizar as instruções como no Desafio 02.
2. Guarde essa versão original **fora das pastas que serão abertas nas execuções**. Crie duas cópias idênticas, `cityscout-a` e `cityscout-b`, com o mesmo código, dados, instruções e configuração. Abra uma por vez e não copie o resultado de A para B.
3. Use o mesmo modelo, esforço de raciocínio, ferramentas e critérios de verificação. Se aproveitar instruções reorganizadas no Desafio 02, use a **mesma versão** nas duas cópias.
4. Confira se há eventos que permitam testar o período de sete dias. Se as datas forem antigas, combine com o instrutor uma data de referência ou a atualização dos dados de teste **antes de criar as duas cópias**. Os dados devem ser iguais em A e B; uma lista vazia não permite verificar a paginação.
5. Anote a preparação separadamente, sem contar seu custo só para A ou B. Se preferir reutilizar a mesma pasta, guarde os resultados de A e depois restaure **todos** os arquivos originais. Remova apenas os arquivos que A gerou. Limpar o chat não desfaz alterações no projeto; não desfaça o trabalho de outras pessoas.

Nas duas execuções, confira os mesmos casos: cada filtro sozinho, os filtros combinados e a busca sem filtro; bairro existente e inexistente; paginação com e sem parâmetros nas três rotas; entradas inválidas e recursos não encontrados. Anote falhas e correções.

### Execução A – Continue na mesma conversa

Implemente as quatro funcionalidades na mesma conversa, sem pedir uma compactação ou resumo **manual**:

- Passe de uma funcionalidade para a próxima sem limpar o histórico
- Não abra novas sessões entre as funcionalidades
- Anote os créditos disponíveis ao terminar cada funcionalidade
- Observe se a qualidade muda conforme a conversa avança. Por exemplo:
  - O Copilot esquece um requisito e usa formatos de paginação diferentes nas rotas
  - Propõe soluções contraditórias, como formatos de erro diferentes para o mesmo caso
  - Repete perguntas que você já respondeu
  - Exige mais correções ou retrabalho

Depois de cada funcionalidade, anote um exemplo do que funcionou e do que piorou, se houver.

O cliente pode compactar o histórico automaticamente, mesmo em A. Anote se e quando isso acontecer; não desabilite recursos internos para provocar uma piora.

### Execução B – Gerencie o contexto entre as funcionalidades

Antes de começar, confira se está usando `cityscout-b` ou uma pasta restaurada ao original, **sem as funcionalidades feitas em A**. Abra uma conversa nova e implemente as mesmas quatro funcionalidades. Nos pontos de parada, escolha quando usar:

- `/compact` ou a ação de compactação do cliente: resumir o histórico e continuar
- `/clear`, se disponível: limpar a conversa e fornecer novamente o contexto necessário
- Uma nova sessão pela interface, ou `/new`, se disponível: recomeçar com o contexto relevante para a próxima tarefa

A ideia é manter o contexto útil e avaliar se isso ajuda a controlar o custo. Some os créditos de todas as funcionalidades e sessões usadas em B e compare com A. Anote cada ação de gerenciamento de contexto e por que a escolheu.

Use a [regra de medição do Desafio 00](./Desafio-00.md#regra-de-medição-para-todo-o-workshop).

| Execução | Funcionalidade | Ação de contexto (manual/automática) | Uso/custo real e fonte | Qualidade/casos verificados | Retrabalho |
|---|---|---|---|---|---|
| A | Registrar 1–4 e total | | | | |
| B | Registrar 1–4 e total | | | | |

### Limitações e interpretação

O projeto é pequeno. Mesmo com as trocas de assunto, a janela pode ser suficiente para todo o trabalho, e o cliente pode compactar o histórico automaticamente. Diferenças pequenas ou inexistentes também são resultados válidos.

O modelo pode responder de formas diferentes a cada vez. A ordem das execuções, instalações, cache e suas intervenções também afetam o resultado. Não tente provocar piora ou economia. Se repetir a comparação, use novas cópias do original, alterne a ordem de A e B e registre todas as execuções. Sem dados de uso confiáveis, compare apenas a qualidade e as ações observadas.

**Validação manual:** antes do workshop, confira os comandos disponíveis e o que a versão e o modelo escolhidos permitem observar. Limites e comportamentos do Copilot CLI podem ser diferentes dos do VS Code. Não atribua toda mudança de uso à janela de contexto.

## Critérios de sucesso

Ao terminar, confira se você consegue:

- Mostrar exemplos de perda de qualidade em A ou registrar que isso não aconteceu
- Comparar os créditos disponíveis de A e B para as mesmas quatro funcionalidades, indicando os dados que não conseguiu obter
- Avaliar se a estratégia de B mudou o gasto e a qualidade, sem exigir economia
- Explicar as vantagens e desvantagens de `/compact`, `/clear` e iniciar uma nova sessão
- Apresentar os registros das duas execuções: ações de contexto, créditos disponíveis por funcionalidade e total
- Confirmar que A e B partiram de arquivos idênticos e que todas as quatro funcionalidades foram implementadas nas duas

## Recursos de aprendizagem

- [Gerenciamento de contexto no GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/context-management)
- [Gerenciar sessões no VS Code](https://code.visualstudio.com/docs/agents/run/sessions/manage-sessions)
- [Gerenciamento de conversas longas com assistentes de IA](https://www.promptingguide.ai/)

## Dicas

- Priorize uma comparação justa, não terminar mais rápido
- Implemente os mesmos requisitos em A e B
- Anote os créditos após cada funcionalidade para identificar onde houve mais consumo
- Não há uma única escolha certa para B. `/compact`, `/clear` e `/new` têm vantagens e desvantagens
- A compactação guarda um resumo, não todos os detalhes. Inclua o uso dessa operação quando disponível e não presuma que ela preserve o cache
- Ao limpar ou iniciar uma conversa, você precisa fornecer novamente o contexto necessário. Isso também pode consumir tokens e não garante menor custo por pedido
- Escolha a ação conforme o que a próxima tarefa precisa saber do trabalho anterior
