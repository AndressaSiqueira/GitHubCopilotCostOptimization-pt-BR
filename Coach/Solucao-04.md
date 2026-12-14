# Desafio 04 - Configuração da sessão (ferramentas) - Guia do instrutor

[< Solução anterior](./Solucao-03.md) - **[Início](./README.md)** - [Próxima solução >](./Solucao-05.md)

## Notas e orientações

Este desafio investiga como as ferramentas disponíveis podem mudar a execução e o uso de recursos. Compare a configuração inicial com uma seleção reduzida, mantendo a mesma tarefa. Não exija economia nem confunda disponibilidade de ferramentas com definições completas enviadas em todas as chamadas.

Use os [dois prompts do aluno](../Student/Desafio-04.md#preparação), sempre na mesma ordem e sem reformulá-los entre condições. O primeiro consulta metadados; o segundo mantém o inventário de arquivos e dependências. Preserve modelo, esforço, contexto inicial, permissões e critérios.

### Conceitos principais a explicar

**Sobrecarga das ferramentas MCP:**
- Definições e resultados podem ocupar contexto; descoberta/carregamento dependem do cliente e harness
- Verifique ferramentas carregadas e invocadas no chat e nos Agent Debug Logs
- Registre a quantidade realmente oferecida pelo servidor; não fixe um padrão
- Preserve busca/leitura necessárias, com os nomes disponíveis no ambiente
- Remova apenas ferramentas opcionais não usadas; qualidade e permissões têm prioridade

### O cenário

Os alunos usam o GitHub Copilot no VS Code, sem alterar o repositório público `microsoft/TypeScript`:

1. **Prompt 1:** obter descrição, branch padrão e URL pelo MCP. Conferir os três campos e a chamada real ao servidor; uma resposta de memória não verifica a conexão.
2. **Prompt 2:** no SHA fornecido pelo instrutor, listar os caminhos de todos os `package.json` e `tsconfig.json`, ler dependências/devDependencies da raiz e gerar um relatório com links e limites de busca/paginação.

O primeiro prompt é pronto para colar. No segundo, forneça o mesmo SHA completo a todos antes do exercício; os participantes o substituem uma vez e preservam o texto. Os metadados do repositório podem mudar independentemente do commit: registre data/hora e confira o resultado ao executar.

**Comparação de ferramentas:** duas conversas novas, uma com configuração inicial e outra reduzida. Em cada conversa, execute Prompt 1 → registre → Prompt 2 → registre. Reduza apenas ferramentas não necessárias e mantenha skills constantes.

Registre cada solicitação e quantas chamadas ela gerou. Compare os pedidos equivalentes nas duas configurações, sem alterar a seleção de ferramentas entre os dois prompts da mesma conversa.

### Validação manual antes do evento

- Teste os dois prompts no MCP autorizado dos parceiros: autenticação, metadados, acesso ao SHA, inventário, paginação e leitura das dependências. O pacote do workshop não configura o servidor automaticamente.
- Confira como reduzir ferramentas sem remover as de consulta/leitura. Se houver apenas ferramentas essenciais ou controles bloqueados, prepare uma comparação ao vivo autorizada e documente a limitação; não adicione integrações desnecessárias para criar diferença.
- Confirme o alcance das seleções no host local/Codespaces e como restaurá-las. Não edite configurações compartilhadas nem habilite ferramentas de escrita para o teste.
- Habilite a captura compatível com a sessão antes de executar. Os [Agent Debug Logs](https://code.visualstudio.com/docs/agents/agent-troubleshooting/chat-debug-view) estão em Preview: a documentação distingue `chat.agentHost.agentDebugLog.enabled` (Agent Host) e `github.copilot.chat.agentDebugLog.fileLogging.enabled` (Local).
- Confirme quais métricas Summary expõe para o modelo escolhido. Sem uma métrica, registre **"Not visible"** e compare as chamadas e a qualidade observadas.
- Registre versão, mecanismo da sessão e limitações. Os caminhos abaixo foram conferidos na documentação, não testados em todas as instalações dos participantes.

### Tempo esperado

45 minutos:
- 15 minutos: consulta e inventário com a configuração inicial e registro da linha de base
- 10 minutos: identificação de ferramentas usadas/não utilizadas nas chamadas do chat e nos logs
- 15 minutos: redução de ferramentas, repetição dos mesmos prompts e comparação das medidas
- 5 minutos: documentação das descobertas

### Registro de medições

**Comparação de ferramentas:**
- Linha de base: lista/quantidade habilitada, ferramentas invocadas e número de chamadas
- Reduzida: mesmos prompts na mesma ordem, com menos ferramentas opcionais e o restante igual
- Por prompt: duração, tokens de entrada/saída e créditos/custo quando expostos, fonte, exatidão/completude e etapas extras/erros/tentativas
- Use o mesmo método para tempo e inclua esperas por aprovações se usar cronômetro
- Diferença: calcule somente com medidas disponíveis, atribuíveis e comparáveis. Sem métrica, use **"Not visible"**, não zero nem valores estimados pelo tamanho do texto
- Não há economia esperada nem conversão fixa de tokens para créditos

Os resultados podem variar conforme:
- O modelo selecionado e suas tarifas vigentes
- O número de ferramentas inicialmente habilitadas
- A complexidade dos schemas das ferramentas
- O número de etapas executadas pelo agente
- Rede, aprovações, respostas das ferramentas e histórico

Menos ferramentas habilitadas não implica menos tokens. Descoberta sob demanda pode limitar o que chega ao modelo, e uma seleção diferente pode exigir mais buscas ou tentativas. Não interprete diferenças de custo se as respostas deixarem de cumprir os mesmos critérios.

A diferença pode ser pequena, inexistente ou não verificável. Registre isso sem forçar uma conclusão.

### Obstáculos comuns

**Os alunos não conseguem encontrar a configuração de ferramentas MCP:**
- Selecione a sessão correta; pela Paleta de Comandos, execute **Chat: Open Customizations**. A alternativa é **Open Customizations** no título do Chat. Não dependa da posição de um ícone
- Em **Tools**, marque/desmarque grupos ou ferramentas individuais editáveis. Para MCP nativo sem controle individual nessa aba, consulte a [propriedade `tools`](https://code.visualstudio.com/docs/agents/reference/mcp-configuration#_portable-configuration) e use apenas a configuração pessoal de teste validada pelo instrutor
- Para o servidor inteiro, use **MCP Servers**, seu controle de habilitação ou as ações **Enable/Disable**. Alternativa: **MCP: List Servers**, selecione o servidor e uma ação oferecida
- **Stop Server** não equivale a desabilitar; o servidor pode iniciar novamente. Confira o alcance da ação: seleções podem afetar outras sessões no mesmo host/harness
- No Local, a documentação também mostra **Configure Tools** no campo do chat. Nomes e posições variam por versão; valide controles ausentes manualmente, sem inventar passos nem remover extensões

**Os alunos não veem as invocações de ferramentas:**
- Expanda as chamadas no chat para conferir nome, argumentos e resultado
- Execute **Developer: Open Agent Debug Logs** pela Paleta de Comandos ou use **Show Agent Debug Logs** no menu do Chat. Em **Logs**, procure chamadas e erros; abra **Summary** pela descrição da sessão no breadcrumb
- A captura precisa estar habilitada antes da execução; não presuma que o painel Saída contenha tokens ou todas as chamadas
- Se não houver chamada MCP, confira servidor habilitado, autenticação e disponibilidade na sessão. Se necessário, use **Developer: Show Chat Debug View** para conferir as definições oferecidas, conforme a documentação
- Registre a falha em vez de aceitar uma resposta plausível como prova de uso do servidor. Não exponha credenciais ou logs sensíveis ao compartilhar evidências

**Os alunos não conseguem medir os créditos com precisão:**
- Use a regra de medição do Desafio 00; não presuma suporte a comandos da CLI no VS Code
- O painel de uso do GitHub Copilot mostra o gasto acumulado (pode haver atraso)
- Incentive os alunos a registrar: nome da tarefa, data/hora, fonte e créditos disponíveis
- Sem atribuição por execução, escreva **"Not visible"**. Não apresente o delta do painel agregado como custo exato se ele incluir outras sessões

### Dicas para compartilhar

**Se os alunos tiverem dificuldade em identificar ferramentas não utilizadas:**
- "Procure ferramentas que não aparecem nas chamadas do chat ou nos logs desta análise"
- "Pergunte a si mesmo: criei alguma issue? Pesquisei usuários? Se não, você não precisa dessas ferramentas"
- "Preserve consulta de repositórios e busca/leitura de arquivos; os nomes variam conforme o servidor"

**Se os alunos questionarem por que isso importa:**
- "Em produção, os desenvolvedores realizam centenas de interações com o Copilot por dia"
- "Uma ferramenta disponível pode mudar as ações escolhidas, mesmo que a resposta final pareça igual"
- "Selecione capacidades relevantes e meça o resultado; limitar ferramentas não garante economia"

### Aprofundamento técnico (se solicitado)

**Como as ferramentas MCP adicionam sobrecarga:**

Segundo a especificação do Model Context Protocol, cada ferramenta inclui:
```json
{
  "name": "get_weather",
  "description": "Obtenha informações meteorológicas atuais para uma localização",
  "inputSchema": {
    "type": "object",
    "properties": {
      "location": {
        "type": "string",
        "description": "Nome da cidade ou código postal"
      }
    },
    "required": ["location"]
  }
}
```

Esse schema descreve uma ferramenta MCP, mas sua presença completa em cada solicitação depende do cliente. Quando carregado, informa:
- Quais ferramentas estão disponíveis
- O que cada ferramenta faz
- Como chamá-las corretamente

Não atribua contagem de tokens a esse exemplo sem uma medição real da solicitação.

### Validação dos critérios de sucesso

Os alunos concluem com sucesso quando conseguem mostrar:

1. ✅ **Documentação da auditoria de ferramentas:**
   - Captura de tela ou saída de texto mostrando as ferramentas habilitadas antes da otimização
   - Evidência das chamadas reais no chat ou nos logs, distinguindo ferramentas disponíveis, carregadas e invocadas
   - Captura de tela mostrando a lista reduzida de ferramentas após a otimização

2. ✅ **Comparação de uso e qualidade:**
   - Mesmos dois prompts na mesma ordem, com ferramentas iniciais e reduzidas, preservando as necessárias
   - Duração, tokens/créditos e fonte quando disponíveis, chamadas, exatidão/completude e etapas extras/erros/tentativas
   - Metadados verificados e inventário com dependências, links no SHA e limitações explícitas
   - Diferença calculada quando houver dados equivalentes, incluindo ausência de economia; **"Not visible"** nos campos indisponíveis

3. ✅ **Explicação do aprendizado:**
   - Distingue disponibilidade, carregamento e invocação de ferramentas
   - Explica como limitar ferramentas desnecessárias pode simplificar a sessão e mudar o caminho da execução
   - Explica por que menos ferramentas não garante menos tokens
   - Explica a variabilidade entre execuções, distinguindo métricas e hipóteses, sem prometer economia universal
   - Prioriza qualidade e contexto necessário sobre uma métrica isolada de uso

### Desafios adicionais

Para equipes que terminarem cedo:

**Auditoria avançada de ferramentas:**
- Se houver outros servidores MCP já autorizados e habilitados, registre quais não são necessários para a tarefa
- Conclua uma tarefa usando apenas um servidor
- Compare com os servidores opcionais desabilitados, mantendo prompts e modelo iguais
- Registre chamadas, qualidade e métricas disponíveis; não presuma sobrecarga dos servidores não usados
- Restaure a configuração pessoal ao terminar

### Recursos adicionais para os alunos

Compartilhe depois que concluírem o desafio:

- [Gerenciamento de contexto no Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/context-management)
- [Especificação de ferramentas MCP](https://modelcontextprotocol.io/specification/latest/server/tools)
- [Ferramentas no VS Code](https://code.visualstudio.com/docs/agents/run/tools)
- [Gerenciar e solucionar problemas de servidores MCP](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers)
- [Agent Debug Logs](https://code.visualstudio.com/docs/agents/agent-troubleshooting/chat-debug-view)
- Registre durante a preparação as versões e comportamentos que ainda exigem validação manual no evento
