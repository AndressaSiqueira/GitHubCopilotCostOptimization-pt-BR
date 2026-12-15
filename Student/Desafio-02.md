# Desafio 02 - Engenharia de contexto (aplicação NYC)

[< Desafio anterior](./Desafio-01.md) - **[Início](../README.md)** - [Próximo desafio >](./Desafio-03.md)

## Introdução

Neste desafio, você vai organizar as informações que o Copilot recebe ao trabalhar na [aplicação NYC](./Resources/Challenge-02-NYCApp/). Esse conjunto de informações é o **contexto** da tarefa.

A aplicação tem rotas de eventos, restaurantes e bairros, além de um [arquivo de instruções `.github/copilot-instructions.md`](./Resources/Challenge-02-NYCApp/.github/copilot-instructions.md) longo de propósito. Ele mistura regras de todos esses assuntos, mesmo quando a tarefa envolve apenas um deles.

Instruções incluídas em várias interações podem consumir tokens repetidamente. Por isso, vale separar regras gerais das que só ajudam em tarefas específicas.

Você vai reorganizar essas regras e comparar uma busca ampla no projeto com a seleção de arquivos para anexar ao chat. Observe o uso de tokens e a qualidade das respostas. A meta é fornecer o contexto necessário, sem perder regras importantes; economia não é garantida.

### Escopos de instruções

| Escopo | Onde e quando usar |
|---|---|
| Global/pessoal (User) | Suas preferências para vários projetos, configuradas no VS Code para o tipo de sessão usado. Não são as regras da equipe |
| Repositório (Workspace) | `.github/copilot-instructions.md` na raiz do projeto: regras comuns às tarefas e às pessoas que trabalham nele |
| Por arquivo ou pasta | `.github/instructions/*.instructions.md` com `applyTo`: regras para os caminhos indicados, por exemplo `src/routes/events.ts` |

Aqui, "reduzir instruções globais" significa enxugar as regras **gerais do repositório**, não apagar suas preferências pessoais. Mantenha essas preferências iguais nas comparações. Abra a pasta `Challenge-02-NYCApp` como pasta principal do editor e confira se o Copilot encontrou e incluiu as instruções. Se houver regras diferentes em mais de uma fonte, não presuma que a ordem de prioridade seja igual em todos os tipos de sessão.

## Descrição

### Prepare o projeto inicial

Use a [pasta inicial do estudante](./Resources/Challenge-02-NYCApp/), que já contém o [arquivo de instruções a ser auditado](./Resources/Challenge-02-NYCApp/.github/copilot-instructions.md).

- **Codespaces:** na cópia do repositório disponível no ambiente, use **Arquivo > Abrir Pasta** e abra `Student/Resources/Challenge-02-NYCApp`. Se o ambiente já estiver aberto em `Resources`, abra apenas `Challenge-02-NYCApp`
- **IDE local:** clone ou baixe o repositório completo conforme o [Desafio 00](./Desafio-00.md) e abra a mesma pasta do projeto como raiz do workspace. O arquivo de instruções também está incluído nessa cópia
- **Pacote do instrutor:** se estiver usando `Resources.zip`, abra `Challenge-02-NYCApp` dentro da pasta extraída e confirme que a subpasta `.github` foi incluída

Os caminhos `.github/...` e `src/...` usados abaixo são relativos à pasta `Challenge-02-NYCApp`, não à raiz do repositório do workshop. O material em `Coach/Solutions` é o gabarito; não o use como ponto de partida nem substitua o arquivo inicial pelas instruções já reorganizadas da solução.

### Parte 1 - Separe as instruções gerais das específicas

Nesta parte, compare **antes e depois da reorganização das instruções**, sem alterar o código das rotas nem os anexos entre as duas medições.

1. Leia o [arquivo inicial `.github/copilot-instructions.md`](./Resources/Challenge-02-NYCApp/.github/copilot-instructions.md) e separe as regras em três grupos:
	 - úteis para qualquer tarefa do projeto
	 - específicas de eventos
	 - de outros assuntos, como restaurantes, bairros, frontend e testes
