# Desafio 03 - Seleção de modelos e restrições de saída - Guia do instrutor

[< Solução anterior](./Solucao-02.md) - **[Início](./README.md)** - [Próxima solução >](./Solucao-04.md)

## Notas e orientações

O objetivo é mostrar que **a execução mais barata não é necessariamente a mais econômica**. O aluno escolhe o modelo pela **qualidade da resposta, pelo número de iterações e pelo custo observado**, não pelo preço ou pela fama. Um modelo de maior custo pode concluir em menos iterações; um de menor custo pode ser suficiente. Só os dados medidos indicam qual caso ocorreu, e uma única rodada não prova que um modelo será sempre melhor.

### Roteiro atual do Full Workshop

O desafio mantém três partes: **Parte 1** (tarefa específica, ordenação de versões), **Parte 2** (tarefa aberta, plano simples de uma lista de tarefas) e **Parte 3** (comparação, exercício prático com Copilot Fusion e decisão). Em cada parte, o aluno executa no modelo de menor custo, anota e repete no de maior custo. Na Parte 3, repete as duas tarefas com o Fusion.

**Preparação do aluno:** antes de comparar, o aluno aprende a diferença entre três informações, todas da [tabela oficial de modelos e preços](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing):

- **Categoria** (Lightweight, Versatile, Powerful): descreve a capacidade do modelo.
- **Menor ou maior custo:** diferença de **preço** por 1 milhão de tokens; não é categoria.
- **Esforço de raciocínio** (Low, Medium, High): configuração separada, oferecida por alguns modelos. Escolher Low não transforma um modelo avançado em Lightweight.

**Escolha dos modelos:** o material dos alunos não indica modelos específicos, pois a disponibilidade varia por plano e política. Cada aluno escolhe, entre os modelos do seu seletor, um de menor custo (de preferência Lightweight) e um de maior custo (de preferência de categoria mais avançada, como Versatile), usando a tabela oficial como referência, e anota nome, categoria e preços. Como exemplo de conferência, na consulta de 14/12/2026 a tabela mostrava MAI-Code-1.1-Flash (Lightweight) com entrada de US$ 0,20 e saída de US$ 1,20 por 1 milhão de tokens, e Claude Sonnet 4.6 (Versatile) com entrada de US$ 3,00 e saída de US$ 15,00. **São apenas exemplos e os valores podem mudar:** peça sempre que consultem e registrem a tabela vigente. Se algum aluno só tiver modelos de preços muito próximos, ele registra essa limitação.

**Regras de iteração:** a primeira resposta é a iteração 1. Se ela não for aceitável, o aluno pode pedir **até 2 ajustes curtos**, somando todas as iterações para chegar ao custo total de um resultado útil. Se não houver resultado aceitável após 3 iterações, ele registra "não alcançado". Isso preserva a primeira resposta e mantém o exercício dentro do tempo.

Não há tarefas próprias nem exercícios adicionais de restrição de saída. As restrições já estão nos prompts: lista sem explicações na tarefa específica; 3 funcionalidades, 2 cuidados e ausência de código na aberta. Explique seu objetivo, sem pedir uma comparação com e sem restrições. O lava-rápido abaixo é apenas referência histórica do instrutor.

