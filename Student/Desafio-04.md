# Desafio 04 - Configuração da sessão (ferramentas + cache)

[< Desafio anterior](./Desafio-03.md) - **[Início](../README.md)** - [Próximo desafio >](./Desafio-05.md)

## Introdução

Ferramentas MCP podem adicionar contexto por meio de descrições, schemas, chamadas e resultados. Porém, não presuma que todas as definições completas sejam enviadas em cada solicitação: descoberta e carregamento de ferramentas/skills dependem do cliente e do harness. Inspecione o contexto realmente enviado.

Alterar a configuração pode reduzir a reutilização de um prefixo em cache. Isso depende do provedor e do modelo; um pico de créditos ou latência, sozinho, não prova invalidação do cache.

Neste desafio, você medirá o custo real da proliferação de ferramentas e observará como a higiene da sessão afeta seu gasto de créditos.

## Descrição

Este desafio tem duas partes: comparar ferramentas disponíveis e investigar reutilização de cache. Use a [regra de medição do Desafio 00](./Desafio-00.md#regra-de-medição-para-todo-o-workshop), com modelo, versão, sessão, fonte e uso reais.

### Preparação comum

Use o mesmo commit público de `microsoft/TypeScript`, o mesmo modelo, esforço, permissões e prompt. Registre o SHA consultado. Comece cada condição em uma conversa nova; não altere arquivos no repositório analisado.

Prompt pronto para usar (substitua `[SHA]` pelo mesmo commit em todas as execuções):

```text
Analise o repositório público microsoft/TypeScript no commit [SHA], somente leitura.
Use as ferramentas de busca/leitura do GitHub disponíveis nesta sessão.
Localize todos os arquivos package.json e tsconfig.json rastreados nesse commit.
Leia o package.json da raiz e liste suas dependências e devDependencies.
Produza um relatório conciso com os caminhos encontrados, as dependências da raiz
e links de evidência fixados no commit. Informe limites de busca/paginação e
qualquer resultado que você não conseguiu verificar; não invente completude.
Não crie issues, não altere arquivos e não faça commit.
```

O acesso de busca/leitura e as limitações do servidor devem ser iguais em todas as condições. Revise as chamadas e os caminhos retornados, não apenas a plausibilidade do relatório.

### Parte 1: Meça a sobrecarga das ferramentas MCP e skills

**Objetivo:** avaliar se reduzir ferramentas desnecessárias melhora custo, relevância e clareza da sessão sem prejudicar a mesma análise.

1. Se necessário, configure o servidor MCP do GitHub autorizado pelo instrutor e revise permissões. Registre todas as ferramentas disponíveis e execute o prompt com a configuração inicial.
2. Expanda as chamadas no chat ou consulte Agent Debug Logs para identificar quais ferramentas/skills foram realmente usadas.
3. Desabilite apenas as opcionais não utilizadas, mantendo busca/leitura necessárias. Repita o prompt em conversa nova e registre uso, chamadas, qualidade e limites do relatório.
4. Restaure sua configuração pessoal ao concluir; alterações de ferramentas podem afetar outras sessões no mesmo host.

**Interface atual do VS Code:** selecione a sessão/harness Copilot e abra `Chat: Open Customizations` pela Paleta de Comandos. Na aba **Tools**, marque/desmarque grupos editáveis ou expanda-os para controlar ferramentas individuais. Para o servidor inteiro, use **MCP Servers** e seu menu `...` > **Disable**; para voltar, habilite-o pelo controle disponível no mesmo painel. **Stop** encerra a execução, mas não garante que o servidor deixe de ser oferecido.

Os controles variam por versão/harness. No harness Local, use o seletor de ferramentas do campo do chat quando oferecido. Para skills, confira sua origem nas personalizações; se não houver controle individual, mantenha-as iguais nas duas execuções e registre essa limitação. Não desinstale extensões ou apague arquivos compartilhados para simular a comparação.

### Parte 2: Observe a invalidação do cache

**Objetivo:** distinguir configuração estável, mudanças de contexto e evidências de reutilização de cache, sem atribuir toda diferença de custo ao cache.

Conclua a análise do repositório mais duas vezes. Para criar um ponto comparável de mudança, envie a mesma sequência em ambas: primeiro peça para localizar os caminhos sem gerar o relatório final; depois envie o prompt completo acima. Use duas conversas novas com as mesmas ferramentas iniciais.

**Sessão limpa:** configure uma vez e execute as duas solicitações sem mudanças.

**Sessão desorganizada:** entre as duas solicitações, altere **uma** condição controlada — por exemplo, desabilite uma ferramenta opcional não usada. Alternativamente, edite uma instrução local de teste ou o esforço disponível, registrando a mudança. Não mude o modelo, o commit, o objetivo ou os critérios; depois restaure a configuração.

Registre uso e duração de ambas as solicitações. Quando a **Summary** informar cache, abra **Cache Explorer** e compare solicitações consecutivas **da mesma sessão**, identificando a primeira divergência. Compare também a qualidade.

| Condição | Ferramentas antes/depois | Uso real e fonte | Custo disponível | Cache informado | Duração | Qualidade/limites |
|---|---|---|---|---|---|---|
| Inicial (Parte 1) | | | | | | |
| Reduzida (Parte 1) | | | | | | |
| Limpa (Parte 2) | | | | | | |
| Desorganizada (Parte 2) | | | | | | |

**Documentação atual:** o Cache Explorer identifica divergências e métricas reportadas, mas não prova como o provedor faturou/processou a solicitação. Não use regras de um provedor como garantia universal do Copilot.

**Validação manual:** se o modelo/cliente não expuser cache ou detalhes da solicitação, registre "cache não verificável". Preserve a comparação de configuração, custo disponível, duração e qualidade, mas não conclua que houve invalidação. Ausência de diferença também é um resultado válido.

## Critérios de sucesso

Para concluir este desafio com sucesso, você deve ser capaz de:

- Mostrar quais ferramentas MCP estavam habilitadas no início
- Concluir a análise do repositório TypeScript e gerar um relatório com caminhos de arquivos e dependências
- Identificar quais ferramentas foram realmente invocadas pelo chat ou pelos logs disponíveis
- Comparar créditos/uso disponível ao desabilitar ferramentas não utilizadas na mesma tarefa, sem exigir economia
- Mostrar os custos comparativos de créditos entre as abordagens de sessão limpa e sessão desorganizada
- Distinguir evidências de menor reutilização de cache de hipóteses ou comportamento não verificável
- Documentar suas descobertas: quantidade de ferramentas antes/depois, créditos antes/depois e diferença de créditos entre sessões limpas/desorganizadas

## Recursos de aprendizagem

- [Gerenciar ferramentas no VS Code](https://code.visualstudio.com/docs/agents/run/tools)
- [Adicionar e gerenciar servidores MCP no VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers)
- [Especificação de ferramentas MCP](https://modelcontextprotocol.io/specification/latest/server/tools)
- [Cache Explorer no VS Code](https://code.visualstudio.com/docs/agents/agent-troubleshooting/cache-explorer)
- [Modelos e preços do GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)

Referências de interface e cache consultadas em 13/12/2026; confirme disponibilidade nas versões utilizadas pelos parceiros.

## Dicas

- Revise chamadas no chat e logs disponíveis; não presuma que o painel Saída contenha todas as métricas
- Confira as definições realmente carregadas; ferramentas disponíveis e ferramentas invocadas são coisas diferentes
- Mudanças no início de um prefixo podem reduzir sua reutilização, conforme o provedor; um pico de custo não é prova
- O servidor MCP do GitHub normalmente inclui ferramentas como: search_code, get_file_contents, create_issue, search_users, list_pull_requests
- Use as ferramentas de busca/leitura efetivamente oferecidas; nomes e quantidade variam com o servidor
