# Desafio 03 — Seleção de modelos — Recursos

Esta pasta contém tudo de que você precisa para o Desafio 03. **Não há uma base de código para executar** —
o desafio compara ordenação de versões e um plano simples de lista de tarefas entre dois modelos de preços diferentes e o Copilot Fusion, com registro de tokens, créditos e iterações.

## O que há aqui

| Arquivo | Finalidade |
|---|---|
| [prompts-do-exercicio.md](./prompts-do-exercicio.md) | Os dois prompts e os critérios de avaliação |
| [modelo-de-medicao.md](./modelo-de-medicao.md) | Tabela para registrar modelos, preços, consumo, iterações e custo para um resultado útil |
| [restricoes-de-saida.md](./restricoes-de-saida.md) | Explicação das restrições que já fazem parte dos prompts, sem exercício adicional |

## Como realizar o desafio (VS Code + GitHub Copilot Chat)

1. Leia a seção "Como identificar e escolher modelos" no [enunciado](../../Desafio-03.md). Escolha, entre os modelos disponíveis no seu seletor, um de menor custo e um de maior custo, usando como referência a [tabela oficial de preços](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing). Anote a categoria e os preços de cada um.
2. Abra o GitHub Copilot Chat no VS Code. Use **uma conversa nova para cada execução**, com a mesma pasta aberta e as mesmas configurações.
3. No modelo de menor custo, execute a tarefa específica e anote; depois, a tarefa aberta e anote.
4. Selecione o modelo de maior custo e repita as duas tarefas, sem mudar os prompts, anotando cada resultado.
5. Selecione o **Copilot Fusion**, escolha um nível de esforço, repita as duas tarefas e anote os modelos exibidos.
6. Compare qualidade, iterações e custo por execução e por resultado útil. Justifique qual abordagem escolheria para cada tarefa.

> **Regra:** use o mesmo esforço de raciocínio nos dois modelos, quando ambos o oferecerem. A primeira resposta é a iteração 1; se ela não for aceitável, peça no máximo 2 ajustes curtos e some todas as iterações. Uma resposta errada ou um plano fraco é um resultado válido. Sem métricas, escreva "não disponível".

> **Se o seletor não oferecer os modelos ou o Fusion:** registre a limitação, use um modelo substituto da tabela oficial e, para o Fusion, acompanhe a demonstração autorizada do instrutor. Dados históricos do GitHub Models não substituem a prática nem medem consumo do Copilot.
