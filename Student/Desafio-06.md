# Desafio 06 - Competição de golfe de tokens 🏌️

[< Desafio anterior](./Desafio-05.md) - **[Início](../README.md)**

## Introdução

Golfe de tokens é a arte de obter código de alta qualidade com o mínimo gasto de créditos. Neste desafio final, as equipes competem para concluir a mesma tarefa de programação com o menor consumo de créditos, atendendo a todos os critérios de aceitação. É aqui que você aplica tudo o que aprendeu: engenharia de contexto, seleção de modelos, higiene da sessão e desenvolvimento orientado por especificação.

Seu instrutor deve concluir esta tarefa antes do evento e estabelecer uma pontuação "par" com uso **medido** de uma solução que passe nos mesmos critérios. Se não houver medição verificável, o par fica indisponível; não crie um valor de referência.

## Descrição

Cada equipe constrói a mesma aplicação do zero: um painel de condições meteorológicas. Não há uma base de código inicial nem uma especificação pronta entregue a você — você decide a estrutura do projeto, a abordagem dos prompts, a escolha do modelo e quaisquer instruções do Copilot ou arquivos de contexto que configurar. Compare **custo, funcionalidade e qualidade da interface**, não apenas tokens.

Mantenha o formato completo: 60 minutos (5 para regras, 45 para implementação/medição, 10 para discussão). Não reduza requisitos para alcançar uma pontuação menor.

### Requisitos da aplicação

Construa um painel de condições meteorológicas. Um usuário deve ser capaz de pesquisar uma cidade e ver suas condições meteorológicas atuais, e o painel também deve mostrar as últimas cinco cidades pesquisadas pelo usuário.

- Permita que um usuário pesquise uma cidade e exiba suas condições meteorológicas: nome da cidade, temperatura, condição do tempo, umidade e velocidade do vento
- Mostre as últimas cinco cidades pesquisadas pelo usuário
- Use a stack de frontend, a fonte de dados meteorológicos, a abordagem de estilização e a estrutura de componentes que você considerar mais econômicas para construir
- Use dados reais de uma fonte identificada; informe unidades e trate cidade não encontrada, carregamento e falha de rede sem apresentar dados inventados como atuais

### Avaliação comum

Antes de começar, todas as equipes devem conhecer a mesma rubrica:

| Dimensão | Critérios e evidência |
|---|---|
| Funcionalidade (obrigatória) | Busca de cidade válida exibe os cinco campos; seis buscas deixam apenas as cinco últimas; histórico persiste após recarregar; cidade inválida e falha de rede têm feedback claro; somente frontend |
| Qualidade da UI (0–2 por item) | Legibilidade/unidades; clareza da busca e do histórico; feedback de carregamento/erro; layout em tela estreita; rótulos e navegação por teclado. 0 = ausente, 1 = parcial, 2 = consistente, com demonstração |
| Custo | Uso real de todas as interações desde preparação dos prompts/especificação até a validação final, inclusive revisões, correções e novas sessões; fonte, unidade, modelo e data |

Primeiro verifique funcionalidade. Entre soluções aprovadas, compare o custo ao lado da pontuação de UI (0–10), sem somar créditos a notas. Uma solução incompleta não vence por ser barata. Uma UI melhor com custo maior pode representar melhor retorno; explique o ganho observado e o custo adicional, sem declarar um ROI financeiro não medido.

Podem ser reconhecidos **menor custo entre soluções funcionais** e **melhor equilíbrio custo/funcionalidade/UI**, com justificativa pela rubrica. Sem custos comparáveis verificáveis, avalie qualidade, mas não anuncie vencedor financeiro.

### Registro obrigatório de uso

Siga a [regra de medição do Desafio 00](./Desafio-00.md#regra-de-medição-para-todo-o-workshop). O Copilot pode organizar registros, não inventar números.

| Etapa/sessão | Modelo | Uso real (entrada/saída/cache/créditos disponíveis) | Fonte e intervalo | Custo estimado, se mensurável | Funcionalidade/UI | Retrabalho |
|---|---|---|---|---|---|---|
| Preparação | | | | | | |
| Implementação e correções | | | | | | |
| Validação e total | | | | | | |

Registre dados ausentes como "não disponível", nunca zero. Diferencie custo de uso de IA, despesas da API/Codespaces e esforço humano. Não exponha chaves privadas no frontend; confirme acesso, CORS e limites da fonte antes da competição.


## Critérios de sucesso

Para concluir este desafio com sucesso, você deve ser capaz de:

- Demonstrar um painel de condições meteorológicas funcional, sem backend
- Verificar que a pesquisa de uma cidade exibe seu nome, temperatura, condição do tempo, umidade e velocidade do vento
- Mostrar que as últimas cinco cidades pesquisadas são exibidas e persistem após a atualização da página usando armazenamento local
- Demonstrar as técnicas utilizadas para alcançar sua pontuação final de uso de créditos
- Mostrar uma captura de tela do painel funcionando junto com seu uso final de créditos
- Entregar a ficha de uso com fontes reais (ou indisponibilidade explícita), checklist funcional e pontuação de UI justificada

## Recursos de aprendizagem

- [Otimizar o uso de IA no VS Code](https://code.visualstudio.com/docs/agents/guides/optimize-usage)
- [Guia de engenharia de prompts](https://www.promptingguide.ai/)
- [Fundamentos do desenvolvimento orientado por testes](https://martinfowler.com/bliki/TestDrivenDevelopment.html)

## Dicas

- Comece pela especificação, não pelo código — quais são os critérios de aceitação?
- Escreva primeiro testes que falhem para estabelecer seu ciclo determinístico de feedback
- Escolha seu modelo com base na complexidade de cada subtarefa
- Acompanhe os créditos ao longo do processo, não apenas no final
- Se ficar preso em um ciclo de alto custo, avalie limpar a conversa ou iniciar outra sessão com contexto relevante; registre o custo da recuperação
- O caminho mais rápido nem sempre é o mais barato; avalie o esforço de planejamento junto do resultado e do uso medidos, sem prometer uma economia fixa