- Mantenha prompt, pasta aberta, anexos, instruções, ferramentas e ambiente iguais, em conversas novas. Use o mesmo esforço de raciocínio nos dois modelos, quando ambos o oferecerem
- Use a [regra de medição do Desafio 00](../Student/Desafio-00.md#regra-de-medição-para-todo-o-workshop). Não converta comprimento da resposta em tokens nem dados da API GitHub Models em custo do Copilot
- Compare custo por execução, custo por resultado útil, qualidade e número de iterações. Cálculos a partir de tokens e preços são estimativas e devem ser identificados como tal
- Não use multiplicadores de solicitações premium para calcular o custo: o roteiro usa tokens e créditos de IA

Consulte [Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) e [preços atuais](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing); ofertas e descontos podem mudar.

### Exercício prático dos alunos — Copilot Fusion

Na Parte 3, os alunos repetem as duas tarefas com o Fusion e preenchem as duas últimas linhas da tabela de resultados. Reforce a diferença para a seleção manual:

- Na seleção manual, o aluno escolhe um modelo. No Fusion, ele escolhe um **nível de esforço** (Fusion Standard, High ou Max, conforme o plano) e o sistema escolhe modelos e o padrão de execução a cada solicitação: **Single**, **Cascade** ou **Critique**.
- Fusion é um roteador/orquestrador, não um modelo fixo; Cascade e Critique incluem chamadas de revisão e podem levar mais tempo. O nível de esforço do Fusion é diferente do esforço de raciocínio de um modelo.
- Após a resposta, a documentação indica que o aluno pode passar o mouse sobre o nome do nível de esforço para ver os modelos usados. **Valide esse comportamento antes do evento.**
- Não deduza chamadas internas, tokens ou custo pela resposta final e não use dados históricos do GitHub Models como medição do Fusion. Registre descontos temporários separadamente.
- Confirme o acesso e os níveis disponíveis para cada plano e política antes do evento. Se um aluno não tiver acesso, ele registra o bloqueio e acompanha uma demonstração sua em ambiente autorizado, sem simular a execução.

> **Terminologia histórica:** base/premium abaixo refletem o material original. O roteiro atual usa menor/maior custo, as categorias oficiais da tabela de preços e tokens/créditos de IA; confirme modelos disponíveis e regime de cobrança.

### Demonstração histórica: lava-rápido

| | Tarefa fácil (ordenação de versões) | Tarefa suplementar (o lava-rápido) |
|---|---|---|
| Modelo base | ✅ correto, **menos tokens** | ❌ errado com confiança ("vá a pé"), parece de baixo custo (uma armadilha) |
| Modelo premium | ✅ correto, mais tokens | ✅ correto ("vá de carro"), mais tokens |
| **Lição** | Use o modelo base → economize créditos | A resposta errada do modelo base é a opção mais custosa → pague pela capacidade |

### Gabarito de referência (medido)

Medido pela API de inferência do GitHub Models, em uma única tentativa, **n=4 por célula** (consulte
[`Solutions/Challenge-03-ModelSelection-Solutions/`](./Solutions/Challenge-03-ModelSelection-Solutions/)). Os números exatos variam conforme o modelo/versão; o
resultado vale apenas para essa amostra histórica, não garante comportamento atual ou em português. Os dados não medem o plano de lista de tarefas, Fusion ou faturamento do Copilot.

| Modelo | Fácil: taxa de acerto | Fácil: média de tokens | Difícil: taxa de acerto | Difícil: média de tokens |
|---|---|---|---|---|
| `gpt-4.1` (base) | **4/4 (100%)** | ~106 | **0/4 (0%)** — responde "vá a pé" | ~166 |
| `gpt-5` (premium) | **4/4 (100%)** | ~293 | **4/4 (100%)** — responde "vá de carro" | ~1000 |

Conclusões a destacar:
- Tarefa fácil: resposta correta idêntica, mas o modelo base usou **~2,8× menos tokens.**
- Tarefa difícil: o modelo base errou **todas** as vezes (recomenda ir a pé, deixando o carro em
  casa) nessa amostra. O modelo premium foi a única opção correta **nesses dados**; não conclua impossibilidade universal de correção ou equivalência com custo atual.

### As duas tarefas do roteiro atual

- **Específica — versões:** confira o gabarito e o formato de lista sem explicações antes de comparar custo. Qualquer modelo pode acertar ou errar.
- **Aberta — lista de tarefas:** avalie as 3 funcionalidades, a ordem de implementação justificada, os 2 cuidados e a clareza, sem exigir uma resposta única.

Se uma resposta não for aceitável, o aluno preserva a primeira, pede no máximo 2 ajustes curtos e conta cada um como iteração. Não acrescente tarefas para obter um vencedor.

## Como os alunos executam

Sem base de código. Os alunos usam o **seletor de modelos do Copilot Chat no VS Code** para executar os dois prompts primeiro no modelo de menor custo e depois no de maior custo, conforme
[`Student/Resources/Challenge-03-ModelSelection/prompts-do-exercicio.md`](../Student/Resources/Challenge-03-ModelSelection/prompts-do-exercicio.md), e depois com o Fusion. Consultam as métricas disponíveis e preenchem [`modelo-de-medicao.md`](../Student/Resources/Challenge-03-ModelSelection/modelo-de-medicao.md), com modelo, categoria oficial, preços, tokens, créditos de IA, iterações, sucesso e custo total para um resultado útil.

> Organizações disponibilizam modelos diferentes. Oriente os alunos a escolher, entre os modelos do seletor, um de menor e outro de maior custo, usando a tabela oficial como referência. Se houver apenas um modelo, registre a limitação e use uma demonstração ao vivo autorizada; não trate o gabarito histórico como execução atual.

> **Ressalva sobre a visibilidade dos tokens:** dependendo da versão/organização do Copilot, o painel Output pode não mostrar uma
> contagem clara de tokens por requisição. Nesse caso, registre indisponibilidade e compare qualidade. O harness informa uso **da API GitHub Models**, uma demonstração separada que não mede a sessão do aluno nem Fusion. Consulte [`pendencias-de-autoria.md`](./Solutions/Challenge-03-ModelSelection-Solutions/pendencias-de-autoria.md).

## Tempo esperado

~45 minutos:
- 10 minutos: explicação de categorias, custo e esforço de raciocínio; conferência dos modelos e preços na tabela oficial
- 10 minutos: Parte 1, tarefa específica nos dois modelos, com registro
- 10 minutos: Parte 2, tarefa aberta nos dois modelos, com registro
- 15 minutos: Parte 3, tarefas com o Fusion, comparação, discussão e restrições de saída já presentes nos prompts

O tempo é apertado: limite os ajustes a 2 por execução e reserve margem operacional para o acesso aos modelos e ao Fusion, sem eliminar atividades.

## Validação dos critérios de sucesso

Os alunos devem explicar a diferença entre categoria, menor/maior custo e esforço de raciocínio; confirmar modelos, categorias e preços na documentação oficial (ou registrar o substituto); registrar as execuções manuais e com Fusion com fontes reais ou indisponibilidade explícita; comparar custo por execução, custo por resultado útil, qualidade e iterações; e justificar qual abordagem escolheriam para cada tarefa. Não exija vitória de um modelo, economia nem uma falha específica.

## Obstáculos comuns

- **O aluno repete um modelo muitas vezes até ele acertar.** Limite a 2 ajustes curtos, conte todas as iterações e registre "não alcançado" se não houver resultado aceitável.
- **O aluno achou que Low (esforço de raciocínio) significa um modelo Lightweight.** Reforce que o esforço de raciocínio é separado da categoria e do preço do modelo.
- **Os valores da documentação mudaram.** Use sempre a tabela vigente e peça o registro da data da consulta.
- **O resultado difere da amostra histórica.** Registre-o; não troque de modelo nem repita seletivamente até obter a falha desejada.
- **A organização disponibiliza apenas um modelo.** Registre a limitação e use uma demonstração ao vivo autorizada; o harness histórico não substitui a comparação atual.
- **As contagens não estão visíveis.** Registre indisponibilidade; texto não substitui dados. O harness é uma demonstração da API, não a medição do Copilot.
- **As contagens de tokens do modelo premium variam muito.** Modelos de raciocínio têm uso variável de tokens ocultos;
  enfatize a proporção/o padrão em vez dos números absolutos.

## Dicas para compartilhar

- Menor e maior custo se referem a preços; a categoria (Lightweight, Versatile, Powerful) é outra informação. Avalie a adequação da resposta antes de comparar custo; menos tokens não significa necessariamente menor custo.
- Um modelo de maior custo pode ou não agregar valor à tarefa aberta. Peça evidências da resposta, sem presumir um vencedor.
- Compare custo por execução e por resultado útil: a opção mais barata por execução pode exigir mais iterações.
- Restrições de saída podem reduzir texto desnecessário, mas não garantem correção nem economia. Este exercício não mede seu efeito isolado.
- Na demonstração suplementar, a distância até o lava-rápido é uma isca; não substitua o plano simples de lista de tarefas.

## Dados de referência e reprodução

Consulte [`Solutions/Challenge-03-ModelSelection-Solutions/`](./Solutions/Challenge-03-ModelSelection-Solutions/):
- [`harness.py`](./Solutions/Challenge-03-ModelSelection-Solutions/harness.py) — harness de medição (conta acertos/falhas + tokens, com espera progressiva em caso de limite de requisições)
- [`resultados-historicos.md`](./Solutions/Challenge-03-ModelSelection-Solutions/resultados-historicos.md) — as tabelas históricas preservadas
- [`pendencias-de-autoria.md`](./Solutions/Challenge-03-ModelSelection-Solutions/pendencias-de-autoria.md) — contexto histórico de autoria
