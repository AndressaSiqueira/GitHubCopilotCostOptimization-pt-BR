# Desafio 04 - Configuração da sessão (ferramentas) - Guia do instrutor

[< Solução anterior](./Solucao-03.md) - **[Início](./README.md)** - [Próxima solução >](./Solucao-05.md)

## Notas e orientações

Conduza o desafio como uma comparação simples: **executar a tarefa → anotar o resultado → desabilitar os MCPs desnecessários → repetir a tarefa → comparar**. Não exija economia nem confunda disponibilidade de ferramentas com definições completas enviadas em todas as chamadas.

Use o [prompt único do aluno](../Student/Desafio-04.md#passo-1-execute-a-tarefa), sem reformulá-lo entre execuções. Preserve modelo, esforço, contexto inicial, permissões e critérios. A mudança principal é na seleção de **servidores MCP**, não em instruções ou modelos.

### Conceitos principais a explicar

**Sobrecarga das ferramentas MCP:**
- Definições e resultados podem ocupar contexto; descoberta/carregamento dependem do cliente e harness
- Verifique ferramentas carregadas e invocadas no chat e nos Agent Debug Logs
- Registre os servidores habilitados antes e depois e as ferramentas realmente usadas
- Preserve o MCP do GitHub e suas ferramentas de consulta/leitura
- Desabilite apenas servidores opcionais não usados e desnecessários à tarefa; qualidade e permissões têm prioridade

### O cenário

Os alunos usam o GitHub Copilot no VS Code para consultar o repositório público `microsoft/TypeScript`, sem alterá-lo. A tarefa é obter descrição, branch padrão e URL, ler o `package.json` da raiz e listar scripts e devDependencies, com um link fixado no commit consultado.

1. **Execute:** em uma conversa nova, envie o prompt com os MCPs já habilitados.
2. **Anote:** guarde a resposta e preencha a linha **Antes** da tabela do aluno.
3. **Desabilite:** identifique os servidores que não foram usados nem são necessários e desabilite-os, mantendo o GitHub.
4. **Repita:** abra outra conversa nova e envie exatamente o mesmo prompt.
5. **Compare:** preencha a linha **Depois** e confira qualidade, chamadas, tempo e consumo disponível. Restaure a configuração pessoal ao terminar.

Confira os campos retornados e a chamada real ao MCP; uma resposta de memória não verifica a conexão. Se o commit consultado mudar entre execuções, registre a limitação e não atribua diferenças de conteúdo à seleção de MCPs.

### Validação manual antes do evento

- Teste o prompt no MCP autorizado dos parceiros: autenticação, metadados e leitura do arquivo da raiz. O pacote do workshop não configura o servidor automaticamente.
- Confira como desabilitar servidores opcionais sem remover o GitHub. Se houver apenas o GitHub ou controles bloqueados, prepare uma comparação ao vivo autorizada e documente a limitação; não adicione integrações desnecessárias para criar diferença.
- Confirme o alcance das seleções no host local/Codespaces e como restaurá-las. Não edite configurações compartilhadas nem habilite ferramentas de escrita para o teste.
- Comece pelas chamadas expandidas no chat. Se usar logs para complementar a medição, habilite a captura antes da primeira execução. Os [Agent Debug Logs](https://code.visualstudio.com/docs/agents/agent-troubleshooting/chat-debug-view) estão em Preview: a documentação distingue `chat.agentHost.agentDebugLog.enabled` (Agent Host) e `github.copilot.chat.agentDebugLog.fileLogging.enabled` (Local).
- Confirme quais métricas Summary expõe para o modelo escolhido. Sem uma métrica, registre **"Not visible"** e compare as chamadas e a qualidade observadas.
- Registre versão, mecanismo da sessão e limitações. Os caminhos abaixo foram conferidos na documentação, não testados em todas as instalações dos participantes.

### Tempo esperado

45 minutos:
- 15 minutos: execução da tarefa e registro do resultado inicial
- 10 minutos: identificação e desabilitação dos MCPs desnecessários
- 15 minutos: repetição do mesmo prompt e comparação das medidas
- 5 minutos: documentação das descobertas

### Registro de medições

**Comparação de ferramentas:**
- Antes: lista de servidores habilitados, ferramentas invocadas e número de chamadas
- Depois: mesmo prompt em uma conversa nova, com os servidores opcionais desabilitados e o restante igual
- Por execução: duração, tokens de entrada/saída e créditos/custo quando expostos, fonte, exatidão/completude e etapas extras/erros/tentativas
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

**Os alunos não conseguem desabilitar os MCPs:**
- Selecione a sessão correta; pela Paleta de Comandos, execute **Chat: Open Customizations**. A alternativa é **Open Customizations** no título do Chat. Não dependa da posição de um ícone
- Para o servidor inteiro, use **MCP Servers**, seu controle de habilitação ou as ações **Enable/Disable**. Alternativa: **MCP: List Servers**, selecione o servidor e uma ação oferecida
- **Stop Server** não equivale a desabilitar; o servidor pode iniciar novamente. Confira o alcance da ação: seleções podem afetar outras sessões no mesmo host/harness
- Nomes e posições variam por versão; valide controles ausentes manualmente, sem inventar passos nem remover extensões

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

**Se os alunos tiverem dificuldade em identificar MCPs desnecessários:**
- "Quais servidores apareceram nas chamadas dessa tarefa?"
- "Precisamos de banco de dados ou de outra integração para ler um repositório no GitHub?"
- "Mantenha o GitHub e desabilite apenas os outros servidores que não são necessários"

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
   - Captura de tela ou saída de texto mostrando os MCPs habilitados antes da mudança
   - Evidência das chamadas reais no chat ou nos logs, distinguindo ferramentas disponíveis, carregadas e invocadas
   - Registro dos MCPs desabilitados e da configuração usada na segunda execução

2. ✅ **Comparação de uso e qualidade:**
   - Mesmo prompt em duas conversas novas, mudando apenas os MCPs opcionais habilitados
   - Duração, tokens/créditos e fonte quando disponíveis, chamadas, exatidão/completude e etapas extras/erros/tentativas
   - Metadados, scripts e devDependencies conferidos, link fixado no commit e limitações explícitas
   - Diferença calculada quando houver dados equivalentes, incluindo ausência de economia; **"Not visible"** nos campos indisponíveis

3. ✅ **Explicação do aprendizado:**
   - Distingue disponibilidade, carregamento e invocação de ferramentas
   - Explica como limitar ferramentas desnecessárias pode simplificar a sessão e mudar o caminho da execução
   - Explica por que menos ferramentas não garante menos tokens
   - Explica a variabilidade entre execuções, distinguindo métricas e hipóteses, sem prometer economia universal
   - Prioriza qualidade e contexto necessário sobre uma métrica isolada de uso

### Desafios adicionais

Para equipes que terminarem cedo:

**Seleção de ferramentas dentro do GitHub:**
- Se o ambiente permitir, compare o GitHub com todas as suas ferramentas e com apenas as de consulta/leitura necessárias à tarefa
- Mantenha os outros servidores desabilitados, o mesmo prompt e o mesmo modelo
- Registre chamadas, qualidade e métricas disponíveis; não presuma economia
- Restaure a configuração pessoal ao terminar

### Recursos adicionais para os alunos

Compartilhe depois que concluírem o desafio:

- [Gerenciamento de contexto no Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/context-management)
- [Especificação de ferramentas MCP](https://modelcontextprotocol.io/specification/latest/server/tools)
- [Ferramentas no VS Code](https://code.visualstudio.com/docs/agents/run/tools)
- [Gerenciar e solucionar problemas de servidores MCP](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers)
- [Agent Debug Logs](https://code.visualstudio.com/docs/agents/agent-troubleshooting/chat-debug-view)
- Registre durante a preparação as versões e comportamentos que ainda exigem validação manual no evento
