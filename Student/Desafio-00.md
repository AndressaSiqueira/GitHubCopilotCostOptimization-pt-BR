# Desafio 00 - Pré-requisitos e linha de base

**[Início](../README.md)** - [Próximo desafio >](./Desafio-01.md)

## Introdução

Antes de começar, prepare o ambiente e confira quais dados de uso do GitHub Copilot você consegue consultar. Neste desafio, você fará a primeira medição: o registro do "antes", também chamado de **linha de base**, que servirá de referência ao longo do workshop.

Você vai conferir como sua conta é cobrada, localizar as métricas disponíveis no VS Code e realizar uma tarefa de programação para registrar o uso inicial. Créditos de IA e solicitações premium de planos antigos são unidades diferentes; não compare uma com a outra.

## Descrição

Os projetos iniciais estão na [pasta de recursos do estudante](./Resources/). Eles trazem, de propósito, configurações pouco otimizadas do Copilot para você ajustar nos próximos desafios. Use esses arquivos tanto no Codespaces quanto no editor local, sem começar pelas soluções da pasta `Coach`.

Prepare o ambiente:

1. Obtenha os recursos iniciais conforme seu ambiente:
   - **IDE local:** clone o [repositório do workshop](https://github.com/AndressaSiqueira/GitHubCopilotCostOptimization-pt-BR) ou use **Code > Download ZIP** e extraia o conteúdo. Os projetos estão em `Student/Resources`
   - **Codespaces:** use os recursos da cópia do repositório disponível no ambiente; não é necessário baixá-los novamente
   - **Pacote do instrutor:** se o instrutor fornecer `Resources.zip`, extraia-o e confira se as subpastas `.github` dos projetos foram incluídas
2. Abra o Visual Studio Code e instale ou atualize a extensão GitHub Copilot para a versão mais recente
3. Consulte as configurações de cobrança da sua conta e confira se a assinatura usa cobrança baseada em uso (UBB)
4. Confira quais dados de uso aparecem no VS Code:
   - Abra o painel Saída (Exibir > Saída; View > Output na interface em inglês)
   - Selecione "GitHub Copilot Chat" na lista suspensa
   - Anote quais métricas aparecem. O painel Saída pode não mostrar tokens ou créditos por interação
   - Se sua versão permitir, habilite os Agent Debug Logs antes de executar a tarefa. Abra `Developer: Open Agent Debug Logs` e consulte **Summary** para ver tokens e chamadas. A documentação nos recursos de aprendizagem explica as configurações para cada tipo de sessão, como Copilot e Local
5. Acesse o painel de uso do GitHub Copilot e confira o consumo acumulado de créditos
6. Abra os [recursos iniciais](./Resources/) no VS Code. Cada desafio informa qual pasta de projeto você deve abrir como pasta principal do editor (raiz do workspace), tanto localmente quanto no Codespaces
7. Faça a tarefa de programação definida pelo instrutor, seguindo os mesmos critérios das outras equipes. Anote início, término, modelo, respostas ou correções que você precisou fazer, resultado e uso disponível. Não tente otimizar ainda

### Inicialização do ambiente e Codespaces

- Você pode trabalhar localmente ou usar o Codespaces autorizado pelo instrutor. A criação do contêiner e a instalação das extensões podem levar **vários minutos** na primeira abertura. Faça isso **antes do workshop** e aguarde a configuração terminar
- No Codespaces, o editor já está aberto: não é necessário executar `code .`. Use o Explorer (lista de arquivos) ou **Arquivo > Abrir Pasta** para abrir o exercício
- Ao iniciar uma sessão, o Copilot pode tentar criar um *worktree*, uma cópia de trabalho separada. Se aparecer um erro de permissão de escrita, escolha **"Continue in current workspace"** para continuar na pasta atual. Confira a pasta aberta e preserve suas alterações; não mude permissões sem orientação
- Se a opção não aparecer ou o erro continuar, anote a mensagem e peça ajuda ao instrutor. Essa alternativa não resolve problemas de login, limite de uso ou criação do contêiner
- **Conferência antes do evento:** o instrutor deve testar a abertura do ambiente. A configuração está em [Resources/.devcontainer/devcontainer.json](./Resources/.devcontainer/devcontainer.json), dentro de uma subpasta. Não presuma que criar um Codespaces na raiz do repositório use essa configuração

### Regra de medição para todo o workshop

Em cada medição, anote modelo, versão do editor/extensão, data e hora, sessão e onde encontrou os dados. Use informações das **execuções reais**, dos logs ou dos relatórios oficiais da conta. Não peça ao Copilot para adivinhar tokens ou custos.

- Separe tokens de entrada, saída e cache quando esses dados aparecerem. O espaço ocupado na janela de contexto **não é** o total de tokens cobrados
- Para estimar custo, use apenas o uso medido e as tarifas oficiais atuais. Informe unidade, fonte e data. Identifique a estimativa separadamente do valor cobrado e inclua todas as chamadas e correções
- Se faltarem dados, escreva **"não disponível"** ou **"não mensurável"**, nunca zero. O tamanho da resposta não revela a quantidade de tokens, o custo ou o processamento interno do modelo
- Relatórios da conta podem demorar a atualizar ou reunir várias sessões. Filtre o período e o usuário quando possível. Se não conseguir separar o exercício, não apresente a diferença do relatório como seu custo exato
- Se sua conta usar o modelo de cobrança antigo, registre a unidade disponível, sem convertê-la por suposição. Ainda é possível comparar a qualidade, mas talvez não o custo

## Critérios de sucesso

Ao terminar, confira se você consegue:

- Identificar como sua assinatura do GitHub Copilot é cobrada
- Mostrar de onde vêm as métricas ou registrar que o detalhamento de tokens não está disponível
- Acessar o painel de uso do GitHub Copilot e consultar o consumo atual de créditos
- Verificar que os [recursos iniciais](./Resources/) estão disponíveis e que a pasta do exercício está aberta no VS Code, localmente ou no Codespaces
- Concluir a tarefa de programação e registrar os créditos consumidos, quando disponíveis
- Apresentar sua primeira medição, explicando o que conseguiu medir, onde encontrou os dados e como fez o registro

## Recursos de aprendizagem

Para abrir os links em outra aba, use Ctrl/Cmd+clique ou o menu do navegador se eles não abrirem assim automaticamente.

- <a href="https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing" target="_blank" rel="noopener noreferrer">Cobrança baseada em uso para organizações e empresas</a>
- <a href="https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing" target="_blank" rel="noopener noreferrer">Modelos e preços do GitHub Copilot</a>
- <a href="https://code.visualstudio.com/docs/agents/agent-troubleshooting/chat-debug-view" target="_blank" rel="noopener noreferrer">Agent Debug Logs e métricas no VS Code</a>
- <a href="https://code.visualstudio.com/docs/getstarted/userinterface" target="_blank" rel="noopener noreferrer">Interface do Visual Studio Code</a>
- <a href="https://marketplace.visualstudio.com/items?itemName=GitHub.copilot" target="_blank" rel="noopener noreferrer">Extensão GitHub Copilot para VS Code</a>
- <a href="https://docs.github.com/en/codespaces/developing-in-a-codespace/creating-a-codespace-for-a-repository" target="_blank" rel="noopener noreferrer">Criar um GitHub Codespaces</a>
