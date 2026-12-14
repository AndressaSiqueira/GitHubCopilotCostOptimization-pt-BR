# Desafio 01 - Prompt direto vs. desenvolvimento orientado por especificação

[< Desafio anterior](./Desafio-00.md) - **[Início](../README.md)** - [Próximo desafio >](./Desafio-02.md)

## Introdução

Neste desafio, você construirá a mesma aplicação duas vezes com o GitHub Copilot:

1. Usando apenas um prompt direto
2. Usando uma especificação estruturada em um arquivo Markdown

Você vai comparar o tempo, o consumo de créditos, as vezes em que precisou intervir e o resultado das duas abordagens. Não há um vencedor definido de antemão.

Na segunda abordagem, você usará **desenvolvimento orientado por especificação (Spec-Driven Development, SDD)**: registrar os requisitos antes de pedir a implementação. Neste exercício, basta um arquivo `sdd.md`. Não é preciso criar documentos de regras gerais, planos ou listas de tarefas adicionais, nem usar comandos especiais.

> **Conceito-chave:** no SDD, o Copilot usa os requisitos da especificação para orientar a implementação.

Com os requisitos em um arquivo, você pode revisá-los, manter um histórico das decisões e reutilizá-los. Isso não resolve todas as dúvidas: preparar e revisar a especificação também dá trabalho e deve entrar na comparação.

**SDD não garante** uma resposta melhor ou um custo menor. Para uma aplicação pequena, o prompt direto pode ser suficiente. Avalie o custo de preparar a especificação e, se repetir o experimento, o que muda ao reutilizá-la.