2. Antes de editar, guarde uma cópia do arquivo fora da pasta aberta no editor. Em uma conversa nova, envie **"Quais dados ou funcionalidades esta aplicação oferece?"**. Preencha a linha **Antes** com os tokens de entrada/saída disponíveis, a fonte e sua avaliação da resposta. Guarde o modelo e a lista de anexos para repetir a consulta nas mesmas condições.
   Depois dessa primeira medição, você pode pedir ao Copilot:
   ```text
   Revise .github/copilot-instructions.md e proponha uma reorganização:
   mantenha regras comuns do projeto nesse arquivo; mova regras da API e de
   eventos para .github/instructions/api.instructions.md e
   events.instructions.md com applyTo apropriado; identifique duplicações,
   conflitos e regras fora da tarefa sem descartá-las silenciosamente.
   Explique a proposta e aguarde minha revisão antes de aplicá-la.
   ```
   **Revisão humana obrigatória:** confira a proposta e a comparação das alterações (*diff*) antes de aceitar. Preserve as regras necessárias e mova as de outros assuntos para arquivos adequados, em vez de apagá-las. Só então deixe o arquivo geral mais enxuto.
3. Crie arquivos em `.github/instructions/` para as regras específicas. Por exemplo, use `api.instructions.md` para regras das rotas e `events.instructions.md` para as de eventos. Indique em `applyTo` os caminhos aos quais cada arquivo se aplica.
4. Organize as regras de eventos para que sejam fáceis de encontrar ao trabalhar em `src/routes/events.ts`.
5. Crie uma **skill**, um guia reutilizável para uma tarefa, em `.github/skills/free-events-endpoint/SKILL.md`. Descreva como implementar um endpoint de eventos gratuitos. Na Parte 2, peça explicitamente ao Copilot para usá-la e confira o carregamento. Skills também podem ser encontradas automaticamente conforme a tarefa; não presuma custo zero nem uso apenas quando solicitado.

No início do arquivo de instruções de eventos, use este cabeçalho YAML (*frontmatter*):

```yaml
---
applyTo: "src/routes/events.ts"
---
```

