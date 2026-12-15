# Desafio 02 - Engenharia de contexto: menos ruído, custo sob controle

[< Desafio anterior](./Desafio-01.md) - **[Início](../README.md)** - [Próximo desafio >](./Desafio-03.md)

## Introdução

A aplicação NYC possui rotas de **eventos, restaurantes e bairros**. O arquivo `.github/copilot-instructions.md` contém regras de todas essas áreas, mesmo quando a tarefa envolve apenas eventos.

Neste desafio, você vai **medir, reorganizar e medir novamente** o contexto fornecido ao GitHub Copilot. O objetivo não é simplesmente encurtar um arquivo: é manter as instruções necessárias, evitar regras irrelevantes e observar o efeito sobre **consumo e qualidade**.

**Não há economia garantida.** O modelo pode variar as respostas, usar cache ou consultar arquivos diferentes. Uma execução fornece uma observação, não uma prova causal.

### O que você vai fazer

1. **Antes:** pedir uma análise da rota de eventos com as instruções originais.
2. **Otimizar:** separar instruções gerais e específicas com ajuda do Copilot e revisão humana.
3. **Depois:** repetir exatamente a mesma análise e comparar resultados.
4. **Bônus opcional:** experimentar uma Agent Skill e um script determinístico para tarefas repetitivas.

## Preparação

Abra **`Student/Resources/Challenge-02-NYCApp`

- **Codespaces:** use **Arquivo > Abrir Pasta** e selecione essa pasta dentro da cópia do repositório. Se já estiver em `Resources`, abra `Challenge-02-NYCApp`.
- **Local:** clone ou baixe o repositório (veja o Desafio 00) e abra a mesma pasta.
- **Resources.zip:** abra `Challenge-02-NYCApp` da pasta extraída, incluindo `.github`.

Os caminhos abaixo são relativos à raiz de `Challenge-02-NYCApp`. **Não use `Coach/Solutions` como ponto de partida.**

Antes de começar:

- Mantenha **o mesmo modelo, ambiente e configurações** nas duas medições.
- Use **uma conversa nova em cada medição** e não anexe arquivos manualmente.
- Não altere código ou dados entre as medições.
- Guarde uma cópia do arquivo original **fora do workspace** para poder restaurá-lo.
- Confira, quando a interface permitir, se as instruções do repositório foram efetivamente incluídas no contexto.
- Registre créditos ou tokens **somente quando houver dados reais** (veja o Desafio 00). Se não estiverem disponíveis, escreva `não disponível`.

> **Atenção:** `copilot-instructions.md` contém regras gerais do repositório. Arquivos `.github/instructions/*.instructions.md` usam `applyTo` para definir a quais arquivos se aplicam. Isso não significa que todos os tokens do arquivo original eram necessariamente cobrados em toda interação.

---

## Parte 1 - Antes: observe o contexto original

1. Abra `.github/copilot-instructions.md` e identifique regras de eventos, restaurantes, bairros, frontend, testes e APIs.
2. **Não edite nenhum arquivo ainda.** Inicie uma conversa nova com o modelo escolhido.
3. Envie o prompt abaixo, sem anexos manuais:

```text
Analise a implementação atual da rota
GET /events/free-this-week.

Explique quais alterações são necessárias
para que ela funcione corretamente,
considerando as regras e convenções
definidas neste projeto.

Não modifique nenhum arquivo.
```

4. Registre o consumo informado e confira se a resposta cobriu os quatro requisitos.
### Registre o resultado — Antes da otimização

Antes de continuar, preencha a tabela com os dados desta execução.

| Métrica | Resultado |
|---|---|
| Modelo utilizado | |
| Tempo total (início ao fim) | |
| AI Credits consumidos | |
| Requisitos atendidos (de 5) | |

**Importante:** registre os dados agora, antes de iniciar
a reorganização das instruções.
---

## Parte 2 - Otimize as instruções

Agora você vai reorganizar as regras para que as instruções gerais sejam curtas e as específicas tenham escopo apropriado.

### Etapa 1 - Peça uma proposta ao Copilot

Use uma nova interação (o consumo desta atividade é o **investimento de otimização**, separado das duas medições):

```text
Analise o arquivo .github/copilot-instructions.md.

Quero otimizar a engenharia de contexto deste projeto.

Reorganize as instruções para que:

1. O arquivo copilot-instructions.md contenha apenas
   regras gerais aplicáveis a todo o projeto.

2. As regras específicas de APIs, eventos, restaurantes
   e bairros sejam movidas para arquivos separados em
   .github/instructions/, utilizando applyTo apropriado.

3. As regras de frontend, testes e outros assuntos
   também sejam preservadas em arquivos específicos
   quando necessário.

4. Instruções duplicadas sejam consolidadas.

5. Possíveis conflitos sejam identificados,
   especialmente entre o formato genérico
   { count, data } e o contrato específico
   { count, events }.

Não altere nenhum arquivo de código.

Apresente primeiro a proposta de reorganização
e aguarde minha aprovação antes de aplicar.
```

### Etapa 2 - Revise e aplique

