# Desafio 03 - Seleção de modelos e restrições de saída

[< Desafio anterior](./Desafio-02.md) - **[Início](../README.md)** - [Próximo desafio >](./Desafio-04.md)

## Objetivo

> **Qual modelo entrega uma resposta adequada para cada tarefa, com o menor custo observado?**

Você fará somente **quatro execuções**: uma tarefa específica e uma aberta no modelo **low**, depois as mesmas tarefas no modelo **high**. Execute, anote e compare. Não é necessário construir uma aplicação.

## Prepare a comparação

No seletor do GitHub Copilot Chat, escolha dois modelos disponíveis com tarifas diferentes:

- **Low:** o modelo de menor tarifa entre os dois escolhidos
- **High:** o modelo de maior tarifa entre os dois escolhidos

Esses nomes servem apenas para identificar o par neste exercício. Não são categorias oficiais nem garantem que um modelo seja melhor. Anote os nomes reais e confira os [preços atuais](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing).

- Abra uma **conversa nova em cada execução**, sem levar a resposta anterior.
- Mantenha os mesmos prompts, contexto inicial, anexos, instruções e ferramentas nos dois modelos.
- Anote a versão do editor/extensão e o nível de esforço de raciocínio, se essa opção estiver disponível. Mantenha essas opções iguais nos dois modelos quando ambos as oferecerem.
- Preserve a **primeira tentativa**, mesmo se houver erro. Não peça correções nem repita o prompt neste exercício.

## Parte 1 — Execute no modelo low e anote

### 1. Tarefa específica: ordenar versões

Selecione o modelo **low**, abra uma conversa nova e envie:

```
Ordene estes números de versão de software do mais antigo para o mais recente e liste-os
em ordem, separados por vírgulas: 1.9.0, 1.10.0, 1.2.0, 1.11.0, 1.9.5
Retorne apenas a lista, sem explicações.
```

**Confira, sem enviar o gabarito ao modelo:** `1.2.0, 1.9.0, 1.9.5, 1.10.0, 1.11.0`.

**Anote agora**, na linha **Low / Específica** da tabela abaixo: a resposta, se acertou e seguiu o formato pedido, os tokens e o custo disponíveis.

### 2. Tarefa aberta: planejar uma lista de tarefas

Abra outra conversa nova, mantenha o modelo **low** e envie:

```
Uma pequena equipe quer acompanhar suas tarefas.
Sugira 3 funcionalidades essenciais para uma aplicação simples e uma ordem de implementação.
Explique brevemente suas escolhas e indique 2 cuidados importantes.
Não escreva código.
```

**Anote agora** a resposta e o uso disponível na linha **Low / Aberta**. Não há gabarito único; avalie:

- As 3 funcionalidades são úteis e mantêm o escopo simples?
- A ordem de implementação faz sentido e está explicada?
- Os 2 cuidados são relevantes para a equipe?
- O plano é claro e respeita o pedido de não escrever código?

## Parte 2 — Repita no modelo high e anote

1. Selecione o modelo **high** e abra uma conversa nova.
2. Execute o **mesmo prompt da tarefa específica**, sem modificações, e preencha **High / Específica**.
3. Abra outra conversa nova, ainda no modelo **high**.
4. Execute o **mesmo prompt da tarefa aberta**, sem modificações, e preencha **High / Aberta**, usando os mesmos critérios.

## Registro das quatro execuções

Use esta tabela ou o [modelo de medição](./Resources/Challenge-03-ModelSelection/modelo-de-medicao.md). Guarde as respostas junto dos registros.

| Modelo | Tarefa | Resultado / ajustes necessários | Tokens de entrada / saída | Créditos/custo disponível | Fonte do uso real |
|---|---|---|---|---|---|
| Low | Específica | | | | |
| Low | Aberta | | | | |
| High | Específica | | | | |
| High | Aberta | | | | |

Siga a [regra de medição do Desafio 00](./Desafio-00.md#regra-de-medição-para-todo-o-workshop): anote unidade, fonte e data e deixe claro se o custo é uma estimativa. Se não houver dados confiáveis, escreva **"não disponível"** e compare a qualidade. O tamanho da resposta não informa a quantidade de tokens; a ocupação da janela também não é o consumo cobrado.

## Compare e conclua

1. Na tarefa específica, os dois acertaram? Qual teve menor custo observado para uma resposta correta?
2. Na tarefa aberta, qual plano foi mais útil? Se um custou mais, o resultado justificou a diferença?
3. Qual modelo você escolheria para cada tarefa e por quê?

**Menos tokens não significa necessariamente menor custo**, pois os preços variam. Anote o que precisaria ser corrigido, mas não atribua custo a correções que você não fez. Uma única tentativa não prova que um modelo sempre será melhor.

## O que é restrição de saída neste exercício?

É indicar **o formato e o limite da resposta**, evitando conteúdo que você não pediu:

- Na tarefa específica: **"Retorne apenas a lista, sem explicações."**
- Na tarefa aberta: **3 funcionalidades**, **2 cuidados** e **"Não escreva código."**

Essas orientações já estão nos prompts e são iguais nos dois modelos. **Não há uma rodada extra.** Elas podem evitar texto desnecessário, mas não garantem uma resposta correta ou mais barata. Como não há uma comparação com e sem restrições, este exercício não mede a economia causada por elas.

## Critérios de sucesso

Ao terminar, confira se você consegue:

- Registrar as quatro execuções na ordem low/específica, low/aberta, high/específica e high/aberta
- Avaliar correção e formato na tarefa específica e utilidade e clareza na tarefa aberta
- Anotar uso/custo e onde encontrou os dados, ou indicar que não estavam disponíveis
- Explicar sua escolha de modelo para cada tarefa, sem decidir apenas pelo preço
- Identificar as restrições de saída presentes nos prompts

## Recursos de aprendizagem

- [Modelos disponíveis no GitHub Copilot](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
- [Engenharia de prompts: técnicas de formatação de saída](https://www.promptingguide.ai/)
- [Modelos e preços do GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)
