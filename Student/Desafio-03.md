# Desafio 03 - Seleção de modelos e restrições de saída

[< Desafio anterior](./Desafio-02.md) - **[Início](../README.md)** - [Próximo desafio >](./Desafio-04.md)

## Introdução

Nem toda tarefa precisa do modelo mais poderoso. Na cobrança baseada em uso, o custo **não** é apenas o preço por token do modelo. Considere:

> **Custo total = soma dos custos medidos de todas as chamadas e tentativas**, com as tarifas aplicáveis a entrada, saída e cache.

As *tentativas* são o que as pessoas esquecem. Um modelo de menor custo pode resolver uma tarefa simples, mas também pode exigir mais iterações, revisão ou retrabalho em outra tarefa. Um modelo de maior custo também pode falhar. Compare o custo para obter um resultado útil, não presuma qualidade apenas pelo preço.

Neste desafio, você executará o **mesmo prompt em um modelo básico e em um modelo premium** para dois tipos de tarefa muito diferentes. Primeiro, uma tarefa **fácil e verificável**; depois, uma tarefa **aberta**, sem gabarito. Em cada execução, você mede o **resultado** — *ele acertou ou qual é a qualidade da resposta?* — e o **custo de tokens**. A partir desses dados, você desenvolverá a habilidade que é o verdadeiro foco deste desafio: decidir *qual modelo usar para cada trabalho.*

> **Conceito-chave:** Menor custo por solicitação não é o mesmo que menor custo por *resultado*.

### Por que isso importa para a programação

Este desafio usa um prompt rápido e verificável e um prompt aberto de planejamento para que você vivencie os dois lados dessa relação de custo-benefício. Mas a lição é a mesma que você enfrenta sempre que programa com o Copilot: um agente constantemente **raciocina dentro de uma tarefa** — escolhendo a lógica, ponderando opções e avaliando se sua própria saída é boa. É exatamente aí que um modelo mais fraco fica aquém — às vezes *errado com confiança*, às vezes apenas superficial. A seleção do modelo determina a qualidade desse raciocínio, não apenas se alguma saída é produzida. Escolha o modelo adequado ao *pensamento* que a tarefa exige.

## Descrição

Você executará **duas tarefas**, cada uma em **dois modelos**:

- Um **modelo básico** — neste exercício, o modelo com menor tarifa aplicável entre os disponíveis.
- Um **modelo premium** — neste exercício, o modelo com maior tarifa aplicável entre os disponíveis, para comparar capacidade, qualidade e custo.

> Esses nomes são rótulos didáticos, não garantias de gratuidade ou categorias de cobrança. Escolha modelos disponíveis no **seletor de modelos** e confira as [tarifas oficiais vigentes](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing). Não use multiplicadores legados para calcular custo por tokens.

