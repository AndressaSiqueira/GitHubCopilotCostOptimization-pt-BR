# Desafio 01 - Prompt direto vs. desenvolvimento orientado por especificação

< Desafio anterior - **Início** - Próximo desafio >

## Introdução

Neste desafio, você construirá a mesma aplicação duas vezes usando o GitHub Copilot:

1. **Prompt direto:** você criará suas próprias instruções para o Copilot.
2. **Spec-Driven Development (SDD):** você utilizará uma especificação estruturada em um arquivo Markdown.

O objetivo é comparar o tempo, o consumo de créditos, as perguntas feitas pelo Copilot e o resultado das duas abordagens.

**Não existe um vencedor definido.** Um prompt bem elaborado pode ser suficiente para tarefas simples, enquanto uma especificação estruturada pode trazer benefícios em projetos mais complexos ou que precisam evoluir.

### O que é SDD?

Spec-Driven Development (SDD) é uma abordagem em que os requisitos são documentados antes da implementação.

Em vez de depender apenas das instruções de uma conversa, o Copilot utiliza uma especificação que pode ser revisada, versionada e reutilizada.

Neste exercício, utilizaremos uma versão simplificada de SDD, com apenas um arquivo `sdd.md`.

Não será necessário instalar ferramentas adicionais ou seguir um processo completo de SDD.

Para conhecer abordagens mais completas:

