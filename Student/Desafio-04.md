# Desafio 04 - Configuração da sessão (ferramentas)

[< Desafio anterior](./Desafio-03.md) - **[Início](../README.md)** - [Próximo desafio >](./Desafio-05.md)

## Introdução

O MCP permite conectar o Copilot a ferramentas externas, como as do GitHub. Neste desafio, você vai observar se a lista de ferramentas disponíveis muda a maneira como o Copilot trabalha: as buscas que faz, o número de chamadas e o resultado entregue.

As descrições das ferramentas e seus resultados podem ocupar contexto. Mas há uma diferença: uma ferramenta pode estar **disponível**, ter suas instruções **carregadas** ou ser **usada em uma chamada**. Nem tudo que está disponível é carregado ou usado.

## Descrição

Compare duas configurações: **mais ou menos ferramentas disponíveis** para executar a mesma tarefa. Não há economia garantida. Siga a [regra de medição do Desafio 00](./Desafio-00.md#regra-de-medição-para-todo-o-workshop) e use apenas os dados que conseguir consultar.

### Preparação

1. Abra o Copilot Chat no VS Code e selecione a sessão que usará no exercício. Registre versão do VS Code e da extensão, modelo, esforço de raciocínio e ambiente de execução (local ou Codespaces).
2. Confira com o instrutor se o servidor MCP do GitHub está autorizado e autenticado. Se precisar adicioná-lo, use **Chat: Open Customizations > MCP Servers > Add Server** ou **MCP: Add Server** pela Paleta de Comandos, seguindo a [configuração documentada](https://code.visualstudio.com/docs/agent-customization/mcp-servers) e as instruções do instrutor. Não coloque credenciais no chat.
3. Use o mesmo modelo, permissões, anexos e instruções em todas as execuções. Não altere as skills; anote quais foram carregadas, se essa informação aparecer.
4. Peça ao instrutor o SHA completo, o identificador do commit de `microsoft/TypeScript` que todos vão analisar. Substitua `[SHA]` no segundo prompt uma única vez e use esse mesmo texto em todas as execuções.

**Use sempre os mesmos dois prompts, nesta ordem.** O primeiro consulta informações básicas do repositório, também chamadas de metadados. O segundo lista arquivos e dependências. Em cada configuração, a conversa deve receber os dois prompts, sem alterações no texto.

**Prompt 1 — Consulta pronta para usar:**

```text
Usando o servidor MCP do GitHub, localize o repositório público microsoft/TypeScript.
Retorne sua descrição, branch padrão e URL do repositório.
Use os resultados das ferramentas como evidência e informe se algum dado não puder
ser obtido. Não altere arquivos, não crie issues e não faça commits.
```

**Prompt 2 — Continuação obrigatória: inventário somente leitura:**

```text
Usando o servidor MCP do GitHub, analise microsoft/TypeScript no commit [SHA].
Liste os caminhos de todos os arquivos package.json e tsconfig.json rastreados
nesse commit. Leia o package.json da raiz e liste dependências e devDependencies.
Inclua links de evidência fixados no commit. Informe limites de busca, paginação
ou resultados incompletos; não afirme que encontrou todos sem verificar.
Não altere arquivos, não crie issues e não faça commits.
```

Confira descrição, branch padrão e URL na [página do repositório](https://github.com/microsoft/TypeScript) e nos resultados do MCP. Na lista de arquivos, verifique os links para o commit combinado e os limites da busca. Se não houver chamada ao MCP, **a conexão não foi verificada**, mesmo que a resposta pareça certa. Registre essa falha.

### Como acessar ferramentas e configurações MCP

1. Selecione a sessão correta e confira se ela roda localmente ou em um ambiente remoto. Abra a Paleta de Comandos (**Ctrl+Shift+P** no Windows/Linux ou **Cmd+Shift+P** no macOS) e execute **Chat: Open Customizations**. Outra opção é **Open Customizations** no título do Chat.
2. Na aba **Tools**, expanda os grupos e marque ou desmarque as ferramentas editáveis. Se uma ferramenta MCP nativa do Copilot não puder ser alterada ali, peça ajuda ao instrutor para conferir a [lista `tools` da configuração MCP](https://code.visualstudio.com/docs/agents/reference/mcp-configuration#_portable-configuration). Não copie configurações de outro formato nem altere arquivos compartilhados para fazer o teste.
3. Para habilitar ou desabilitar um servidor inteiro, abra **MCP Servers** e use seu controle de habilitação ou as ações **Enable/Disable**. Você também pode executar **MCP: List Servers** pela Paleta de Comandos, selecionar o servidor e escolher uma ação disponível. **Stop Server** só interrompe a execução atual; o próximo pedido pode iniciar o servidor novamente.
4. Confira onde a mudança vai valer. Algumas seleções ficam salvas e afetam outras sessões na mesma máquina ou ambiente remoto. Prefira uma mudança restrita à sessão, se houver essa opção, e anote o que alterou. Não desabilite o GitHub nem as ferramentas necessárias para consulta e leitura.

Os controles mudam conforme a versão do VS Code, a extensão e o tipo de sessão, como Copilot ou Local. A documentação chama esse mecanismo de *harness*. No Local, ela também mostra **Configure Tools** no campo do chat. **Validação manual:** se você não encontrar os controles, peça ao instrutor para conferir o caminho na sua versão. Não remova extensões ou arquivos para tentar reproduzir o teste.

### Como observar e registrar

- Habilite os [Agent Debug Logs](https://code.visualstudio.com/docs/agents/agent-troubleshooting/chat-debug-view) **antes** do teste; eles não recuperam o que aconteceu antes da ativação. O recurso está em Preview. Confira com o instrutor qual configuração usar: `chat.agentHost.agentDebugLog.enabled` para Agent Host ou `github.copilot.chat.agentDebugLog.fileLogging.enabled` para Local.
- Abra **Developer: Open Agent Debug Logs** pela Paleta de Comandos ou **Show Agent Debug Logs** no menu do Chat. Clique na descrição da sessão, na barra de navegação no alto do painel, para abrir **Summary**. Use **Logs** para ver chamadas e erros. Você também pode expandir as chamadas no próprio chat.
- Após cada prompt, anote duração, ferramentas usadas, número de chamadas, tokens de entrada/saída disponíveis e créditos/custo. Informe de onde vêm os dados. Registre erros, etapas extras, esperas por aprovação e novas tentativas. Se usar cronômetro, conte do envio à resposta final, incluindo essas esperas.
- Se um dado não aparecer, escreva **"Not visible" (não visível)**, não zero nem uma estimativa. O espaço ocupado na janela não é o consumo cobrado. Um relatório que reúne várias sessões também pode não mostrar o custo exato deste teste.
- Confira se os metadados estão corretos e se a lista de arquivos está completa ou informa o que faltou verificar. Antes de compartilhar logs, revise prompts, caminhos, resultados e possíveis dados sensíveis.

### Compare a sessão com mais e menos ferramentas

**Objetivo:** verificar se a lista de ferramentas muda as ações do Copilot, o tempo gasto e o uso de recursos para a mesma tarefa.

1. **Configuração inicial:** registre a lista/quantidade de ferramentas habilitadas. Não é necessário habilitar novas integrações. Abra uma conversa nova, envie o Prompt 1 e anote os resultados; na mesma conversa, envie o Prompt 2 e anote novamente.
2. Confira quais ferramentas aparecem nas chamadas. Anote também as skills carregadas, quando essa informação estiver disponível.
3. **Configuração reduzida:** desabilite apenas ferramentas opcionais que não foram necessárias. Mantenha as de consulta de repositórios e busca/leitura de arquivos, com os mesmos acessos e limites. Anote a nova lista.
4. Abra outra conversa nova e repita **exatamente os mesmos Prompts 1 e 2, na mesma ordem**. Não mude o restante da configuração. Meça da mesma forma e guarde os registros de cada prompt.
5. Compare tempo, tokens/créditos disponíveis, chamadas, qualidade da resposta e etapas extras. Ao terminar, restaure sua configuração pessoal.

| Configuração | Ferramentas habilitadas (lista/quantidade) | Ferramentas usadas / chamadas | Duração dos dois prompts | Tokens / créditos e fonte | Resposta correta e completa? | Etapas extras / erros / tentativas |
|---|---|---|---|---|---|---|
| Inicial | | | | | | |
| Reduzida | | | | | | |

**Menos ferramentas não garante menos tokens.** O cliente pode carregar uma ferramenta só quando ela for necessária. Além disso, uma lista menor pode mudar a estratégia e exigir mais buscas ou tentativas. Se nada mudar, anote isso. Se não for possível reduzir a lista, registre o motivo e acompanhe uma comparação ao vivo do instrutor, sem inventar medidas.

### Discussão dos resultados

1. Como retirar ferramentas desnecessárias da seleção pode facilitar a escolha de ações pelo Copilot?
2. A lista de ferramentas mudou as ações, as chamadas ou as tentativas necessárias?
3. Por que menos ferramentas habilitadas não significa necessariamente menos tokens?
4. Por que tempo e uso podem variar mesmo com o mesmo prompt? Pense na rede, nas aprovações, nas escolhas do agente, nos resultados das ferramentas e no histórico. O que você conseguiu medir e o que ainda é uma hipótese?

## Critérios de sucesso

Ao terminar, confira se você consegue:

- Mostrar quais ferramentas MCP estavam habilitadas no início
- Obter e conferir descrição, branch padrão e URL de TypeScript, e concluir o inventário de caminhos e dependências ou declarar seus limites
- Identificar no chat ou nos logs quais ferramentas foram usadas
- Comparar tempo, créditos/tokens disponíveis, ferramentas usadas, qualidade das respostas e etapas extras nas configurações inicial e reduzida, sem exigir economia
- Registrar ferramentas antes/depois, medidas e fontes; calcular diferenças apenas com dados comparáveis e usar "Not visible" nos campos indisponíveis
- Explicar os quatro pontos da discussão, deixando claro o que foi medido

## Recursos de aprendizagem

- [Gerenciar ferramentas no VS Code](https://code.visualstudio.com/docs/agents/run/tools)
- [Adicionar e gerenciar servidores MCP no VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers)
- [Controles e solução de problemas de MCP](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers)
- [Agent Debug Logs e métricas](https://code.visualstudio.com/docs/agents/agent-troubleshooting/chat-debug-view)
- [Especificação de ferramentas MCP](https://modelcontextprotocol.io/specification/latest/server/tools)
- [Modelos e preços do GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)

Referências de interface consultadas em 13/12/2026. **Validação manual antes do workshop:** o instrutor deve testar controles de ferramentas, login no MCP, permissões, logs e métricas disponíveis no ambiente dos participantes. A documentação não substitui esse teste em cada versão usada.

## Dicas

- Confira as chamadas no chat e os logs. O painel Saída pode não mostrar todas as métricas
- Diferencie ferramentas disponíveis, carregadas e usadas
- Use as ferramentas de busca/leitura disponíveis; os nomes e a quantidade variam conforme o servidor
- Não habilite ferramentas de escrita nem remova contexto necessário apenas para produzir uma diferença de custo
