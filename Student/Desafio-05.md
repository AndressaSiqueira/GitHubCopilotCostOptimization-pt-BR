# Desafio 05 - Competição de Token Golf 🏌️

[< Desafio anterior](./Desafio-05.md) - **[Início](../README.md)**

## Introdução

O objetivo do **Token Golf** é entregar uma solução que funcione bem, gastando o mínimo possível de créditos. Todas as equipes vão construir a mesma aplicação. Para competir, ela precisa atender aos requisitos; não basta gastar pouco e entregar algo incompleto.

Use o que aprendeu sobre contexto, escolha de modelos, organização da sessão e especificações. Antes do evento, o instrutor deve construir uma solução que cumpra os mesmos requisitos e medir seu custo. Esse será o custo de referência, chamado de **"par"**, como no golfe. Se não for possível medir, a competição fica sem esse valor de referência.

## Descrição

Cada equipe vai criar um **painel de clima**, começando do zero. Não há projeto inicial nem especificação pronta. Você escolhe as tecnologias, como organizar o projeto, quais modelos usar e como preparar prompts, instruções e arquivos de contexto. A avaliação considera **custo, funcionamento e qualidade da interface**, não apenas tokens.

Você terá **60 minutos**: 5 para entender as regras, 45 para implementar e medir, e 10 para discutir os resultados. Não retire requisitos para gastar menos.

### Requisitos da aplicação

O painel deve permitir buscar uma cidade, consultar o clima atual e ver as últimas cinco cidades pesquisadas.

- Ao buscar uma cidade, mostre seu nome, temperatura, condição do tempo, umidade e velocidade do vento
- Exiba as últimas cinco cidades pesquisadas
- Escolha as tecnologias de frontend, a fonte de dados, o estilo visual e a organização dos componentes que considerar mais econômicos para implementar
- Use dados reais e identifique a fonte e as unidades. Mostre mensagens de carregamento, cidade não encontrada e falha de rede; não apresente dados inventados como se fossem atuais

### Avaliação comum

Todas as equipes serão avaliadas pelos mesmos critérios:

| O que será avaliado | Critérios e como demonstrar |
|---|---|
| Funcionamento (obrigatório) | Uma cidade válida mostra os cinco campos; após seis buscas, ficam só as cinco últimas; o histórico continua após recarregar a página; cidade inválida e falha de rede geram mensagens claras; não há backend |
| Interface (UI, 0–2 por item) | Texto legível e unidades claras; busca e histórico fáceis de usar; indicação de carregamento/erro; organização em tela estreita; rótulos e uso por teclado. 0 = ausente, 1 = parcial, 2 = consistente, com demonstração |
| Custo | Consumo de todas as interações, da preparação dos prompts/especificação à verificação final, incluindo revisões, correções e novas sessões. Informe fonte, unidade, modelo e data |

Primeiro, confira se a aplicação funciona como pedido. Depois, compare custo e nota da interface (0–10) **separadamente**, sem somar créditos a pontos. Uma solução incompleta não vence por ser barata. Se uma interface melhor custar mais, explique o ganho e o custo adicional; não apresente isso como retorno financeiro sem medir.

Podem ser reconhecidos o **menor custo entre aplicações que atendem aos requisitos** e o **melhor equilíbrio entre custo, funcionamento e interface**, com base nos critérios acima. Se não houver custos medidos e comparáveis, avalie a qualidade, mas não anuncie uma equipe vencedora por economia.

### Registro obrigatório de uso

Siga a [regra de medição do Desafio 00](./Desafio-00.md#regra-de-medição-para-todo-o-workshop). O Copilot pode organizar registros, não inventar números.

| Etapa/sessão | Modelo | Uso real (entrada/saída/cache/créditos disponíveis) | Fonte e intervalo | Custo estimado, se mensurável | Funcionalidade/UI | Retrabalho |
|---|---|---|---|---|---|---|
| Preparação | | | | | | |
| Implementação e correções | | | | | | |
| Validação e total | | | | | | |

Se um dado não estiver disponível, registre isso em vez de preencher zero. Separe consumo de IA, despesas com API/Codespaces e tempo de trabalho humano. Não coloque chaves privadas no frontend. Antes da competição, confira se o navegador consegue consultar a fonte de dados, se ela permite esse acesso (CORS) e quais são seus limites de uso.


## Critérios de sucesso

Ao terminar, confira se você consegue:

- Demonstrar um painel de clima funcional, sem backend
- Verificar que a pesquisa de uma cidade exibe seu nome, temperatura, condição do tempo, umidade e velocidade do vento
- Mostrar as últimas cinco cidades pesquisadas e manter esse histórico após recarregar a página, usando armazenamento local
- Explicar quais técnicas usou para controlar o consumo de créditos
- Apresentar uma captura do painel funcionando e o consumo final de créditos, se disponível
- Entregar o registro de uso e suas fontes, a verificação dos requisitos e a nota justificada da interface. Indicar os dados que não estavam disponíveis

## Recursos de aprendizagem

- [Otimizar o uso de IA no VS Code](https://code.visualstudio.com/docs/agents/guides/optimize-usage)
- [Guia de engenharia de prompts](https://www.promptingguide.ai/)
- [Fundamentos do desenvolvimento orientado por testes](https://martinfowler.com/bliki/TestDrivenDevelopment.html)

## Dicas

- Antes de pedir código, descreva o que a aplicação precisa fazer e como você vai conferir o resultado
- Escreva primeiro testes para comportamentos ainda não implementados. Use os resultados para orientar e verificar as alterações
- Escolha o modelo conforme a complexidade de cada parte da tarefa
- Acompanhe os créditos ao longo do processo, não apenas no final
- Se o Copilot repetir tentativas sem resolver o problema, avalie limpar a conversa ou abrir outra com o contexto necessário. Inclua esse trabalho no registro de uso
- O caminho mais rápido nem sempre é o mais barato. Considere também o trabalho de planejamento, o resultado e o uso medido, sem prometer uma economia fixa
