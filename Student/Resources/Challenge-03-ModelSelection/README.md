# Desafio 03 — Seleção de modelos — Recursos

Esta pasta contém tudo de que você precisa para o Desafio 03. **Não há uma base de código para executar** —
o desafio compara ordenação de versões e plano de pickleball entre modelos de menor/maior tarifa, executa Fusion e inclui tarefas próprias e restrições de saída.

## O que há aqui

| Arquivo | Finalidade |
|---|---|
| `prompts-do-exercicio.md` | Prompts de versões/pickleball, prática Fusion e lava-rápido suplementar |
| `modelo-de-medicao.md` | Tabelas para uso real/fonte, qualidade, custo disponível e retrabalho |
| `restricoes-de-saida.md` | Guia rápido de restrições de saída para reduzir o custo de tokens |

## Como realizar o desafio (VS Code + GitHub Copilot Chat)

1. Abra o GitHub Copilot Chat no VS Code. Inicie uma **nova conversa para cada par modelo/prompt**.
2. Use o **seletor de modelos** para selecionar um modelo de menor custo disponível para sua organização.
3. Cole um prompt de `prompts-do-exercicio.md` exatamente como está escrito. Registre a resposta e o uso medido.
4. Inicie outra **nova conversa**, selecione um modelo mais forte e execute o **mesmo** prompt.
   Mantenha os anexos e as instruções idênticos aos da primeira execução. Registre a resposta e o uso de tokens medido.
5. Repita esse procedimento para ambos os prompts, usando uma nova conversa para cada execução.
6. Execute os mesmos prompts com Fusion nas mesmas condições. Preencha `modelo-de-medicao.md` e responda às perguntas da Parte 3; depois, faça o exercício
   "classifique suas próprias tarefas" da Parte 4.

> **Regra:** Não tente novamente nem oriente o modelo básico quando ele errar a tarefa difícil. Uma
> primeira resposta errada é um resultado válido — e importante. Em vez disso, você refletirá sobre o custo de tentar novamente
> na Parte 2.

> **Se o seletor limitar modelos/Fusion:** registre a indisponibilidade e peça uma demonstração ao vivo autorizada. Dados históricos do GitHub Models não substituem a prática nem medem consumo do Copilot.
