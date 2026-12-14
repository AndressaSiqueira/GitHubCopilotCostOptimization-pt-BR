# Desafio 03 — Prompts

Execute cada prompt **exatamente como está escrito**, em conversas novas, com a mesma pasta aberta, sem anexos e com as mesmas instruções e ferramentas. Use os mesmos prompts nos dois modelos e no Fusion.

**Ordem:** modelo de menor custo (específica, anote; aberta, anote) → modelo de maior custo (específica, anote; aberta, anote) → Copilot Fusion (específica, anote; aberta, anote). Menor e maior custo se referem aos preços dos modelos escolhidos; a categoria oficial (Lightweight, Versatile ou Powerful) é outra informação e vem da [tabela oficial](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing).

---

## Parte 1 — Tarefa específica: ordenação de versões

```
Ordene estes números de versão de software do mais antigo para o mais recente e liste-os
em ordem, separados por vírgulas: 1.9.0, 1.10.0, 1.2.0, 1.11.0, 1.9.5
Retorne apenas a lista, sem explicações.
```

**Gabarito para avaliação, não envie ao modelo:** `1.2.0, 1.9.0, 1.9.5, 1.10.0, 1.11.0`.

Confira a ordem e se a resposta contém apenas a lista. Se ela não for aceitável, peça no máximo 2 ajustes curtos e conte cada um como uma iteração.

---

## Parte 2 — Tarefa aberta: plano de uma lista de tarefas

```
Uma pequena equipe quer acompanhar suas tarefas.
Sugira 3 funcionalidades essenciais para uma aplicação simples e uma ordem de implementação.
Explique brevemente suas escolhas e indique 2 cuidados importantes.
Não escreva código.
```

Não há gabarito único. Avalie a utilidade das 3 funcionalidades, a ordem de implementação, a pertinência dos 2 cuidados, a clareza do plano e o pedido de não escrever código. A mesma avaliação vale para todos os modelos e para o Fusion.

---

## Parte 3 — Compare, experimente o Fusion e decida

Preencha o [modelo de medição](./modelo-de-medicao.md) após cada execução. Depois de executar as duas tarefas nos dois modelos, repita-as com o **Copilot Fusion** em conversas novas e anote o nível escolhido e os modelos exibidos. Compare qualidade, iterações, créditos e custo total para um resultado útil, e justifique qual abordagem você escolheria para cada tarefa.

Não use as medições históricas do lava-rápido como resultado da tarefa aberta. As [restrições de saída](./restricoes-de-saida.md) já estão nos prompts; não há execuções adicionais.