1. Confira a proposta e peça ajustes, se necessário.
2. Autorize a criação dos arquivos somente após a revisão.
3. Inspecione o diff para verificar se as regras importantes foram preservadas.
4. Confira se os arquivos específicos possuem applyTo adequado. Por exemplo:

```yaml
---
applyTo: "src/routes/events.ts"
---
```

### Etapa 3 - Registre o investimento

Anote o tempo e os créditos (se disponíveis) gastos para **analisar, reorganizar e revisar** as instruções. Esse esforço não deve ser confundido com a economia por consulta.

---

## Parte 3 - Depois: repita e compare

1. Sem modificar o código, abra **outra conversa nova** com o mesmo modelo.
2. Envie **exatamente o mesmo prompt da Parte 1**, sem anexos manuais.
3. Confira se as instruções específicas foram aplicadas quando relevantes.
4. Registre o consumo e avalie a resposta com os mesmos critérios.
   ### Registre o resultado — Depois da otimização

Preencha a tabela assim que terminar a segunda consulta.

| Métrica | Resultado |
|---|---|
| Modelo utilizado | |
| Tempo total (início ao fim) | |
| AI Credits consumidos | |
| Requisitos atendidos (de 5) | |

### Comparação final

Agora utilize os resultados registrados nas Partes 1 e 3.

| Métrica | Antes | Depois |
|---|---|---|
| Modelo utilizado | | |
| Tempo total | | |
| AI Credits consumidos | | |
| Requisitos atendidos (de 5) | | |


### Comparação

| Métrica | Antes | Depois |
|---|---|---|
| Modelo utilizado | | |
| Tempo da consulta (início ao fim) | | |
| Créditos consumidos (se disponíveis) | | |
| Requisitos atendidos (de 5) | | |


### Reflexão

- A resposta continuou correta após a reorganização?
- As regras de outros domínios deixaram de aparecer nas instruções gerais?
- O consumo observado mudou? O cache, a seleção de arquivos ou a variabilidade do modelo podem ter influenciado?
- Se a reorganização custou créditos, quantas consultas equivalentes seriam necessárias para recuperar esse investimento **caso** a economia observada se repetisse?

---

## Bônus opcional A - Crie uma Agent Skill reutilizável

**Quando faz sentido:** quando há um procedimento especializado que será repetido em várias tarefas, e não apenas uma regra geral de codificação.

1. Crie `.github/skills/free-events-endpoint/SKILL.md` com nome, descrição e etapas para orientar a implementação de endpoints de eventos gratuitos.
2. Inclua orientações para verificar preço, intervalo de datas, ordenação e contrato de resposta.
3. Peça explicitamente ao Copilot para usar a skill ao **planejar**, sem modificar arquivos, a implementação de `GET /events/free-this-week`.
4. Confira, quando possível, se a skill foi carregada e registre o consumo.

**Não assuma custo zero:** skills podem reduzir repetição e carregar conteúdo sob demanda, mas também acrescentam contexto quando utilizadas.

Referência: [Agent Skills no VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills).

---

## Bônus opcional B - Troque análise repetitiva por um script

**Quando faz sentido:** para uma verificação objetiva e repetível, como validar se cada evento possui `name`, `date`, `location`, `borough` e `price` válidos.

1. Peça ao Copilot para criar um script de validação em `scripts/validate-events.ts` que **leia os dados de eventos já existentes no projeto**, sem alterar esses dados.
2. O script deve listar somente registros inválidos e os motivos, retornando código de saída diferente de zero quando encontrar erros.
3. Revise o código do script e execute-o localmente.
4. Execute-o uma segunda vez **sem pedir ao modelo para reavaliar todos os registros**.
5. Compare a ideia de pedir repetidamente uma análise à IA com reutilizar uma verificação determinística. Se medir consumo, registre separadamente o custo de criar o script e o de cada chamada ao Copilot.

**Aprendizado:** o script tem custo inicial de criação e manutenção, mas pode ser reutilizado sem uma nova inferência de IA para cada validação. A execução local do script não é, por si só, consumo de AI Credits.

Referência: [GitHub — Otimizar o uso de IA](https://docs.github.com/pt/enterprise-cloud@latest/copilot/tutorials/optimize-ai-usage).

---

## Critérios de sucesso

- [ ] Registrei uma consulta com as instruções originais.
- [ ] Reorganizei as instruções gerais e específicas com revisão humana.
- [ ] Preservei regras relevantes e tratei o conflito `{ count, data }` vs. `{ count, events }`.
- [ ] Repeti o mesmo prompt com o mesmo modelo, sem alterar o código.
- [ ] Comparei consumo disponível e qualidade das respostas.
- [ ] Sei explicar por que **menos texto no arquivo não equivale automaticamente a menos créditos**.

## Conclusão

Engenharia de contexto não significa remover informações indiscriminadamente. Significa **fornecer as instruções certas para a tarefa certa**, verificar a qualidade do resultado e medir o custo quando os dados estiverem disponíveis. Skills e scripts determinísticos são estratégias complementares para evitar repetição e trabalho desnecessário do modelo.

[< Desafio anterior](./Desafio-01.md) - **[Início](../README.md)** - [Próximo desafio >](./Desafio-03.md)
< Desafio anterior - **Início** - Próximo desafio >

