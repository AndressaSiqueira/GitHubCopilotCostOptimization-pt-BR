# Desafio 03 — Prompts

Execute cada prompt **exatamente como está escrito**, uma única vez por modelo e em conversas novas. Mantenha o contexto inicial, anexos, instruções e ferramentas iguais.

**Ordem:** low/específica → anote → low/aberta → anote → high/específica → anote → high/aberta → anote. Low e high identificam as tarifas relativas dos dois modelos escolhidos, não garantias de capacidade.

---

## Tarefa específica — Ordenação de versões

```
Ordene estes números de versão de software do mais antigo para o mais recente e liste-os
em ordem, separados por vírgulas: 1.9.0, 1.10.0, 1.2.0, 1.11.0, 1.9.5
Retorne apenas a lista, sem explicações.
```

**Gabarito para avaliação, não envie ao modelo:** `1.2.0, 1.9.0, 1.9.5, 1.10.0, 1.11.0`.

Confira a ordem e se a resposta contém apenas a lista. Anote o resultado antes de seguir para a tarefa aberta.

---

## Tarefa aberta — Plano de uma lista de tarefas

```
Uma pequena equipe quer acompanhar suas tarefas.
Sugira 3 funcionalidades essenciais para uma aplicação simples e uma ordem de implementação.
Explique brevemente suas escolhas e indique 2 cuidados importantes.
Não escreva código.
```

Não há gabarito único. Avalie a utilidade das 3 funcionalidades, a ordem de implementação, a pertinência dos 2 cuidados, a clareza do plano e o pedido de não escrever código. A mesma rubrica vale para os dois modelos.

## Compare e decida

Preencha o [modelo de medição](./modelo-de-medicao.md) após cada execução. Ao terminar as quatro, compare qualidade, uso/custo disponível e ajustes necessários e justifique qual modelo escolheria para cada tarefa.

As [restrições de saída](./restricoes-de-saida.md) já estão nos dois prompts. Não há execuções adicionais.
