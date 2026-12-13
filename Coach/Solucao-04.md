# Desafio 04 - Configuração da sessão (ferramentas + cache) - Guia do instrutor

[< Solução anterior](./Solucao-03.md) - **[Início](./README.md)** - [Próxima solução >](./Solucao-05.md)

## Notas e orientações

Este desafio investiga contexto de ferramentas e reutilização de cache. Use o [prompt e as duas comparações do aluno](../Student/Desafio-04.md) no VS Code, com mesmo commit TypeScript, modelo, contexto inicial e critérios. Não confunda disponibilidade de ferramentas com definições completas enviadas em todas as chamadas.

### Conceitos principais a explicar

**Sobrecarga das ferramentas MCP:**
- Definições e resultados podem ocupar contexto; descoberta/carregamento dependem do cliente e harness
- Verifique ferramentas carregadas e invocadas no chat e nos Agent Debug Logs
- Registre a quantidade realmente oferecida pelo servidor; não fixe um padrão
- Preserve busca/leitura necessárias, com os nomes disponíveis no ambiente
- Remova apenas ferramentas opcionais não usadas; qualidade e permissões têm prioridade

**Invalidação do cache:**
- Cache depende de provedor e modelo; o exercício não pressupõe Claude ou CLI
- Uma mudança no início do prefixo pode reduzir reutilização; confira a primeira divergência entre solicitações
- Compare uma única alteração controlada, como ferramenta opcional ou instrução local de teste
- Mantenha o modelo constante; configuração estável não garante economia
- Créditos ou latência isolados não demonstram invalidação

