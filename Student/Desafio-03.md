d# Desafio 03 - Seleção de modelos e restrições de saída

[< Desafio anterior](./Desafio-02.md) - **[Início](../README.md)** - [Próximo desafio >](./Desafio-04.md)

## Introdução

Nem toda tarefa precisa do modelo mais poderoso, mas o modelo mais barato por execução também nem sempre é a escolha mais econômica. Um modelo de menor custo pode exigir vários ajustes; um de maior custo pode entregar um resultado útil em menos tentativas. Cada tentativa consome tokens.

Neste desafio, você vai executar as mesmas tarefas com dois modelos de preços diferentes e com o Copilot Fusion. Depois, vai comparar:

- **custo por execução:** quanto cada chamada consumiu
- **custo por resultado útil:** quanto foi gasto, somando todas as tentativas, até obter uma resposta aceitável
- **qualidade e completude** da resposta
- **número de iterações** necessárias

> **Conceito-chave:** menor custo por execução não é o mesmo que menor custo por *resultado útil*.

## Como identificar e escolher modelos

Para comparar modelos, use a tabela oficial [Modelos e preços do GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing). Ela mostra, para cada modelo, a **categoria** e o preço por 1 milhão de tokens (entrada, saída e cache). O consumo é convertido em **créditos de IA**; segundo a documentação, 1 crédito equivale a US$ 0,01.

Três informações diferentes ajudam na escolha:

