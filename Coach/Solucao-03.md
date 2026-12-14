# Desafio 03 - Seleção de modelos e restrições de saída - Guia do instrutor

[< Solução anterior](./Solucao-02.md) - **[Início](./README.md)** - [Próxima solução >](./Solucao-04.md)

## Notas e orientações

O objetivo é escolher um modelo pela **qualidade da resposta e pelo custo observado**, não pelo preço ou pela fama. O aluno executa uma tarefa específica e uma aberta no modelo **low**, anota e depois repete as duas no **high**. São somente quatro execuções; elas não provam que um modelo sempre será melhor.

### Roteiro atual do Full Workshop

Na Parte 1, o aluno executa **ordenação de versões** e **plano simples de uma lista de tarefas** no low, registrando cada resultado. Na Parte 2, repete os mesmos prompts no high em conversas novas e anota. Low e high são rótulos de menor/maior tarifa do par escolhido, não garantias de capacidade.

Não há tarefas próprias nem exercícios adicionais de restrição de saída. As restrições já estão nos prompts: lista sem explicações na tarefa específica; 3 funcionalidades, 2 cuidados e ausência de código na aberta. Explique seu objetivo, sem pedir uma comparação com e sem restrições. Fusion fica em uma demonstração do coach; não é uma atividade nem um critério de sucesso do aluno. O lava-rápido abaixo é apenas referência histórica do instrutor.

- Escolha dois modelos de tarifas diferentes, mantendo prompt, contexto inicial, critérios, ferramentas e ambiente equivalentes, em conversas novas
- Preserve a primeira tentativa, inclusive erros, sem rodadas de correção
- Use a [regra de medição do Desafio 00](../Student/Desafio-00.md#regra-de-medição-para-todo-o-workshop). Não converta comprimento da resposta em tokens nem dados da API GitHub Models em custo do Copilot
- Compare qualidade e custo disponível. Anote os ajustes necessários, mas não invente custo de correções não realizadas

Consulte [Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) e [tarifas atuais](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing); ofertas podem mudar.

### Demonstração complementar do coach — Copilot Fusion

Depois da comparação manual dos alunos, demonstre Fusion em seu próprio ambiente autorizado. Os participantes apenas acompanham; não precisam executá-lo nem preencher medições adicionais.

1. Confirme o acesso antes do evento. Se indisponível, informe a limitação, sem simular uma execução.
2. Escolha um dos dois prompts do exercício e execute-o em uma conversa nova com Fusion, mantendo contexto, ferramentas e critérios equivalentes à execução manual. Registre o nível disponível escolhido.
3. Compare a qualidade e o uso/custo disponível com a execução manual da mesma tarefa. Mostre os modelos usados quando a interface os expuser.
4. Explique que Fusion é um roteador/orquestrador, não um modelo fixo. Não deduza chamadas internas, tokens ou custo pela resposta final e não use os dados históricos do GitHub Models como medição de Fusion.

> **Terminologia histórica:** base/premium e multiplicadores abaixo refletem o material original. O roteiro atual usa low/high como rótulos didáticos de menor/maior tarifa do par escolhido; confirme modelos disponíveis e regime de cobrança.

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

Se qualquer modelo não atender aos critérios, preserve a resposta e anote os ajustes necessários. Não peça novas tentativas nem acrescente tarefas para obter um vencedor.

## Como os alunos executam

Sem base de código. Os alunos usam o **seletor de modelos do Copilot Chat no VS Code** para executar os dois prompts primeiro no low e depois no high, conforme
[`Student/Resources/Challenge-03-ModelSelection/prompts-do-exercicio.md`](../Student/Resources/Challenge-03-ModelSelection/prompts-do-exercicio.md) e consultam as métricas disponíveis. Eles preenchem [`modelo-de-medicao.md`](../Student/Resources/Challenge-03-ModelSelection/modelo-de-medicao.md).

> Organizações disponibilizam modelos diferentes. Oriente os alunos a escolher dois modelos de tarifas diferentes oferecidos pelo seletor. Se houver apenas um modelo, registre a limitação e use uma demonstração ao vivo autorizada; não trate o gabarito histórico como execução atual.

> **Ressalva sobre a visibilidade dos tokens:** dependendo da versão/organização do Copilot, o painel Output pode não mostrar uma
> contagem clara de tokens por requisição. Nesse caso, registre indisponibilidade e compare qualidade. O harness informa uso **da API GitHub Models**, uma demonstração separada que não mede a sessão do aluno nem Fusion. Consulte [`pendencias-de-autoria.md`](./Solutions/Challenge-03-ModelSelection-Solutions/pendencias-de-autoria.md).

## Tempo esperado

~45 minutos:
- 10 minutos: Parte 1, duas tarefas no low e registro de cada resultado
- 10 minutos: Parte 2, mesmas tarefas no high e registro de cada resultado
- 10 minutos: comparação de qualidade e custo disponível
- 5 minutos: explicação das restrições de saída já presentes nos prompts
- 10 minutos: demonstração de Fusion pelo coach

## Validação dos critérios de sucesso

Os alunos devem registrar as quatro execuções na ordem low/específica, low/aberta, high/específica e high/aberta, com fontes reais ou indisponibilidade explícita. Devem justificar qual modelo escolheriam para cada tarefa e identificar as restrições de saída dos prompts. Fusion é uma demonstração do coach, não uma entrega do aluno. Não exija vitória de um modelo, economia nem uma falha específica.

## Obstáculos comuns

- **O aluno repete um modelo até ele acertar.** Preserve a primeira resposta e registre os ajustes necessários, sem novas execuções.
- **O resultado difere da amostra histórica.** Registre-o; não troque de modelo nem repita seletivamente até obter a falha desejada.
- **A organização disponibiliza apenas um modelo.** Registre a limitação e use uma demonstração ao vivo autorizada; o harness histórico não substitui a comparação atual.
- **As contagens não estão visíveis.** Registre indisponibilidade; texto não substitui dados. O harness é uma demonstração da API, não a medição do Copilot.
- **As contagens de tokens do modelo premium variam muito.** Modelos de raciocínio têm uso variável de tokens ocultos;
  enfatize a proporção/o padrão em vez dos números absolutos.

## Dicas para compartilhar

- Low/high são rótulos de tarifa. Avalie a adequação da resposta antes de comparar custo; menos tokens não significa necessariamente menor custo.
- Um modelo de maior tarifa pode ou não agregar valor à tarefa aberta. Peça evidências da resposta, sem presumir um vencedor.
- Restrições de saída podem reduzir texto desnecessário, mas não garantem correção nem economia. Este exercício não mede seu efeito isolado.
- Na demonstração suplementar, a distância até o lava-rápido é uma isca; não substitua o plano simples de lista de tarefas.

## Dados de referência e reprodução

Consulte [`Solutions/Challenge-03-ModelSelection-Solutions/`](./Solutions/Challenge-03-ModelSelection-Solutions/):
- [`harness.py`](./Solutions/Challenge-03-ModelSelection-Solutions/harness.py) — harness de medição (conta acertos/falhas + tokens, com espera progressiva em caso de limite de requisições)
- [`resultados-historicos.md`](./Solutions/Challenge-03-ModelSelection-Solutions/resultados-historicos.md) — as tabelas históricas preservadas
- [`pendencias-de-autoria.md`](./Solutions/Challenge-03-ModelSelection-Solutions/pendencias-de-autoria.md) — contexto histórico de autoria
