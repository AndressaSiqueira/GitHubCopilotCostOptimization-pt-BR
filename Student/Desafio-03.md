# Desafio 03 - Escolha do modelo: custo vs. resultado útil

< Desafio anterior - **Início** - Próximo desafio >

## Introdução

Nem toda tarefa precisa do modelo mais poderoso.

Um modelo mais barato pode resolver uma tarefa simples com eficiência. Já um modelo mais avançado pode compensar seu custo quando reduz correções e retrabalho.

Neste desafio, você vai executar **duas tarefas com dois modelos diferentes** e comparar:

- AI Credits consumidos.
- Qualidade da resposta.
- Número de tentativas até chegar ao resultado esperado.

**Conceito-chave:** o modelo mais barato por execução nem sempre tem o menor custo para entregar um resultado útil.

## Preparação - Escolha os modelos

Antes de começar, escolha dois modelos disponíveis no seu GitHub Copilot:

1. **Modelo de menor custo:** preferencialmente da categoria Lightweight.
2. **Modelo de maior custo:** preferencialmente da categoria Versatile ou Powerful.

Consulte a documentação oficial:

- [Modelos e preços do GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)
- [Comparação de modelos](https://docs.github.com/en/copilot/reference/ai-models/model-comparison)

Compare os preços de entrada e saída para confirmar que os modelos escolhidos possuem custos diferentes.

**Atenção:** Lightweight, Versatile e Powerful são categorias de modelos. Não confunda essas categorias com as configurações de esforço de raciocínio Low, Medium e High.

### Registre os modelos escolhidos

| | Menor custo | Maior custo |
|---|---|---|
| Modelo | | |
| Categoria | | |
| Preço de entrada (US$/1M tokens) | | |
| Preço de saída (US$/1M tokens) | | |

Preencha os preços conforme a documentação oficial.

### Regras do experimento

Para manter a comparação justa:

- Utilize exatamente o mesmo prompt nos dois modelos.
- Inicie uma conversa nova para cada execução.
- Mantenha o mesmo ambiente e configurações.
- Utilize o mesmo esforço de raciocínio, quando disponível nos dois modelos.
- Não altere o prompt original entre as execuções.
- Registre os créditos realmente consumidos.

**Como contar tentativas:**

A primeira resposta conta como uma tentativa.

Se o resultado não atender aos critérios, você poderá solicitar até **duas correções adicionais**.

Some os créditos consumidos em todas as tentativas.

Se não conseguir medir o consumo, registre "não disponível".

---

# Parte 1 - Tarefa específica: ordenar versões

Nesta primeira parte, vamos avaliar uma tarefa simples, objetiva e com uma única resposta correta.

## Etapa 1 - Execute com o modelo de menor custo

Abra uma conversa nova e envie:

```text
Ordene estes números de versão de software do mais antigo
para o mais recente e liste-os em ordem, separados por vírgulas:

1.9.0, 1.10.0, 1.2.0, 1.11.0, 1.9.5

Retorne apenas a lista, sem explicações.
```

## Etapa 2 - Verifique o resultado

A resposta esperada é:

```text
1.2.0, 1.9.0, 1.9.5, 1.10.0, 1.11.0
```

Verifique:

- [ ] A ordem está correta.
- [ ] A resposta contém somente a lista.
- [ ] Não foram necessárias correções.

Se a resposta estiver incorreta, peça uma correção e registre a nova tentativa.

## Etapa 3 - Registre o resultado

| Métrica | Resultado |
|---|---|
| Modelo utilizado | |
| Tempo total (início ao fim) | |
| AI Credits consumidos (todas as tentativas) | |
| Número de tentativas | |
| Resultado correto? | |

## Etapa 4 - Repita com o modelo de maior custo

Abra uma nova conversa, selecione o modelo de maior custo e envie exatamente o mesmo prompt.

Utilize os mesmos critérios de validação.

### Registre o resultado

| Métrica | Resultado |
|---|---|
| Modelo utilizado | |
| Tempo total (início ao fim) | |
| AI Credits consumidos (todas as tentativas) | |
| Número de tentativas | |
| Resultado correto? | |

---

# Parte 2 - Tarefa aberta: planejar uma aplicação

Agora vamos comparar os modelos em uma tarefa que exige mais interpretação e tomada de decisão.

## Etapa 1 - Execute com o modelo de menor custo

Abra uma conversa nova e envie:

```text
Uma pequena equipe quer acompanhar suas tarefas.

Sugira 3 funcionalidades essenciais para uma aplicação
simples e uma ordem de implementação.

Explique brevemente suas escolhas e indique
2 cuidados importantes.

Não escreva código.
```

## Etapa 2 - Avalie a resposta

Verifique:

- [ ] Apresentou 3 funcionalidades úteis.
- [ ] Propôs uma ordem de implementação coerente.
- [ ] Explicou brevemente as escolhas.
- [ ] Indicou 2 cuidados relevantes.
- [ ] Não escreveu código.

Não existe uma única resposta correta.

Avalie se o plano é útil, claro e adequado para uma aplicação simples.

Se necessário, solicite até duas correções adicionais.

## Etapa 3 - Registre o resultado

| Métrica | Resultado |
|---|---|
| Modelo utilizado | |
| Tempo total (início ao fim) | |
| AI Credits consumidos (todas as tentativas) | |
| Número de tentativas | |
| Requisitos atendidos (de 5) | |

## Etapa 4 - Repita com o modelo de maior custo

Abra uma nova conversa e execute exatamente o mesmo prompt com o segundo modelo.

Avalie utilizando o mesmo checklist.

### Registre o resultado

| Métrica | Resultado |
|---|---|
| Modelo utilizado | |
| Tempo total (início ao fim) | |
| AI Credits consumidos (todas as tentativas) | |
| Número de tentativas | |
| Requisitos atendidos (de 5) | |

---

# Parte 3 - Compare os resultados

Agora reúna os resultados das quatro execuções.

| Métrica | Tarefa específica: menor custo | Tarefa específica: maior custo | Tarefa aberta: menor custo | Tarefa aberta: maior custo |
|---|---|---|---|---|
| Modelo | | | | |
| Tempo total | | | | |
| AI Credits totais | | | | |
| Tentativas | | | | |
| Resultado aceitável? | | | | |

## Analise os resultados

Responda:

1. Na tarefa específica, qual modelo entregou o resultado correto com menor consumo?
2. Na tarefa aberta, o modelo de maior custo apresentou vantagens relevantes?
3. Algum modelo precisou de mais tentativas?
4. O modelo mais barato por execução também foi o mais econômico até chegar a um resultado aceitável?
5. Considerando qualidade, tempo e consumo, qual modelo você escolheria para cada tarefa?

### Custo por execução vs. custo por resultado útil

**Custo por execução:** quanto foi consumido em uma execução.

**Custo por resultado útil:** soma do consumo de todas as tentativas necessárias até obter uma resposta aceitável.

Por exemplo:

- Modelo A: 2 créditos por tentativa, mas precisou de 3 tentativas = 6 créditos.
- Modelo B: 4 créditos e acertou na primeira tentativa = 4 créditos.

Nesse exemplo hipotético, o modelo B tem um custo maior por tentativa, mas um custo menor para entregar o resultado esperado.

**Importante:** compare somente resultados que atendam aos critérios de aceite. Se uma resposta não ficou aceitável após três tentativas, registre "não alcançado".

---

# PLUS opcional - Conheça o Copilot Fusion

Além da seleção manual, o GitHub Copilot oferece o **Copilot Fusion**, que pode selecionar e combinar modelos conforme a tarefa.

Diferentemente da escolha manual de um único modelo, o Fusion utiliza mecanismos de roteamento e orquestração.

Isso pode ser interessante quando queremos equilibrar capacidade, qualidade e custo sem escolher manualmente um modelo para cada solicitação.

Para saber mais:

[Documentação oficial do GitHub Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion)

**Este conteúdo é apenas para aprofundamento. Não é necessário executar o Fusion neste desafio.**

---

## Critérios de sucesso

Ao finalizar, você deverá conseguir:

- [ ] Identificar dois modelos com preços diferentes.
- [ ] Consultar os preços na documentação oficial.
- [ ] Executar a tarefa específica com ambos os modelos.
- [ ] Executar a tarefa aberta com ambos os modelos.
- [ ] Registrar tempo, créditos e tentativas.
- [ ] Avaliar a qualidade usando critérios definidos.
- [ ] Comparar custo por execução e custo por resultado útil.
- [ ] Explicar por que o modelo mais barato nem sempre é a melhor escolha.

## Recursos de aprendizagem

- [Modelos e preços do GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)
- [Modelos disponíveis](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
- [Comparação de modelos](https://docs.github.com/en/copilot/reference/ai-models/model-comparison)
- [GitHub Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion)

## Conclusão

A escolha do modelo deve considerar a complexidade da tarefa, o custo e a qualidade necessária.

Para tarefas simples e bem definidas, modelos mais econômicos podem ser suficientes.

Para tarefas mais complexas, um modelo mais avançado pode compensar o custo adicional se reduzir erros e retrabalho.

**O objetivo não é escolher sempre o modelo mais barato, mas alcançar um resultado útil com o menor custo total possível.**

< Desafio anterior - **Início** - Próximo desafio >