**Observação importante sobre a documentação:**
A documentação atual do [Cache Explorer](https://code.visualstudio.com/docs/agents/agent-troubleshooting/cache-explorer) permite inspecionar divergências e cache reportado, mas não prova processamento ou faturamento do provedor. Sem cache exposto, marque a hipótese como **não verificável/validação manual**. Não aplique regras de um provedor a todos os modelos.

### O cenário

Os alunos usam o GitHub Copilot no VS Code para fazer uma varredura somente leitura de `microsoft/TypeScript` no mesmo commit:
- Encontrar todos os arquivos `package.json`
- Encontrar todos os arquivos `tsconfig.json`
- Ler o package.json principal para identificar dependências
- Gerar um relatório formatado

Registre quantas chamadas realmente ocorreram. Na comparação de cache, mantenha a mesma sequência de duas solicitações do aluno e o mesmo ponto de mudança.

### Tempo esperado

60 minutos:
- 15 minutos: conclusão da varredura inicial com todas as ferramentas e registro da linha de base
- 10 minutos: identificação de ferramentas não utilizadas pelo painel Output do VS Code
- 15 minutos: desabilitação das ferramentas não utilizadas, repetição da varredura e medição da economia
- 15 minutos: comparação entre sessões organizadas e desorganizadas
- 5 minutos: documentação das descobertas

### Registro de medições

**Economia na sobrecarga das ferramentas:**
- Linha de base: ferramentas realmente habilitadas, chamadas, uso e fonte
- Otimizado: lista reduzida, mesmas condições e qualidade do relatório
- Diferença: calcule somente com medidas disponíveis e comparáveis
- Não há economia esperada ou conversão fixa de tokens para créditos validada nesta revisão

A economia real varia conforme:
- O modelo selecionado e suas tarifas vigentes
- O número de ferramentas inicialmente habilitadas
- A complexidade dos schemas das ferramentas
- O número de etapas executadas pelo agente

**Impacto da invalidação do cache:**
- Sessão organizada: mesma configuração nas duas solicitações
- Sessão desorganizada: uma mudança entre as solicitações, com configuração inicial idêntica
- Registre cache reportado, primeira divergência, duração, uso disponível e qualidade; não há percentual esperado

A diferença pode ser pequena, inexistente ou não verificável. Registre isso sem forçar uma conclusão.

### Obstáculos comuns

**Os alunos não conseguem encontrar a configuração de ferramentas MCP:**
- No VS Code, abra `Chat: Open Customizations` > **Tools** e marque/desmarque grupos ou ferramentas individuais editáveis
- Para o servidor inteiro, use **MCP Servers** > `...` > **Disable** e volte a habilitar pelo controle disponível no painel
- **Stop** não equivale a desabilitar; as seleções podem afetar outras sessões no mesmo host/harness
- Para Local, confira o seletor de ferramentas do campo de chat; valide os controles na versão dos parceiros e restaure a configuração ao terminar

**Os alunos não veem as invocações de ferramentas:**
- Painel Output do VS Code: View → Output → selecione "GitHub Copilot" no menu suspenso
- Expanda as chamadas no chat ou use os Agent Debug Logs disponíveis; formato e conteúdo do painel Saída variam
- Se nenhuma ferramenta aparecer, talvez o servidor MCP do GitHub não esteja configurado
- Forneça uma saída de exemplo para que saibam o que procurar

**Os alunos não conseguem medir os créditos com precisão:**
- Use a regra de medição do Desafio 00; não presuma suporte a comandos da CLI no VS Code
- O painel de uso do GitHub Copilot mostra o gasto acumulado (pode haver atraso)
- Incentive os alunos a registrar: nome da tarefa, data e hora, créditos utilizados
- Foque nas diferenças relativas (antes/depois), não nos números absolutos

**Os efeitos da invalidação do cache são sutis:**
- Tarefas curtas podem não mostrar diferenças acentuadas
- Compare uma mudança por rodada; não altere instruções compartilhadas para produzir picos artificiais
- Sem dados de cache, descreva apenas a variação observada e marque atribuição ao cache como não verificável
- O objetivo de aprendizagem é reconhecer o padrão, não atingir números específicos

### Dicas para compartilhar

**Se os alunos tiverem dificuldade em identificar ferramentas não utilizadas:**
- "Procure ferramentas que nunca aparecem no painel Output durante sua varredura"
- "Pergunte a si mesmo: criei alguma issue? Pesquisei usuários? Se não, você não precisa dessas ferramentas"
- "Para uma varredura de repositório somente leitura, você só precisa de ferramentas de busca e leitura"

**Se os alunos não conseguirem ver os efeitos da invalidação do cache:**
- "Confira se Summary expõe cache; se não, registre a limitação"
- "Inspecione a primeira divergência em solicitações consecutivas da mesma sessão"
- "Não exija que a sessão desorganizada custe mais"

**Se os alunos questionarem por que isso importa:**
- "Em produção, os desenvolvedores realizam centenas de interações com o Copilot por dia"
- "Pequena sobrecarga por requisição × centenas de requisições = custo mensal significativo"
- "Uma boa higiene de sessões é como uma boa higiene do Git — evita desperdício acumulado"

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

**Por que ocorre a invalidação do cache:**

Provedores que suportam prompt caching podem reutilizar um prefixo inalterado. Comportamento, métricas e tarifas variam por modelo/provedor.

Mudanças podem reduzir o prefixo reutilizável, não necessariamente invalidar tudo. Investigue:
- Alteração de definições de ferramentas e a primeira divergência exposta
- Alteração de instruções, mantendo a tarefa constante
- Comparações com o mesmo modelo; troca de modelo é outro experimento e não isola cache

Referência: [Cache Explorer do VS Code](https://code.visualstudio.com/docs/agents/agent-troubleshooting/cache-explorer), consultada em 13/12/2026.

### Validação dos critérios de sucesso

Os alunos concluem com sucesso quando conseguem mostrar:

1. ✅ **Documentação da auditoria de ferramentas:**
   - Captura de tela ou saída de texto mostrando as ferramentas habilitadas antes da otimização
   - Evidência de quais ferramentas foram realmente invocadas (painel Output do VS Code)
   - Captura de tela mostrando a lista reduzida de ferramentas após a otimização

2. ✅ **Comparação de uso e qualidade:**
   - Gasto de créditos na varredura da linha de base (todas as ferramentas habilitadas)
   - Gasto de créditos na varredura otimizada (ferramentas não utilizadas desabilitadas)
   - Diferença calculada quando houver dados, incluindo ausência de economia

3. ✅ **Observação da invalidação do cache:**
   - Gasto de créditos na sessão organizada
   - Gasto de créditos na sessão desorganizada
   - Descrição das alterações realizadas no meio da sessão
   - Evidências de cache reportado ou declaração de comportamento não verificável, sem exigir custo maior

4. ✅ **Explicação do aprendizado:**
   - Distingue disponibilidade, carregamento e invocação de ferramentas
   - Explica possíveis mudanças de prefixo sem prometer invalidação universal
   - Prioriza qualidade e contexto necessário sobre uma métrica isolada de cache

### Desafios adicionais

Para equipes que terminarem cedo:

**Auditoria avançada de ferramentas:**
- Configure 3–4 servidores MCP diferentes (GitHub, sistema de arquivos, HTTP, banco de dados)
- Conclua uma tarefa usando apenas um servidor
- Meça a sobrecarga de todos os servidores adicionais não utilizados

**Comparação de modelos:**
- Conclua a varredura com modelos de maior/menor tarifa disponíveis e configurações distintas
- Registre que isso muda dois fatores: não use o resultado para isolar o efeito de ferramentas ou cache

**Teste de sessão longa:**
- Use o Copilot CLI por mais de 30 minutos em tarefas variadas
- Observe a compactação reportada pelo cliente; não transplante o limiar do CLI para o VS Code
- Meça se alterações frequentes de configuração acionam mais compactações

### Recursos adicionais para os alunos

Compartilhe depois que concluírem o desafio:

- [Gerenciamento de contexto no Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/context-management)
- [Especificação de ferramentas MCP](https://modelcontextprotocol.io/specification/latest/server/tools)
- [Ferramentas no VS Code](https://code.visualstudio.com/docs/agents/run/tools)
- Registre durante a preparação as versões e comportamentos que ainda exigem validação manual no evento
