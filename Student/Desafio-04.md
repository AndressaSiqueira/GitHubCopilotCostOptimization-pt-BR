# Desafio 04 - Configuração da sessão (ferramentas)

[< Desafio anterior](./Desafio-03.md) - **[Início](../README.md)** - [Próximo desafio >](./Desafio-05.md)

## Introdução

O MCP conecta o Copilot a ferramentas externas, como as do GitHub. Neste desafio, você vai fazer uma tarefa, anotar o resultado, desabilitar os MCPs que não são necessários e fazer a mesma tarefa novamente.

## Descrição

**O fluxo é: executar → anotar → desabilitar o que sobra → repetir → comparar.**

Antes de começar, confira com o instrutor se o MCP do GitHub está autorizado, conectado e autenticado. Não é necessário instalar novos MCPs. Não coloque credenciais no chat.

### Passo 1: Execute a tarefa

1. Anote quais servidores MCP estão habilitados e qual modelo está selecionado.
2. Abra uma conversa nova no Copilot Chat e envie este prompt:

```text
Usando o servidor MCP do GitHub, consulte o repositório público microsoft/TypeScript.
Retorne a descrição, a branch padrão e a URL do repositório.
Leia o package.json da raiz na branch padrão e liste os scripts e as devDependencies.
Inclua o link do arquivo fixado no commit consultado como evidência.
Informe se algum dado não puder ser obtido.
Não altere arquivos, não crie issues e não faça commits.
```

### Passo 2: Anote o resultado

1. Guarde a resposta e confira os dados nos links fornecidos e na [página do repositório](https://github.com/microsoft/TypeScript).
2. Expanda as chamadas de ferramentas no chat. Anote quais foram usadas e quantas chamadas ocorreram. Se não houver chamada ao MCP do GitHub, registre a falha: uma resposta plausível não comprova o uso do servidor.
3. Preencha a linha **Antes** da tabela. Registre tempo, erros e tokens/créditos quando disponíveis, com a fonte. Para medir o tempo, conte do envio à resposta final, incluindo aprovações e novas tentativas.

| Execução | MCPs habilitados | Ferramentas usadas / nº de chamadas | Tempo | Tokens / créditos e fonte | Resposta correta e completa? | Erros / tentativas extras |
|---|---|---|---|---|---|---|---|
| Antes | | | | | | |
| Depois | | | | | | |

Se uma métrica não aparecer, escreva **"Not visible" (não visível)**, não zero. Siga a [regra de medição do Desafio 00](./Desafio-00.md#regra-de-medição-para-todo-o-workshop); sem consumo atribuível à execução, compare apenas o que conseguiu observar.

### Passo 3: Desabilite os MCPs que estão sobrando

1. Pela Paleta de Comandos, abra **Chat: Open Customizations > MCP Servers**.
2. Desabilite os servidores que não foram usados e não são necessários para essa tarefa. Por exemplo: um MCP de banco de dados não é necessário para consultar esse repositório.
3. **Mantenha o MCP do GitHub habilitado**, com as ferramentas de consulta e leitura. Anote quais servidores desabilitou.

Os nomes dos controles variam por versão. Se não os encontrar, peça ajuda ao instrutor. **Stop Server** não é desabilitar: o servidor pode iniciar novamente. Não remova extensões nem altere configurações compartilhadas; confira se a seleção afeta outras sessões.

Se apenas o GitHub estiver habilitado ou não for possível desabilitar os demais, registre a limitação e acompanhe uma demonstração do instrutor. Não instale MCPs só para criar diferença.

### Passo 4: Execute a mesma tarefa novamente

1. Abra **outra conversa nova**, para não aproveitar a resposta anterior.
2. Use **exatamente o mesmo prompt do Passo 1**. Mantenha modelo, esforço de raciocínio, permissões, anexos e instruções iguais; não altere as skills.
3. Confira a resposta e preencha a linha **Depois**, usando o mesmo método de medição. Se o commit consultado mudou, registre essa diferença como uma limitação da comparação.

### Passo 5: Compare

- O Copilot entregou a mesma informação corretamente?
- Mudaram as ferramentas usadas, a quantidade de chamadas, o tempo ou os erros?
- Quando houve dados de consumo disponíveis, eles mudaram?

**Menos MCPs habilitados não garante economia.** As ferramentas podem ser carregadas só quando necessárias, e o agente pode escolher caminhos diferentes. Se nada mudar, esse também é um resultado válido.

Ao terminar, **restaure sua configuração pessoal de MCPs**.

## Critérios de sucesso

Ao terminar, confira se você consegue:

- Executar a tarefa e guardar a primeira resposta
- Identificar os MCPs que não são necessários e registrar quais desabilitou
- Repetir o mesmo prompt em uma conversa nova, mudando apenas os MCPs habilitados
- Comparar as duas respostas e preencher a tabela com os dados disponíveis, sem presumir economia

## Recursos de aprendizagem

- [Gerenciar ferramentas no VS Code](https://code.visualstudio.com/docs/agents/run/tools)
- [Adicionar e gerenciar servidores MCP no VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers)
- [Controles e solução de problemas de MCP](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers)
- [Agent Debug Logs e métricas](https://code.visualstudio.com/docs/agents/agent-troubleshooting/chat-debug-view)
- [Especificação de ferramentas MCP](https://modelcontextprotocol.io/specification/latest/server/tools)
- [Modelos e preços do GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)

**Validação manual antes do workshop:** o instrutor deve testar o prompt, a conexão com o GitHub, os controles de habilitação de MCPs e as métricas disponíveis na versão usada pelos participantes.