| Informação | O que significa | Onde consultar |
|---|---|---|
| **Categoria** (`Lightweight`, `Versatile` ou `Powerful`) | Descreve a capacidade do modelo. De modo geral, modelos Lightweight atendem tarefas mais simples e rápidas; Versatile, uso geral; Powerful, tarefas mais complexas. A tabela não define cada categoria, então confira a [comparação de modelos](https://docs.github.com/en/copilot/reference/ai-models/model-comparison) | Coluna *Category* da tabela de preços |
| **Menor ou maior custo** | Compara os **preços** por 1 milhão de tokens. Não é uma categoria oficial | Colunas *Input* e *Output* da tabela de preços |
| **Esforço de raciocínio** (`Low`, `Medium`, `High`) | Configuração **separada**, oferecida por alguns modelos no seletor do chat. Altera o quanto o modelo raciocina antes de responder | Seletor de modelos do Copilot Chat |

Categoria e preço podem apontar na mesma direção, mas são informações distintas. Selecionar esforço de raciocínio **Low** não transforma um modelo avançado em um modelo Lightweight: a categoria e o preço do modelo continuam os mesmos.

### Escolha os dois modelos da comparação

Você não precisa de modelos específicos. Use a [tabela oficial de preços](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing) como referência e escolha **dois modelos que estejam disponíveis no seu Copilot Chat**:

| Papel na comparação | Como escolher |
|---|---|
| Modelo de **menor custo** | Um modelo com preços de entrada e saída baixos na tabela, de preferência da categoria **Lightweight** |
| Modelo de **maior custo** | Um modelo com preços de entrada e saída maiores que os do primeiro, de preferência de uma categoria mais avançada, como **Versatile** |

Os dois modelos devem ter preços e capacidades diferentes. Preços, categorias e disponibilidade mudam; por isso, **antes de começar**:

1. Abra o seletor de modelos do Copilot Chat e veja quais modelos estão disponíveis. A lista depende do plano e das políticas da sua organização.
2. Procure esses modelos na tabela oficial e anote a categoria, o preço de entrada e o preço de saída de cada um.
3. Confirme que o modelo de maior custo tem preços maiores que o de menor custo. Se os preços forem muito próximos, escolha outro par ou registre essa limitação.
4. Anote os nomes, as categorias, os preços e a data da consulta na tabela de resultados. Copie os valores da tabela oficial; não invente preços nem classificações.

## Prepare a comparação

Para comparar de forma justa, mude **apenas o modelo**:

- Use o **mesmo prompt** nos dois modelos, exatamente como está escrito.
- Comece cada execução em uma **conversa nova**, a partir do mesmo estado do repositório: abra a mesma pasta (de preferência uma pasta vazia), sem anexos e sem alterações entre as execuções.
- Mantenha o ambiente e as outras configurações iguais: versão do VS Code e da extensão, instruções, ferramentas, permissões e rede.
- Use o **mesmo esforço de raciocínio** nos dois modelos, quando ambos o oferecerem. Se um deles não oferecer, anote "não disponível".
- Defina antes de começar o que é um **resultado aceitável** (critérios abaixo, em cada tarefa).

### Como registrar o consumo

Siga a [regra de medição do Desafio 00](./Desafio-00.md#regra-de-medição-para-todo-o-workshop). Anote os tokens e os créditos de IA **realmente exibidos** nos logs de uso (por exemplo, no **Summary** dos Agent Debug Logs) ou nos relatórios oficiais. Se um dado não estiver disponível, escreva **"não disponível"**: não use zero e não estime tokens pelo tamanho do texto.

Se a fonte mostrar apenas tokens, você pode calcular uma **estimativa** com os preços oficiais: `(tokens de entrada ÷ 1.000.000 × preço de entrada) + (tokens de saída ÷ 1.000.000 × preço de saída)`. Identifique-a como estimativa; ela não inclui cache nem outras categorias de uso.

### Como contar iterações

- A primeira resposta é a **iteração 1**. Preserve-a.
- Se ela não atender aos critérios, você pode pedir **até 2 ajustes curtos** na mesma conversa. Cada ajuste é mais uma iteração; some tokens e créditos de todas elas.
- Se, após 3 iterações, a resposta ainda não for aceitável, anote que o resultado útil **não foi alcançado**. Nesse caso, não calcule custo por resultado útil.

## Parte 1 — Tarefa específica: ordenar versões

Execute este prompt primeiro no modelo de **menor custo** e anote o resultado. Depois, repita no modelo de **maior custo** e anote.

```
Ordene estes números de versão de software do mais antigo para o mais recente e liste-os
em ordem, separados por vírgulas: 1.9.0, 1.10.0, 1.2.0, 1.11.0, 1.9.5
Retorne apenas a lista, sem explicações.
```

**Resultado aceitável:** a ordem correta, em uma única lista e sem explicações. Confira sem enviar o gabarito ao modelo: `1.2.0, 1.9.0, 1.9.5, 1.10.0, 1.11.0`.

Registre cada execução na [tabela de resultados](#registro-dos-resultados), incluindo as iterações necessárias.

## Parte 2 — Tarefa aberta: planejar uma lista de tarefas

Nesta tarefa não existe uma única resposta correta. Execute o prompt no modelo de **menor custo** e anote. Depois, repita no modelo de **maior custo** e anote.

```
Uma pequena equipe quer acompanhar suas tarefas.
Sugira 3 funcionalidades essenciais para uma aplicação simples e uma ordem de implementação.
Explique brevemente suas escolhas e indique 2 cuidados importantes.
Não escreva código.
```

**Resultado aceitável:** responda "sim" a todas as perguntas:

- Foram apresentadas 3 funcionalidades úteis, mantendo o escopo simples?
- A ordem de implementação faz sentido e está explicada?
- Os 2 cuidados são relevantes para a equipe?
- O plano é claro e respeita o pedido de não escrever código?

Por exemplo, cadastrar tarefas, indicar responsáveis e acompanhar o status são funcionalidades possíveis. Não exija esses exemplos: avalie a utilidade e a coerência das escolhas, não o tamanho do texto.

## Registro dos resultados

Preencha uma linha após cada execução. Escreva o nome do modelo escolhido em cada linha, copie categoria e preços da tabela oficial e anote a data da consulta: `____/____/______`. Preços em US$ por 1 milhão de tokens.

| Modelo | Tarefa | Categoria oficial | Preço de entrada | Preço de saída | Tokens de entrada consumidos | Tokens de saída consumidos | Créditos de IA consumidos | Nº de iterações | Tarefa concluída com sucesso? | Custo total para um resultado útil |
|---|---|---|---|---|---|---|---|---|---|---|
| Menor custo: ____________ | Específica | | | | | | | | | |
| Menor custo: ____________ | Aberta | | | | | | | | | |
| Maior custo: ____________ | Específica | | | | | | | | | |
| Maior custo: ____________ | Aberta | | | | | | | | | |
| Copilot Fusion (nível: ____) | Específica | | | | | | | | | |
| Copilot Fusion (nível: ____) | Aberta | | | | | | | | | |

Para obter o **custo total para um resultado útil**, some os créditos (ou o custo estimado) de todas as iterações até a resposta aceitável. Se ela não foi alcançada, escreva "não alcançado". As linhas do Fusion são preenchidas na Parte 3. Para o Fusion, escreva "não aplicável" na categoria e nos preços: ele não é um modelo fixo e pode usar modelos diferentes em cada etapa.

Você também pode usar o [modelo de medição](./Resources/Challenge-03-ModelSelection/modelo-de-medicao.md), que contém a mesma tabela.

## Parte 3 — Compare os resultados, experimente o Fusion e decida

### Compare as duas escolhas manuais

Reúna as quatro primeiras linhas da tabela e responda:

1. Na tarefa **específica**, qual modelo ofereceu o melhor *custo-benefício*: resposta aceitável com menor custo mensurável?
2. Na tarefa **aberta**, o uso adicional do modelo de maior custo trouxe funcionalidades mais úteis, uma ordem mais clara ou cuidados mais relevantes? Esses ganhos justificam o custo adicional?
3. Qual modelo precisou de **menos iterações** em cada tarefa? Isso mudou o custo total para um resultado útil?
4. Se você executasse a tarefa **específica** 10.000 vezes por dia, qual modelo escolheria? Só projete custo com dados medidos e preços atuais, e indique as limitações da projeção.
5. Antes de executar uma tarefa, qual modelo você escolheria e por quê? Trate a escolha como hipótese a verificar, não como garantia de qualidade pelo preço.

### Custo por execução e custo por resultado útil

- **Custo por execução:** soma de todas as chamadas de uma execução, mesmo quando a resposta não é aceitável.
- **Custo por resultado útil:** custo acumulado de todas as tentativas e correções até cumprir os mesmos critérios de aceitação. Registre também o tempo de revisão e os ajustes que você precisou fazer.
- **A execução mais barata não é necessariamente a mais econômica.** Um modelo de maior custo pode concluir a tarefa em menos iterações. Um modelo de menor custo pode concluir mais barato quando acerta de primeira. Só os dados medidos mostram qual caso ocorreu.

### Exercício prático: Copilot Fusion

Agora repita **as duas tarefas** com o **Copilot Fusion**, em conversas novas, com os mesmos prompts, a mesma pasta e as mesmas condições.

**Como o Fusion difere da seleção manual:**

| | Seleção manual | Copilot Fusion |
|---|---|---|
| Quem escolhe o modelo? | Você, no seletor de modelos | O próprio Fusion, a cada solicitação |
| O que é? | Um modelo específico | Um roteador e orquestrador que usa vários modelos, não um modelo fixo |
| Como executa? | Uma chamada ao modelo escolhido | Escolhe um padrão de execução: **Single** (um modelo), **Cascade** (um modelo rascunha e outro avalia se aceita ou escala) ou **Critique** (um modelo rascunha, outros o criticam e ele revisa) |
| Custo | Preços do modelo escolhido | Varia conforme os modelos e as chamadas usadas |

O Fusion tem níveis de esforço próprios (**Fusion Standard**, **Fusion High** e **Fusion Max**, conforme o seu plano). Eles são diferentes do esforço de raciocínio (Low, Medium, High) de um modelo. Veja a [documentação do Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion).

**Passos:**

1. Abra uma conversa nova, selecione **Copilot Fusion** no seletor de modelos e escolha um nível de esforço. Para o exercício, use o **Fusion Standard**, se disponível, e mantenha o mesmo nível nas duas tarefas.
2. Envie o prompt da **Parte 1**, avalie o resultado aceitável e anote tokens, créditos e iterações na linha do Fusion.
3. Abra outra conversa nova e repita com o prompt da **Parte 2**.
4. Após cada resposta, passe o mouse sobre o nome do nível de esforço abaixo da resposta para ver os modelos usados, quando a interface mostrar essa lista. Anote-os.
5. Compare com a seleção manual: qualidade, número de iterações, créditos e tempo de resposta.

Não deduza chamadas internas, tokens ou custo pela resposta final: use apenas o que os logs e a interface mostrarem. A documentação pode informar descontos temporários no Fusion; se houver, registre-os separadamente e **não presuma desconto**.

**Se o Fusion não estiver disponível** para o seu plano ou política: anote o bloqueio e acompanhe a demonstração do instrutor em um ambiente autorizado. Não simule uma execução nem use números históricos no lugar dela.

Depois, responda:

1. O Fusion mudou a qualidade da resposta, o custo ou o número de iterações em relação à seleção manual?
2. Você conseguiu saber quais modelos foram usados? Que informação a interface mostrou?
3. Em que tipo de tarefa você escolheria selecionar o modelo manualmente e em qual deixaria o Fusion decidir?

## O que é restrição de saída neste exercício?

É indicar **o formato e o limite da resposta**, para evitar conteúdo que você não pediu:

- Na tarefa específica: **"Retorne apenas a lista, sem explicações."**
- Na tarefa aberta: **3 funcionalidades**, **2 cuidados** e **"Não escreva código."**

Essas orientações já estão nos prompts e são iguais em todas as execuções. Elas podem evitar texto desnecessário, mas não garantem uma resposta correta ou mais barata. Como não há uma comparação com e sem restrições, o exercício não mede a economia causada por elas.

## Critérios de sucesso

Ao terminar, confira se você consegue:

- Explicar a diferença entre categoria, menor/maior custo e esforço de raciocínio
- Confirmar os modelos, as categorias e os preços na documentação oficial, ou registrar o modelo substituto
- Executar as duas tarefas com os dois modelos, com o mesmo prompt e as mesmas condições
- Registrar tokens, créditos, iterações e resultado, ou indicar "não disponível"
- Comparar custo por execução e custo por resultado útil, qualidade e número de iterações
- Executar as duas tarefas com o Copilot Fusion e explicar como ele difere da seleção manual, ou registrar o bloqueio e acompanhar a demonstração
- Justificar sua escolha de modelo para cada tarefa sem decidir apenas pelo preço

## Recursos de aprendizagem

- [Modelos e preços do GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)
- [Modelos disponíveis no GitHub Copilot](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
- [Comparação de modelos de IA](https://docs.github.com/en/copilot/reference/ai-models/model-comparison)
- [Sobre o GitHub Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion)
- [Engenharia de prompts: técnicas de formatação de saída](https://www.promptingguide.ai/)

## Dicas

- Some todas as chamadas e tentativas: uma resposta que precisa ser refeita custa mais do que o valor da primeira chamada.
- Um modelo de menor custo costuma ser suficiente para tarefas bem definidas e com pouca ambiguidade.
- Um modelo de maior custo pode compensar o preço se entregar um resultado útil com menos retrabalho; confirme isso com os seus dados.
- Menos tokens não significa necessariamente menor custo, pois os preços por token variam.
- Uma única tentativa não prova que um modelo será sempre melhor.

## Perguntas para reflexão

1. Descreva uma tarefa real do seu trabalho que se pareça com a Parte 1. Qual modelo você usaria e por quê?
2. Descreva uma tarefa real que se pareça com a Parte 2. Como você justificaria o custo maior de um modelo com qualidade e retrabalho medidos?
3. Como combinar modelos de menor e maior custo em um mesmo fluxo para reduzir o custo total? Por exemplo, um modelo rascunha e outro revisa.
