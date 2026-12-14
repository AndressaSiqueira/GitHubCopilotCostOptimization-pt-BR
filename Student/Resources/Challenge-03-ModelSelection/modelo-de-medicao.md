# Desafio 03 — Modelo de registro de medições

Preencha uma linha após cada execução, seguindo a [regra de medição do Desafio 00](../../Desafio-00.md#regra-de-medição-para-todo-o-workshop) e o [enunciado do Desafio 03](../../Desafio-03.md). Registre apenas uso real e fontes oficiais. Sem dados, escreva "não disponível"; não use zero nem estime tokens pelo comprimento da resposta.

## Prepare o registro

Escolha dois modelos disponíveis no seu seletor, usando a [tabela oficial](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing) como referência. Copie categoria e preços da tabela, sem inventar valores ou classificações.

- Data da consulta aos preços: `____/____/______`
- Modelo de menor custo (de preferência Lightweight): `____________________`
- Modelo de maior custo (de preferência de uma categoria mais avançada, como Versatile): `____________________`
- Esforço de raciocínio usado nos dois modelos (ou "não disponível"): `____________________`
- Fusion, nível e modelos exibidos: `____________________`
- Versão do VS Code/extensão, pasta aberta, ferramentas e contexto inicial comum: `____________________`
- Fonte de uso, unidade e intervalo de cada sessão: `____________________`

## Execute e anote

Preços em US$ por 1 milhão de tokens. A primeira resposta é a iteração 1; se ela não for aceitável, peça no máximo 2 ajustes curtos e some todas as iterações.

| Modelo | Tarefa | Categoria oficial | Preço de entrada | Preço de saída | Tokens de entrada consumidos | Tokens de saída consumidos | Créditos de IA consumidos | Nº de iterações | Tarefa concluída com sucesso? | Custo total para um resultado útil |
|---|---|---|---|---|---|---|---|---|---|---|
| Menor custo: ____________ | Específica | | | | | | | | | |
| Menor custo: ____________ | Aberta | | | | | | | | | |
| Maior custo: ____________ | Específica | | | | | | | | | |
| Maior custo: ____________ | Aberta | | | | | | | | | |
| Copilot Fusion (nível: ____) | Específica | | | | | | | | | |
| Copilot Fusion (nível: ____) | Aberta | | | | | | | | | |

Para o Fusion, escreva "não aplicável" na categoria e nos preços e anote os modelos exibidos pela interface. Se o resultado útil não foi alcançado, escreva "não alcançado" no custo total.

Preserve as respostas junto da tabela. Registre cache separadamente quando exposto e identifique estimativas separadamente do consumo faturado. Ocupação da janela não é consumo faturado.

- **Específica:** resultado aceitável é a ordem correta, em uma lista, sem explicações.
- **Aberta:** resultado aceitável tem 3 funcionalidades úteis, ordem coerente e justificada, 2 cuidados relevantes, clareza e ausência de código.

## Compare e conclua

1. Na tarefa específica, qual modelo ofereceu o melhor custo-benefício (resposta aceitável com menor custo mensurável)? →
2. Na tarefa aberta, o uso adicional do modelo de maior custo trouxe ganhos que justificam o custo? →
3. Qual modelo precisou de menos iterações em cada tarefa e isso mudou o custo total? →
4. Com 10.000 execuções por dia da tarefa específica, qual modelo você escolheria? Só projete com dados medidos e preços atuais →
5. O Fusion mudou a qualidade, o custo ou as iterações em relação à seleção manual? Quais modelos ele usou? →
6. Qual escolha você faria para cada tarefa e por quê? →

Menos tokens não significa necessariamente menor custo, pois os preços variam. Sem custo confiável, limite a conclusão à qualidade e ao uso realmente disponíveis. As restrições de saída já estão nos prompts; não há outra rodada.