- [HVE Core](https://github.com/microsoft/hve-core)
- [GitHub Spec Kit](https://github.com/github/spec-kit)

**Importante:** SDD não garante menor consumo de tokens nem melhores resultados. O objetivo é observar as diferenças e entender quando cada abordagem pode fazer mais sentido.

---

## Objetivo do experimento

Investigar como diferentes formas de orientar o GitHub Copilot influenciam:

- O tempo necessário para concluir uma tarefa.
- O consumo de créditos.
- A quantidade de perguntas feitas pelo Copilot.
- O atendimento aos requisitos.
- A previsibilidade da implementação.

## Aplicação

Você deverá desenvolver uma aplicação simples de notas utilizando **React e TypeScript**.

### Requisitos

1. Permitir criar, visualizar, editar e excluir notas (CRUD).
2. Cada nota deve possuir um título obrigatório e conteúdo opcional.
3. Armazenar as notas somente em memória.
4. Não utilizar backend, banco de dados ou armazenamento persistente.
5. Não incluir testes automatizados.
6. Executar localmente.

Esses requisitos serão utilizados para avaliar as duas implementações.

## Preparação

Para tornar a comparação mais justa:

- Utilize o mesmo modelo do GitHub Copilot nas duas partes.
- Execute as atividades no mesmo ambiente.
- Inicie cada implementação em uma pasta vazia.
- Comece uma nova conversa para cada abordagem.
- Não reutilize arquivos ou código da primeira implementação.
- Utilize os mesmos critérios de validação nas duas partes.

### Como medir

Em cada abordagem:

1. Inicie a contagem do tempo quando começar a preparar o prompt ou o arquivo `sdd.md`.
2. Pare quando a aplicação estiver funcionando e a validação manual estiver concluída.
3. Registre quantas perguntas o Copilot fez durante a implementação.
4. Registre os créditos consumidos, quando disponíveis.
5. Conte quantos critérios do checklist foram atendidos.

Utilize as orientações de medição do Desafio 00.

Se uma métrica não estiver disponível, registre **"não disponível"**. Não invente ou estime valores sem evidência.

**Observação:** a especificação da Parte 2 será fornecida pronta. Portanto, o tempo original de elaboração desse documento não será medido neste exercício.

---

# Parte 1 - Desenvolva usando seu próprio prompt

Nesta primeira parte, você decidirá como orientar o GitHub Copilot para desenvolver a aplicação.

## Etapa 1 - Prepare o ambiente

1. Crie uma pasta vazia chamada `notes-app-prompt`.
2. Abra a pasta no VS Code.
3. Inicie uma nova conversa com o GitHub Copilot.
4. Selecione o modelo escolhido para o experimento.

No Codespaces, utilize o editor já aberto. Não é necessário executar `code .`.

## Etapa 2 - Crie seu prompt

Com base nos requisitos apresentados na seção **Aplicação**, escreva seu próprio prompt para o Copilot.

Você decide:

- Como organizar as instruções.
- Quais detalhes incluir.
- Como comunicar as restrições.
- Se deseja incluir critérios de aceite.
- Como solicitar a implementação.

**Não existe um prompt obrigatório.**

O objetivo é utilizar a abordagem que você normalmente adotaria para solicitar essa implementação ao Copilot.

Você pode consultar os requisitos enquanto prepara seu prompt.

Antes de executar, registre o prompt utilizado para poder consultá-lo durante a comparação final.

## Etapa 3 - Execute a implementação

Envie seu prompt ao GitHub Copilot e permita que ele desenvolva a aplicação.

Se o Copilot solicitar informações adicionais, responda para permitir a continuidade.

Observe:

- Quantas perguntas o Copilot fez.
- Quais decisões você precisou tomar.
- Se houve erros ou necessidade de correções.

Continue até que a aplicação esteja funcionando ou até identificar alguma limitação que impeça sua conclusão.

## Etapa 4 - Valide o resultado

Execute a aplicação e utilize o checklist abaixo.

### Checklist de validação

- [ ] É possível criar uma nota com título e conteúdo.
- [ ] É possível criar uma nota sem conteúdo.
- [ ] Não é possível criar uma nota sem título.
- [ ] As notas criadas são exibidas.
- [ ] É possível editar o título e o conteúdo de uma nota.
- [ ] É possível excluir uma nota.
- [ ] As notas são mantidas apenas em memória, sem persistência.

Para verificar o último item, recarregue a página e confirme que as notas não foram recuperadas de armazenamento persistente.

Registre quantos dos sete critérios foram atendidos.

Mantenha o projeto para a comparação final.

## Métricas da Parte 1

| Métrica | Resultado |
|---|---|
| Modelo utilizado | |
| Tempo total (início ao fim) | |
| Créditos consumidos | |
| Perguntas feitas pelo Copilot | |
| Requisitos atendidos (de 7) | |

---

# Parte 2 - Desenvolva usando SDD

Agora você desenvolverá a mesma aplicação utilizando uma especificação estruturada.

A principal diferença é que os requisitos estarão registrados em um arquivo que poderá ser revisado, versionado e reutilizado.

## Etapa 1 - Prepare o ambiente

1. Crie uma pasta vazia chamada `notes-app-sdd`.
2. Abra a pasta no VS Code.
3. Selecione o mesmo modelo utilizado na Parte 1.
4. Inicie uma nova conversa com o GitHub Copilot.

Não reutilize arquivos da implementação anterior.

## Etapa 2 - Crie o arquivo de especificação

Na raiz do projeto, crie um arquivo chamado `sdd.md`.

Adicione o seguinte conteúdo:

```markdown
# Especificação: aplicação de notas

## Objetivo

Desenvolver uma aplicação de notas utilizando React e TypeScript,
executada localmente.

## Modelo de dados

Cada nota deve possuir:

- id: identificador único
- title: string obrigatória
- content: string opcional

## Requisitos funcionais

### REQ-001 - Criar notas

O usuário deve conseguir criar notas com título obrigatório
e conteúdo opcional.

### REQ-002 - Visualizar notas

O usuário deve conseguir visualizar todas as notas criadas
durante a sessão.

### REQ-003 - Editar notas

O usuário deve conseguir modificar o título e o conteúdo
de uma nota existente.

A edição não deve criar uma nota duplicada.

### REQ-004 - Excluir notas

O usuário deve conseguir excluir uma nota existente.

### REQ-005 - Validação

Não deve ser possível criar ou atualizar uma nota
com título vazio.

O conteúdo pode permanecer vazio.

### REQ-006 - Armazenamento

As notas devem permanecer somente no estado em memória
da aplicação.

Não deve existir armazenamento persistente.

## Restrições técnicas

- Utilizar React e TypeScript.
- Executar localmente.
- Não utilizar backend.
- Não utilizar banco de dados.
- Não utilizar localStorage ou IndexedDB.
- Não utilizar arquivos para persistência.
- Não implementar testes automatizados.

## Critérios de aceite

A implementação estará concluída quando:

1. O CRUD estiver funcionando.
2. O título obrigatório for validado.
3. O conteúdo opcional for permitido.
4. As notas permanecerem somente em memória.
5. Todas as restrições técnicas forem respeitadas.
```

**Observação:** neste exercício, a especificação é fornecida pronta para simplificar a atividade.

Em um projeto real, sua criação e revisão também exigiriam tempo e poderiam consumir recursos de IA.

## Etapa 3 - Implemente a aplicação

Inicie a execução utilizando o seguinte prompt:

```text
Leia o arquivo sdd.md deste projeto.

Implemente a aplicação React e TypeScript
seguindo os requisitos e restrições documentados.

Não adicione funcionalidades fora do escopo.

Ao finalizar, verifique se a implementação atende
aos critérios de aceite da especificação.
```

Permita que o Copilot desenvolva a aplicação.

Observe:

- Quantas perguntas o Copilot fez.
- Quais decisões você precisou tomar.
- Se houve erros ou necessidade de correções.

## Etapa 4 - Valide o resultado

Execute a aplicação e utilize exatamente o mesmo checklist da Parte 1.

Verifique também se a implementação respeitou as restrições documentadas no `sdd.md`.

Funcionalidades extras não contam como vantagem se não foram solicitadas.

## Métricas da Parte 2

| Métrica | Resultado |
|---|---|
| Modelo utilizado | |
| Tempo total (início ao fim) | |
| Créditos consumidos | |
| Perguntas feitas pelo Copilot | |
| Requisitos atendidos (de 7) | |

---

# Parte 3 - Compare os resultados

Agora compare as duas experiências.

| Métrica | Prompt direto | SDD |
|---|---|---|
| Modelo utilizado | | |
| Tempo total | | |
| Créditos consumidos | | |
| Perguntas feitas pelo Copilot | | |
| Requisitos atendidos (de 7) | | |

## Analise os resultados

Considere três dimensões:

### 1. Resultado

As duas aplicações atenderam aos mesmos requisitos?

### 2. Esforço e consumo

Qual abordagem exigiu menos tempo, perguntas e recursos do Copilot durante o exercício?

### 3. Reutilização

Se outra pessoa precisasse continuar o desenvolvimento, qual abordagem ofereceria uma referência mais clara dos requisitos?

**Lembre-se:** o tempo gasto copiando uma especificação pronta não representa o esforço necessário para elaborá-la do zero.

---

## Perguntas para reflexão

1. Como você decidiu estruturar seu prompt na Parte 1?
2. Seu prompt incluiu todos os requisitos ou deixou decisões para o Copilot?
3. O Copilot fez perguntas ou tomou decisões inesperadas?
4. A especificação ajudou a tornar os requisitos mais explícitos?
5. Qual abordagem consumiu menos recursos durante a implementação?
6. O resultado justifica o esforço adicional de utilizar uma especificação?
7. Se a aplicação precisasse evoluir durante vários meses, sua escolha seria diferente?

## Critérios de sucesso

Ao finalizar o desafio, você deverá conseguir:

- [ ] Criar um prompt próprio para orientar o GitHub Copilot.
- [ ] Desenvolver uma aplicação utilizando esse prompt.
- [ ] Desenvolver a mesma aplicação utilizando uma especificação Markdown.
- [ ] Validar as duas implementações.
- [ ] Registrar tempo, consumo e perguntas feitas pelo Copilot.
- [ ] Comparar os resultados.
- [ ] Explicar quando um prompt direto pode ser suficiente e quando uma especificação estruturada pode trazer benefícios.

## Conclusão

**Uma especificação não garante menor consumo de tokens nem melhor resultado na primeira execução.**

Para tarefas pequenas e bem definidas, um prompt direto pode ser mais eficiente.

Já em projetos complexos, com muitos requisitos ou necessidade de manutenção, uma especificação estruturada pode ajudar a reduzir ambiguidades e preservar decisões.

O objetivo não é utilizar sempre a abordagem mais elaborada, mas **escolher o nível de estruturação adequado à tarefa e considerar o custo total para chegar a um resultado útil.**

## Limitações do experimento

- O Copilot pode produzir resultados diferentes mesmo utilizando o mesmo modelo.
- A aplicação é pequena e pode não demonstrar todos os benefícios do SDD.
- A especificação foi fornecida pronta, portanto seu custo original de elaboração não está incluído.
- O tempo de execução pode variar conforme o ambiente, as instalações e a experiência do participante.
- Uma única execução não comprova que uma abordagem será sempre mais econômica.