Para saber mais, consulte [HVE Core](https://github.com/microsoft/hve-core) e [GitHub Spec Kit](https://github.com/github/spec-kit). Não é necessário instalar essas ferramentas ou seguir seus processos neste exercício.

## Objetivo do experimento

Nas duas execuções, use a mesma tecnologia e o mesmo modelo para construir uma aplicação com os mesmos requisitos.

### Aplicação

Você vai criar uma aplicação simples de notas com React e TypeScript.

Requisitos:

1. Criar, ler, atualizar e excluir notas (CRUD)
2. Cada nota deve ter um título obrigatório e conteúdo opcional
3. Manter as notas apenas na memória da aplicação
4. Não usar backend, banco de dados, armazenamento persistente ou testes automatizados
5. A aplicação deve ser implementada e executada localmente

## Preparação

Para comparar as duas abordagens nas mesmas condições:

- Use o mesmo computador e ambiente
- Use as mesmas versões do VS Code e do GitHub Copilot
- Use o mesmo modelo em ambas as execuções
- Inicie cada abordagem em uma pasta vazia e em uma nova conversa
- Não reutilize em uma abordagem os arquivos gerados pela outra
- Comece a medir quando enviar o pedido de implementação
- Pare quando a aplicação estiver funcionando e você tiver conferido manualmente as operações de criar, ler, atualizar e excluir notas

Anote também o tempo e o custo de preparar a especificação. Primeiro, registre essa etapa separadamente; depois, inclua-a no total.

Use a [regra de medição do Desafio 00](./Desafio-00.md#regra-de-medição-para-todo-o-workshop). O Copilot pode ajudar a formatar as tabelas ou transcrever dados fornecidos por você, mas os números devem vir de execuções reais ou fontes oficiais de uso.

---

## Parte 1 - Implementação com um prompt direto

### Etapa 1 - Abra uma pasta vazia

Crie uma pasta vazia chamada `notes-app-prompt` e abra-a no VS Code. Deixe o Copilot criar os arquivos e as subpastas do projeto. No Codespaces, use o editor que já está aberto; não é necessário executar `code .`.

### Etapa 2 - Inicie uma nova conversa

Selecione o modelo escolhido para o experimento e envie apenas o prompt abaixo:

```text
Construa uma aplicação simples de notas usando React e TypeScript.

Requisitos:

1. Crie, leia, atualize e exclua notas.
2. Cada nota deve ter um título obrigatório e conteúdo opcional.
3. Armazene as notas apenas no estado em memória da aplicação.
4. Não use backend, banco de dados, armazenamento persistente ou testes automatizados.

Implemente a aplicação completa na máquina local.
```

### Etapa 3 - Registre a execução

Anote início, término e créditos consumidos, quando disponíveis. Registre também as perguntas do Copilot, as escolhas de dependências que ele pediu para você fazer, suas intervenções e os erros ou correções necessários.

Responda ao que for necessário para continuar, mas anote cada interrupção.

### Etapa 4 - Verifique manualmente

Confirme que você consegue:

- Criar uma nota com título e conteúdo
- Criar uma nota sem conteúdo
- Impedir a criação de uma nota sem título
- Visualizar as notas criadas
- Atualizar o título e o conteúdo de uma nota
- Excluir uma nota
- Recarregar a página e observar que os dados podem ser perdidos

Mantenha o projeto para a comparação final.

### Métricas da Parte 1

| Modelo usado | Uso medido (tokens/créditos e fonte) | Custo estimado (unidade, tarifa e data) | Funcionamento e facilidade de uso (CRUD/UX) | Correções necessárias e tempo gasto |
|---|---|---|---|---|
| A preencher | A preencher ou não disponível | A preencher ou não mensurável | A preencher | A preencher |

---

## Parte 2 - Implementação com SDD

Agora, você vai construir a mesma aplicação usando os requisitos de um arquivo.

### Etapa 1 - Abra outra pasta vazia

Crie uma pasta vazia chamada `notes-app-sdd` e abra-a no editor. Não copie os arquivos da Parte 1 nem crie subpastas para a especificação.

### Etapa 2 - Crie o arquivo de especificação

Na raiz da pasta, crie um arquivo chamado `sdd.md` com o seguinte conteúdo:

```markdown
# Especificação: aplicação simples de notas

## Objetivo

Construa uma aplicação completa de notas usando React e TypeScript que seja executada
na máquina local. A aplicação deve permitir que os usuários criem, leiam,
atualizem e excluam notas.

## Tecnologia

- React
- TypeScript
- Ambiente de desenvolvimento local

## Modelo de dados da nota

Cada nota deve conter:

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id | string ou number | Sim | Identificador único gerado pela aplicação |
| title | string | Sim | Título da nota |
| content | string | Não | Conteúdo opcional da nota |

## Requisitos funcionais

### REQ-001: Criar notas

O usuário deve ser capaz de criar uma nota com um título obrigatório e conteúdo
opcional. Uma nota válida deve ser adicionada ao estado em memória e exibida.

### REQ-002: Ler notas

A aplicação deve exibir as notas criadas durante a sessão atual,
incluindo o título de cada nota e seu conteúdo, quando presente.

### REQ-003: Atualizar notas

O usuário deve ser capaz de atualizar o título e o conteúdo de uma nota existente.
A atualização deve substituir a nota existente sem criar uma duplicata.

### REQ-004: Excluir notas

O usuário deve ser capaz de excluir uma nota existente. A nota excluída deve ser
removida da memória e não ser mais exibida.

### REQ-005: Título obrigatório

A aplicação não deve criar nem atualizar uma nota com título vazio. O
conteúdo pode estar vazio.

### REQ-006: Estado em memória

As notas devem ser gerenciadas apenas no estado da aplicação do lado do cliente. As notas podem ser
perdidas quando a página for atualizada ou a aplicação for reiniciada.

## Restrições

- Use React e TypeScript
- Execute na máquina local
- Não use backend
- Não use banco de dados
- Não use localStorage, IndexedDB, arquivos ou outro armazenamento persistente
- Não inclua testes automatizados

## Definição de pronto

A aplicação está completa quando é executada localmente e o usuário consegue criar,
ler, atualizar e excluir notas, respeitando todas as restrições acima.
```

### Etapa 3 - Inicie uma nova conversa

Selecione o mesmo modelo usado na Parte 1 e envie:

```text
Leia o arquivo sdd.md deste projeto e implemente a aplicação completa
descrita nele na máquina local.

Siga a especificação exatamente. Não adicione requisitos ou funcionalidades
fora do escopo definido.
```

### Etapa 4 - Registre e verifique

Anote os mesmos dados da Parte 1 e repita a mesma verificação manual. Funcionalidades extras não contam como vantagem se não foram pedidas na especificação.

### Métricas da Parte 2

| Modelo usado | Uso medido (tokens/créditos e fonte) | Custo estimado (unidade, tarifa e data) | Funcionamento e facilidade de uso (CRUD/UX) | Correções necessárias e tempo gasto |
|---|---|---|---|---|
| A preencher | A preencher ou não disponível | A preencher ou não mensurável | A preencher | A preencher |

Anote separadamente o tempo, as revisões e o uso de IA na **preparação de `sdd.md`**, mesmo se o Copilot tiver ajudado. Se você recebeu o arquivo pronto e não sabe quanto custou prepará-lo, registre "não medido", não zero.

---

## Parte 3 - Compare os resultados

Preencha a tabela com os dados de ambas as execuções:

| Aspecto | Prompt direto | SDD com uma especificação pronta |
|---|---:|---:|
| Modelo utilizado | | |
| Tempo de implementação | | |
| Créditos consumidos durante a implementação | | |
| Perguntas durante a execução | | |
| Intervenções do usuário | | |
| Requisitos atendidos | | |
| Erros ou retrabalho | | |
| Facilidade de uso da aplicação (UX) | | |

### Três dimensões de análise

1. **Resultado:** as duas aplicações atenderam aos mesmos requisitos?
2. **Implementação:** com o prompt ou a especificação prontos, qual abordagem exigiu menos tempo, créditos e intervenções?
3. **Processo completo:** a conclusão muda quando você inclui o custo de preparar a especificação?

O tempo e o custo totais do SDD devem ser calculados como:

$$
T_{SDD\ total} = T_{specification} + T_{implementation}
$$

$$
C_{SDD\ total} = C_{specification} + C_{implementation}
$$

As fórmulas somam preparação e implementação, tanto para tempo quanto para custo. Uma especificação pronta pode acelerar a implementação, mas o esforço de prepará-la não deve ficar de fora.

Registre o tempo de trabalho humano separado do consumo de IA e do custo em dinheiro. Some apenas medidas da mesma unidade: minutos com minutos, créditos com créditos.

Se repetir o exercício para avaliar a reutilização, compare o custo da **primeira execução completa** com o **total acumulado após várias execuções**. Reutilizar o arquivo pode compensar o trabalho inicial, mas inclua a preparação, as atualizações da especificação, as revisões e cada implementação. Diferencie o que foi medido do que é apenas uma projeção.


## Critérios de sucesso

Ao terminar, confira se você consegue:

- Construir a mesma aplicação com um prompt direto e uma especificação Markdown
- Manter a tecnologia, o modelo e o escopo equivalentes em ambas as execuções
- Verificar manualmente as operações CRUD e as restrições
- Comparar tempo, créditos, perguntas e intervenções
- Separar o custo de implementação do custo de preparação
- Explicar por que duas aplicações que funcionam igualmente podem ter exigido tempos e custos diferentes
- Reconhecer que uma única execução não prova qual abordagem será melhor em todos os casos

## Perguntas para reflexão

1. Ambas as abordagens atenderam aos mesmos requisitos funcionais?
2. Qual abordagem exigiu mais decisões durante a implementação?
3. A especificação deixou os requisitos mais claros ou só fez você tomar as decisões antes?
4. Quanto tempo e quantos créditos foram usados para preparar a especificação?
5. O resultado muda quando esse custo é incluído?
6. Em quais situações a especificação poderia ser reutilizada e compensar seu custo inicial?
7. Uma aplicação maior ou uma alteração posterior nos requisitos produziria o mesmo resultado?

## Limitações do experimento

- Os modelos podem responder de formas diferentes a cada execução
- Como a aplicação é pequena, o prompt direto pode levar vantagem quando se considera todo o processo
- Sem critérios definidos antes, a avaliação visual depende da opinião de quem avalia
- Instalações, rede e experiência com as ferramentas também afetam o tempo
- Os resultados não demonstram que o SDD é sempre melhor ou pior