Para cada execução, registre o **resultado** (correto/incorreto ou qualidade) e o **uso real**, seguindo a [regra de medição do Desafio 00](./Desafio-00.md#regra-de-medição-para-todo-o-workshop). Sem contagens confiáveis, marque tokens/custo como não disponíveis e compare qualitativamente; comprimento do texto não é medida de tokens.

### Condições equivalentes

- Mesma tarefa, prompt, contexto inicial, anexos e instruções
- Mesmos critérios de aceitação, definidos antes das execuções
- Conversa nova para cada combinação tarefa/modelo, sem a resposta do outro modelo
- Ambiente semelhante: mesmas versões do cliente, workspace, permissões e ferramentas
- Registre modelo, esforço de raciocínio disponível e condições de rede; não altere ferramentas ou instruções entre os modelos

> **Regra — apenas a primeira tentativa:** Execute cada prompt **uma vez** por modelo e registre o que receber. Não oriente, execute novamente ou reformule em busca de um resultado melhor. O objetivo é ver o que cada modelo produz *na primeira tentativa* para cada tipo de tarefa.

> **Uma observação sobre a variabilidade:** preserve a primeira tentativa de cada modelo. Se fizer repetições para investigar variação, execute a mesma quantidade para ambos, em conversas novas, e registre todas separadamente. Não selecione apenas a melhor resposta.

---

## Parte 1 — Uma tarefa fácil (compare correção e custo)

Forneça este prompt exato a **ambos** os modelos:

```
Ordene estes números de versão de software do mais antigo para o mais recente e liste-os
em ordem, separados por vírgulas: 1.9.0, 1.10.0, 1.2.0, 1.11.0, 1.9.5
```

✅ Resposta correta: `1.2.0, 1.9.0, 1.9.5, 1.10.0, 1.11.0`

### Registre

| | Modelo básico | Modelo premium |
|---|---|---|
| Correto? | ? | ? |
| Total de tokens | ? | ? |
| Créditos/custo real ou estimado, unidade e fonte | ? | ? |
| Retrabalho necessário | ? | ? |

### O que observar

Verifique se ambos acertaram e compare uso e custo disponíveis para a **mesma resposta correta**. Explicações adicionais podem não trazer benefício para esta tarefa, mas não presuma qual modelo produzirá mais tokens ou vencerá.

---

## Parte 2 — Uma tarefa aberta (avalie a *qualidade*, não uma resposta certa)

A Parte 1 tinha uma resposta verificável. **A maior parte do trabalho real não tem.** Quando você planeja uma funcionalidade, projeta um schema ou define o escopo de um projeto com o Copilot, não há gabarito — *você* precisa avaliar se a saída é boa. Esse discernimento é a habilidade que esta parte desenvolve, e é onde a escolha do modelo mais importa.

Forneça este prompt exato a **ambos** os modelos:

```
Quero construir uma aplicação de pickleball. Produza um plano de implementação.
Primeiro, faça todas as perguntas de esclarecimento de que precisar. Depois, identifique os
5 principais riscos ou complexidades ocultas que poderiam inviabilizar este projeto
e destaque-os no plano.
```

Observe que o prompt é **deliberadamente vago** ("uma aplicação de pickleball" — para fazer *o quê*?). Isso é intencional: um modelo forte deve *perceber a lacuna e perguntar* antes de planejar. A pergunta sobre riscos então força o modelo a realmente **pensar**, não apenas preencher um modelo de documento.

### Registre e avalie

Não há uma resposta correta; portanto, avalie cada resposta com base nestes critérios:

| Critério | Modelo básico | Modelo premium |
|---|---|---|
| Fez perguntas de esclarecimento *antes* de planejar? (quantas, quão pertinentes) | ? | ? |
| Os 5 principais riscos são genéricos ("aumento descontrolado de escopo, orçamento") ou realmente perspicazes? | ? | ? |
| O plano é específico de *pickleball* — ou um modelo genérico para "qualquer aplicação"? | ? | ? |
| Você confiaria nele o suficiente para começar a construir? | ? | ? |
| Total de tokens | ? | ? |
| Créditos/custo real ou estimado, unidade e fonte | ? | ? |
| Revisões/intervenções necessárias antes de implementar | ? | ? |

### O que observar

Observe se o modelo segue em frente sem esclarecer o escopo ou apresenta um plano genérico. Esse comportamento pode ocorrer em qualquer nível; avalie as evidências com a mesma rubrica.

Procure perguntas pertinentes (reserva de quadras? combinação de jogadores/ranking? acompanhamento de placares? agendamento de ligas? quem são os usuários?) e riscos específicos — reservas duplicadas/concorrência, justiça do ranking, sincronização de placares, privacidade da geolocalização, ausências e cancelamentos. Não exija todos esses exemplos: julgue a pertinência para o escopo e não apenas o volume do texto.

> **A relação com o custo:** um plano superficial pode adiar custo para revisão e implementação. Um plano mais caro pode reduzir esse esforço, mas isso é uma hipótese a verificar, não economia medida neste exercício de planejamento.

### Perguntas a responder

1. No plano de qual modelo você realmente confiaria o suficiente para começar a construir — e por quê?
2. Se houve uso/custo adicional no modelo premium, ele trouxe valor real aqui? O que, especificamente?
3. Esta tarefa não tem uma "resposta certa". Como você decidiu qual saída era *melhor*? O que fez a diferença?

---

## Parte 3 — Compare os resultados e decida

Reúna suas medições em uma tabela:

| Tarefa | Básico: resultado/uso/custo | Premium: resultado/uso/custo | Fusion: resultado/uso/custo | Retrabalho | Escolha e justificativa |
|---|---|---|---|---|---|
| Parte 1 (fácil, verificável) | | | | | |
| Parte 2 (aberta) | | | | | |

### Custo por execução vs. custo por resultado útil

- **Custo por execução:** todas as chamadas de uma execução, mesmo quando a resposta falha
- **Custo por resultado útil:** custo acumulado de tentativas e correções até cumprir os mesmos critérios de aceitação; registre também tempo de revisão humana e retrabalho
- Para um conjunto de tentativas, custo acumulado dividido pelo número de resultados aceitos só é calculável com resultados aceitos e custo medido. Sem resultados aceitos, não há custo por resultado útil calculável
- Nesta rodada de primeira tentativa, uma falha continua sendo falha. Registre retrabalho requerido, mas não invente o custo de iterações que não foram executadas

### Execução prática com Copilot Fusion

Depois das execuções manuais, repita **os dois prompts** em conversas novas com **Copilot Fusion**, mantendo o contexto e a rubrica. Escolha o nível disponível, registre-o e mantenha-o constante entre as tarefas. Preencha a coluna Fusion com uso real e qualidade.

Fusion é um roteador/orquestrador, **não um modelo fixo**. Pode selecionar modelos e padrões de execução diferentes por solicitação. Após a resposta, consulte os modelos usados quando a interface os mostrar; não deduza chamadas internas, tokens ou custo a partir da resposta final.

Se houver outros níveis Fusion disponíveis, compare-os nas mesmas condições e registre cada execução separadamente. Verifique ofertas e tarifas na documentação vigente, sem fixar descontos ou multiplicadores no exercício.

**Validação manual:** se Fusion não estiver disponível para o plano/políticas do parceiro, registre o bloqueio e realize uma demonstração ao vivo do instrutor em ambiente autorizado. Não substitua essa prática por números históricos nem simule uma execução Fusion.

### Perguntas a responder

1. Na tarefa **fácil**, qual modelo ofereceu o melhor *custo-benefício* (resposta correta e custo mensurável menor)?
2. Na tarefa **aberta**, eventual uso adicional trouxe profundidade, perguntas de esclarecimento ou riscos relevantes que justificam seu custo?
3. Se você executasse a tarefa **fácil** **10.000 vezes por dia**, qual modelo escolheria? Só projete custo com medidas reais e tarifas vigentes, identificando a projeção e suas limitações.
4. Como você decidiria, *antes* de executar uma tarefa, se ela é uma tarefa da "Parte 1" (bem definida → básico) ou da "Parte 2" (aberta, exige muito discernimento → premium)?

---

## Parte 4 — Classifique suas próprias tarefas

A habilidade que este desafio desenvolve é a *previsão*: saber de qual nível uma tarefa precisa **antes** de gastar qualquer coisa.

1. Anote **duas tarefas reais** do seu próprio trabalho — uma que você acha que um modelo básico consegue realizar e outra que você acha que precisa de um modelo premium.
2. Para cada uma, preveja o nível e **por quê** (Ela é bem definida ou precisa de raciocínio em várias etapas / discernimento?).
3. Execute cada tarefa em **ambos** os níveis e verifique sua previsão. Você acertou? Anote quaisquer surpresas.

| Sua tarefa | Nível previsto | Melhor nível observado | Sua previsão estava certa? |
|---|---|---|---|
| 1. | | | |
| 2. | | | |

---

## Opcional — Restrições de saída

Tokens de saída geralmente custam mais que tokens de entrada, e restringir o que um modelo *produz* é uma alavanca que você controla em **todos** os modelos.

Escolha uma tarefa em que o modelo seja **detalhado por padrão** — por exemplo, pedir uma pequena função:

```
Escreva uma função Python que verifique se uma string é um palíndromo.
```

Execute-a no modelo básico e, em seguida, execute-a novamente com uma restrição de saída adicionada:

```
Escreva uma função Python que verifique se uma string é um palíndromo.
Retorne apenas o código. Sem explicação, sem blocos delimitados de Markdown.
```

Registre a diferença de tokens quando disponível e verifique a correção de ambas as funções. Restringir a saída — "apenas código", "apenas a resposta", "explique em menos de 50 palavras", um schema JSON — pode reduzir geração desnecessária, mas não garante código idêntico ou custo menor.

> Observação: as restrições reduzem os tokens de **saída**. Elas ajudam mais quando o modelo, sem elas, encheria a resposta de explicações. Elas **não** transformam uma resposta superficial em uma boa resposta (veja a Parte 2) e têm pouco efeito quando a saída já é concisa ou quando os tokens ocultos de "pensamento" de um modelo de raciocínio predominam.

## Critérios de sucesso

Para concluir este desafio com sucesso, você deve ser capaz de:

- Executar o mesmo prompt em um modelo básico e em um modelo premium para ambas as tarefas
- Registrar o resultado (correto/incorreto ou nota de qualidade), o uso disponível e a fonte das quatro execuções manuais
- Comparar correção e custo na tarefa fácil, sem pressupor um vencedor
- Na tarefa aberta de planejamento, avaliar a *qualidade* de cada modelo segundo os critérios (perguntas de esclarecimento, profundidade dos 5 principais riscos, especificidade, confiança para começar) e explicar a partir de qual plano você construiria
- Classificar duas tarefas reais do seu próprio trabalho por nível e verificar sua previsão
- Executar os dois prompts com Fusion ou registrar a indisponibilidade e a demonstração ao vivo, comparando com seleção manual
- Distinguir custo por execução de custo por resultado útil e contabilizar retrabalho
- (Opcional) Demonstrar uma redução de tokens adicionando uma restrição de saída a uma tarefa com resposta detalhada

## Recursos de aprendizagem

- [Modelos disponíveis no GitHub Copilot](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
- [Sobre o GitHub Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion)
- [Engenharia de prompts: técnicas de formatação de saída](https://www.promptingguide.ai/)
- [Modelos e preços do GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)

## Dicas

- Some custos reais por categoria de tokens e por chamada; uma resposta errada pode exigir novas tentativas e revisão.
- O modelo básico é ótimo para trabalhos bem definidos e com pouca ambiguidade — e é um desperdício *evitá-lo* nesses casos.
- Um modelo mais caro pode justificar sua tarifa se entregar um resultado útil com menos retrabalho; confirme isso na tarefa.
- Restrições de saída podem reduzir texto desnecessário — peça apenas a resposta quando não precisar de explicações e valide o resultado.
- O melhor modelo não é o mais inteligente — é aquele que retorna uma resposta *correta* pelo menor custo total.

## Perguntas para reflexão

1. Descreva uma tarefa real do seu próprio trabalho que seja uma tarefa da "Parte 1". Qual modelo você usaria e por quê?
2. Descreva uma tarefa real da "Parte 2" — aberta, que exige muito discernimento. Como você justificaria a tarifa maior com qualidade e retrabalho medidos?
3. Como você poderia combinar modelos básicos e premium em um único fluxo de trabalho para minimizar o custo total (por exemplo, o modelo básico cria rascunhos e o premium revisa)?