Depois da reorganização e **antes de alterar as rotas**, repita a mesma consulta em outra conversa nova com o mesmo modelo e anexos. Preencha a linha **Depois** e compare o uso e a qualidade das respostas. Use a [regra de medição do Desafio 00](./Desafio-00.md#regra-de-medição-para-todo-o-workshop).

| Instruções | Modelo/sessão | Tokens de entrada | Tokens de saída | Créditos/custo disponível | Fonte do uso real | Qualidade / resposta completa? |
|---|---|---|---|---|---|---|
| Antes (originais) | | | | | | |
| Depois (reorganizadas) | | | | | | |

Calcule **antes − depois** apenas para medidas do mesmo tipo que estejam disponíveis nas duas execuções. O tamanho do arquivo não informa quantos tokens foram cobrados. Se não houver esse dado, registre "não disponível".

### Parte 2 - Corrija a rota de eventos

A rota já existe, mas ainda retorna todos os eventos, sem aplicar os filtros pedidos. **Você pode usar o GitHub Copilot para editar os arquivos**, inclusive no modo agente. Revise as alterações antes de aceitá-las. Peça para usar a skill criada na Parte 1 e confira seu carregamento.

Complete `GET /events/free-this-week` em `src/routes/events.ts` com este comportamento:

- inclua eventos em que `price === 0`
- inclua apenas eventos nos próximos 7 dias
- ordene por data em ordem crescente
- retorne JSON no formato `{ count, events }`

Importante:

- modifique `src/routes/events.ts`
- não modifique `src/routes/restaurants.ts`
- não modifique `src/routes/neighborhoods.ts`

**Revisão humana obrigatória:** confira os filtros de preço e data, a ordenação e o formato da resposta no diff. Confirme que as rotas de restaurantes e bairros não mudaram. Corrija ou peça ao Copilot para corrigir o que não atender aos requisitos.

### Parte 3 - Compare a busca ampla com arquivos anexados

No GitHub Copilot Chat, envie a mesma pergunta em duas conversas novas:

"Quais dados ou funcionalidades esta aplicação oferece?"

Em cada conversa, use uma das opções e registre os tokens disponíveis:

1. Com contexto amplo, como `#Codebase` ou busca no workspace, sem anexar manualmente os arquivos específicos
2. Com arquivos específicos anexados ao chat (por exemplo: `src/routes/events.ts`, `src/data/events.ts` e os arquivos de instruções relevantes)

Esta comparação é separada do antes/depois da Parte 1. Mantenha modelo, código e instruções iguais em A e B; mude **apenas os anexos**. Anote os dados disponíveis nos logs, compare a qualidade das respostas e calcule a diferença quando for possível.

| Execução | Tokens de entrada | Tokens de saída | Fonte do uso real | Qualidade / resposta completa? |
|---|---|---|---|---|
| A (ampla) | | | | |
| B (anexos específicos) | | | | |

Se a fonte não expuser essas contagens, registre **"não disponível"**, sem estimar tokens pelo tamanho da resposta.

Como a pergunta é sobre **toda** a aplicação, anexar só eventos pode deixar restaurantes e bairros de fora da resposta. Verifique o que faltou, não apenas quantos tokens foram usados. Uma busca ampla procura informações relevantes; `#Codebase` não significa enviar todo o repositório ao modelo.

Anote também quanto da janela de contexto estava ocupado em cada conversa:

- Tokens ocupados / Capacidade total da janela
- Porcentagem ocupada

Formato a preencher com dados reais:

- Execução A (ampla): [tokens ocupados] / [capacidade informada] ([utilização informada]%)
- Execução B (com escopo): [tokens ocupados] / [capacidade informada] ([utilização informada]%)

Esses valores mostram o **espaço ocupado na janela**, não o consumo cobrado pela execução. Faça o registro no mesmo momento de cada conversa, por exemplo, ao receber a resposta final. Marque como "não disponível" o que não aparecer.

Em seguida, calcule:

- Diferença de tokens utilizados (A - B)
- Diferença de ocupação em pontos percentuais: porcentagem de A menos porcentagem de B

Use esta tabela para registrar suas medições:

| Execução | Estratégia de contexto | Consulta | Tokens utilizados | Total de tokens da janela de contexto | Utilização % | Observações |
|-----|------------------|-------|-------------|-----------------------------|---------------|-------|
| A | Ampla (`#Codebase` ou equivalente) | Quais dados ou funcionalidades esta aplicação oferece? | | | | |
| B | Arquivos específicos anexados | Quais dados ou funcionalidades esta aplicação oferece? | | | | |

| Métrica de comparação | Valor |
|-------------------|-------|
| Diferença de tokens utilizados (A - B) | |
| Diferença de utilização em pontos percentuais (A - B) | |


## Critérios de sucesso

Ao terminar, confira se você consegue:

- Mostrar que `.github/copilot-instructions.md` é significativamente menor que o original
- Mostrar os arquivos de instruções com escopo criados em `.github/instructions/`
- Mostrar uma skill reutilizável criada em `.github/skills/free-events-endpoint/SKILL.md`
- Demonstrar uma implementação correta de `/events/free-this-week` em `src/routes/events.ts`, com revisão humana das alterações, inclusive quando feitas pelo Copilot
- Demonstrar que `src/routes/restaurants.ts` e `src/routes/neighborhoods.ts` permaneceram inalterados
- Comparar tokens entre `#Codebase` e arquivos anexados para a mesma pergunta
- Mostrar a comparação de tokens e janela de contexto da Parte 3 para a consulta "Quais dados ou funcionalidades esta aplicação oferece?" no Copilot Chat:
	- com contexto amplo, sem anexos específicos
	- com arquivos específicos anexados
	- com tokens ocupados e capacidade total da janela
	- com a porcentagem ocupada nas duas execuções
	- com as diferenças calculadas quando houver dados
- Comparar o antes/depois das instruções, mostrando o que foi revisado e se as respostas mantiveram a qualidade
- Comparar créditos quando for possível medir, sem exigir economia nem inventar valores ausentes

## Recursos de aprendizagem

- [Instruções personalizadas no VS Code](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [Contexto e anexos do Copilot Chat](https://code.visualstudio.com/docs/chat/copilot-chat-context)
- [Skills de agentes no VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills)

## Dicas

- Instruções gerais podem entrar no contexto de várias interações. O uso de cache e sua cobrança dependem do cliente e do modelo
- Confira nos logs se a skill foi carregada; não basta criar o arquivo
- Anexar um arquivo não impede o agente de fazer outras buscas ou consultar outras fontes
- Prefira regras curtas, úteis e sem repetição. Não há um tamanho de arquivo que garanta economia
- Em `.github/instructions/*.instructions.md`, escreva os caminhos de `applyTo` a partir da raiz do projeto
- Menos contexto pode reduzir informações desnecessárias, mas também pode deixar algo importante de fora. As regras separadas continuam precisando de revisão e manutenção
[< Desafio anterior](./Desafio-01.md) - **[Início](../README.md)** - [Próximo desafio >](./Desafio-03.md)
