# Desafio 03 — Seleção de modelos — Recursos

Esta pasta contém tudo de que você precisa para o Desafio 03. **Não há uma base de código para executar** —
o desafio compara ordenação de versões e um plano simples de lista de tarefas entre dois modelos de tarifas diferentes. São somente quatro execuções: específica e aberta no modelo low, depois específica e aberta no high.

## O que há aqui

| Arquivo | Finalidade |
|---|---|
| [prompts-do-exercicio.md](./prompts-do-exercicio.md) | Os dois prompts e os critérios de avaliação |
| [modelo-de-medicao.md](./modelo-de-medicao.md) | Uma tabela para registrar as quatro execuções e a escolha dos modelos |
| [restricoes-de-saida.md](./restricoes-de-saida.md) | Explicação das restrições que já fazem parte dos prompts, sem exercício adicional |

## Como realizar o desafio (VS Code + GitHub Copilot Chat)

1. Abra o GitHub Copilot Chat no VS Code. Inicie uma **nova conversa para cada tarefa/modelo**.
2. Escolha dois modelos de tarifas diferentes: **low** é o de menor tarifa do par e **high**, o de maior. Os rótulos não garantem capacidade.
3. No **low**, execute a tarefa específica e anote o resultado e o uso disponível.
4. Em outra conversa no **low**, execute a tarefa aberta e anote.
5. Selecione o **high** e repita as duas tarefas, sem mudar os prompts e em conversas novas, anotando cada resultado.
6. Compare qualidade e custo disponível e justifique qual modelo escolheria para cada tarefa. Não há tarefas adicionais nem rodada separada de restrições de saída.

> **Regra:** Mantenha contexto, anexos, instruções e ferramentas iguais e preserve a primeira tentativa. Uma resposta errada ou um plano fraco é um resultado válido. Registre os ajustes necessários, mas não execute correções nem invente seu custo. Sem métricas, escreva "não disponível".

> **Se o seletor disponibilizar apenas um modelo:** registre a limitação e peça uma demonstração ao vivo autorizada. Dados históricos do GitHub Models não substituem a prática nem medem consumo do Copilot.
