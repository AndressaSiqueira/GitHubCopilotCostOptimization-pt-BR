# Desafio 03 - Seleção de modelos e restrições de saída - Guia do instrutor

[< Solução anterior](./Solucao-02.md) - **[Início](./README.md)** - [Próxima solução >](./Solucao-04.md)

## Notas e orientações

Este desafio ensina uma ideia duradoura: **custo total = soma dos custos das chamadas e tentativas, por categoria de tokens**, portanto
*um custo menor por requisição não significa um custo menor por resultado.* Os alunos comprovam isso executando o mesmo
prompt em um **modelo base** e em um **modelo premium** para uma tarefa **fácil** e uma tarefa **difícil**,
medindo resultado e uso disponível. Não exija vencedores opostos nem classifique capacidade apenas pelo preço.

### Roteiro atual do Full Workshop

As Partes 1–3 do aluno usam **ordenação de versões**, **plano de pickleball** e **comparação/execução Fusion**. Preserve também a Parte 4 (tarefas próprias) e a prática opcional de restrições de saída. Os recursos de prompts e medição seguem esse roteiro; o lava-rápido abaixo permanece como demonstração histórica suplementar.

- Escolha modelos de menor/maior tarifa real disponível, com mesmo prompt, contexto inicial, critérios, ferramentas, ambiente e conversas novas
- Preserve a primeira tentativa; repetições adicionais devem ser pareadas e registradas, não escolhidas para produzir um vencedor
- Execute os dois prompts com Fusion e registre nível, modelos expostos, uso real e qualidade. Confirme acesso antes do evento; se indisponível, mantenha uma demonstração ao vivo autorizada e registre a limitação
- Use a [regra de medição do Desafio 00](../Student/Desafio-00.md#regra-de-medição-para-todo-o-workshop). Não converta comprimento da resposta em tokens nem dados da API GitHub Models em custo do Copilot
- Compare custo por execução com custo acumulado até um resultado aceito, registrando retrabalho humano separadamente. Não invente custo de correções não realizadas

Consulte [Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) e [tarifas atuais](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing); ofertas podem mudar.

> **Terminologia histórica:** base/premium e multiplicadores abaixo refletem o material original. No roteiro atual, são apenas rótulos didáticos de menor/maior tarifa; confirme modelos disponíveis e regime de cobrança.

### Demonstração histórica: lava-rápido

| | Tarefa fácil (ordenação de versões) | Tarefa suplementar (o lava-rápido) |
|---|---|---|
| Modelo base | ✅ correto, **menos tokens** | ❌ errado com confiança ("vá a pé"), parece de baixo custo (uma armadilha) |
| Modelo premium | ✅ correto, mais tokens | ✅ correto ("vá de carro"), mais tokens |
| **Lição** | Use o modelo base → economize créditos | A resposta errada do modelo base é a opção mais custosa → pague pela capacidade |

### Gabarito de referência (medido)

Medido pela API de inferência do GitHub Models, em uma única tentativa, **n=4 por célula** (consulte
[`Solutions/Challenge-03-ModelSelection-Solutions/`](./Solutions/Challenge-03-ModelSelection-Solutions/)). Os números exatos variam conforme o modelo/versão; o
resultado vale apenas para essa amostra histórica, não garante comportamento atual ou em português. Os dados não medem pickleball, Fusion ou faturamento do Copilot.

| Modelo | Fácil: taxa de acerto | Fácil: média de tokens | Difícil: taxa de acerto | Difícil: média de tokens |
|---|---|---|---|---|
| `gpt-4.1` (base) | **4/4 (100%)** | ~106 | **0/4 (0%)** — responde "vá a pé" | ~166 |
| `gpt-5` (premium) | **4/4 (100%)** | ~293 | **4/4 (100%)** — responde "vá de carro" | ~1000 |

Conclusões a destacar:
- Tarefa fácil: resposta correta idêntica, mas o modelo base usou **~2,8× menos tokens.**
- Tarefa difícil: o modelo base errou **todas** as vezes (recomenda ir a pé, deixando o carro em
  casa) nessa amostra. O modelo premium foi a única opção correta **nesses dados**; não conclua impossibilidade universal de correção ou equivalência com custo atual.

### Por que estas tarefas específicas

- **Ordenação de versões (fácil):** real, prática, e ambos os níveis acertam — portanto o único
  diferencial é o custo em tokens. Demonstração clara de que "o modelo base vence".
- **O lava-rápido (difícil):** uma armadilha de raciocínio pragmático. A isca dos "40 metros" faz os modelos base
  se fixarem na distância ("vá a pé, é mais ecológico") e ignorarem que *o carro precisa estar presente para ser
  lavado.* A resposta certa (**vá de carro**) é verificável. Essa amostra não prova relação monotônica entre preço e capacidade.
- **Rejeitadas — tarefas de contagem de letras / "pegadinhas"** (por exemplo, "conte os 'l'"): elas são
  **artefatos da tokenização, não testes de raciocínio.** Nós as medimos, e os resultados **não** acompanham
  o preço — um modelo base pode acertar enquanto um premium erra (observamos Claude Haiku acertar
  e Claude Opus errar na mesma contagem de letras). Isso ensinaria o *oposto* da
  lição. Não substitua as tarefas atuais por contagens de letras, comparações de decimais ou armadilhas do tipo "strawberry".
- **Rejeitada — "armadilha do algoritmo guloso" no problema do troco:** modelos pequenos modernos acertam; ela já não diferencia os modelos.

### A regra de primeira tentativa e a reflexão sobre novas tentativas

Diga explicitamente aos alunos: quando o modelo base falhar na Parte 2, **não o oriente nem repita a tentativa** para a
medição. Depois, peça que raciocinem sobre novas tentativas:
- *Quantas tentativas do modelo base custariam mais do que uma chamada premium?* Calcule apenas com custos medidos comparáveis; sem eles, responda qualitativamente.
- *Novas tentativas chegariam à resposta certa de forma confiável?* A amostra não permite garantir. Repetições reais, separadas da rodada inicial e iguais por modelo, podem investigar essa hipótese.

### Parte 4 — classifique suas próprias tarefas

É aqui que a habilidade se torna transferível. Os alunos escrevem duas tarefas reais do seu trabalho,
preveem o nível, executam ambos os modelos e verificam. Incentive-os a explicar *por que* uma tarefa pertence ao nível base ou
premium (bem definida/baixa ambiguidade versus raciocínio em várias etapas/julgamento) — essa regra
prática de previsão é a verdadeira entrega.

## Como os alunos executam

Sem base de código. Os alunos usam o **seletor de modelos do Copilot Chat no VS Code** para alternar entre um
modelo de nível base e um premium, colam os dois prompts de
[`Student/Resources/Challenge-03-ModelSelection/prompts-do-exercicio.md`](../Student/Resources/Challenge-03-ModelSelection/prompts-do-exercicio.md) e consultam as métricas disponíveis. Eles preenchem [`modelo-de-medicao.md`](../Student/Resources/Challenge-03-ModelSelection/modelo-de-medicao.md).

> Organizações disponibilizam modelos diferentes. Oriente os alunos a escolher *qualquer* par de nível base e premium
> oferecido pelo seletor. Se houver apenas um modelo, registre a limitação e use uma demonstração ao vivo autorizada; não trate o gabarito histórico como execução atual.

> **Ressalva sobre a visibilidade dos tokens:** dependendo da versão/organização do Copilot, o painel Output pode não mostrar uma
> contagem clara de tokens por requisição. Nesse caso, registre indisponibilidade e compare qualidade. O harness informa uso **da API GitHub Models**, uma demonstração separada que não mede a sessão do aluno nem Fusion. Consulte [`pendencias-de-autoria.md`](./Solutions/Challenge-03-ModelSelection-Solutions/pendencias-de-autoria.md).

## Tempo esperado

~45 minutos:
- 10 minutos: Parte 1 (fácil) em ambos os modelos
- 10 minutos: Parte 2 (pickleball) em ambos os modelos + avaliação de qualidade
- 10 minutos: Parte 3, Fusion + comparação/discussão
- 10 minutos: Parte 4, classificação das próprias tarefas
- 5 minutos: execução opcional com restrição de saída

## Validação dos critérios de sucesso

Os alunos devem registrar as execuções manuais e Fusion com fontes reais ou indisponibilidade explícita, avaliar a mesma rubrica e explicar custo por resultado útil. Preserve tarefas próprias e restrição de saída. Não exija vitória de um nível, economia nem uma falha específica.

## Obstáculos comuns

- **O aluno repete o modelo base até ele acertar.** Interrompa-o — isso contraria a lição.
  Redirecione para o raciocínio sobre o custo de novas tentativas.
- **O resultado difere da amostra histórica.** Registre-o; não troque de modelo nem repita seletivamente até obter a falha desejada.
- **A organização disponibiliza apenas um nível de modelos.** Recorra ao gabarito ou use o harness do instrutor.
- **As contagens não estão visíveis.** Registre indisponibilidade; texto não substitui dados. O harness é uma demonstração da API, não a medição do Copilot.
- **As contagens de tokens do modelo premium variam muito.** Modelos de raciocínio têm uso variável de tokens ocultos;
  enfatize a proporção/o padrão em vez dos números absolutos.

## Dicas para compartilhar

- "Base" versus "premium" diz respeito ao custo *total*, não ao preço por requisição. Uma resposta errada que você precisa
  refazer é o resultado mais custoso.
- Adeque o modelo à tarefa: base para trabalho bem definido/de baixa ambiguidade, premium para qualquer coisa
  que exija raciocínio ou julgamento real.
- Restrições de saída reduzem o custo em qualquer modelo — mas não fazem um modelo errado acertar.
- Na demonstração suplementar, a distância até o lava-rápido é uma isca; não substitua o planejamento de pickleball.

## Dados de referência e reprodução

Consulte [`Solutions/Challenge-03-ModelSelection-Solutions/`](./Solutions/Challenge-03-ModelSelection-Solutions/):
- [`harness.py`](./Solutions/Challenge-03-ModelSelection-Solutions/harness.py) — harness de medição (conta acertos/falhas + tokens, com espera progressiva em caso de limite de requisições)
- [`resultados-historicos.md`](./Solutions/Challenge-03-ModelSelection-Solutions/resultados-historicos.md) — as tabelas históricas preservadas
- [`pendencias-de-autoria.md`](./Solutions/Challenge-03-ModelSelection-Solutions/pendencias-de-autoria.md) — contexto histórico de autoria
