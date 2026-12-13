# Desafio 00 - Pré-requisitos e linha de base

**[Início](../README.md)** - [Próximo desafio >](./Desafio-01.md)

## Introdução

Obrigado por participar do What The Hack de Otimização de Custos do GitHub Copilot. Antes de começar a otimizar, você precisa configurar seu ambiente para medir com precisão os custos de uso do GitHub Copilot. Este desafio estabelece sua linha de base — a medição do "antes" com a qual todos os desafios seguintes serão comparados.

Entender para onde vão os créditos é essencial para a otimização. Neste desafio, você verificará o regime de cobrança da sua conta, aprenderá a consultar as métricas disponíveis no VS Code e concluirá uma tarefa de programação de referência para registrar seu gasto inicial. Não confunda créditos de IA com solicitações premium de planos legados.

## Descrição

Seu instrutor fornecerá um arquivo Resources.zip que contém uma base de código inicial para este hack. A base de código está intencionalmente configurada com configurações pouco otimizadas do GitHub Copilot — você as otimizará nos próximos desafios.

Conclua as seguintes etapas de configuração:

1. Extraia o arquivo Resources.zip para sua estação de trabalho local
2. Abra o Visual Studio Code e instale/atualize a extensão GitHub Copilot para a versão mais recente
3. Verifique se sua assinatura do GitHub Copilot tem a cobrança baseada em uso (UBB) habilitada, consultando suas configurações de cobrança
4. Verifique a visibilidade do uso de tokens no VS Code:
   - Abra o painel Saída (Exibir > Saída; View > Output na interface em inglês)
   - Selecione "GitHub Copilot Chat" na lista suspensa
   - Verifique quais métricas sua versão realmente expõe; o painel Saída não garante contagens de tokens ou créditos por interação
   - Nas versões compatíveis, habilite os Agent Debug Logs antes da execução e use `Developer: Open Agent Debug Logs`, visualização **Summary**, para consultar tokens e chamadas. A documentação abaixo distingue a configuração para Copilot e para o harness Local
5. Confirme que você consegue acessar o painel de uso do GitHub Copilot para visualizar o gasto acumulado de créditos
6. Abra a base de código inicial no VS Code e familiarize-se com sua estrutura
7. Execute a tarefa de programação de referência definida pelo instrutor, com os mesmos critérios para todas as equipes. Registre início, término, modelo, intervenções, resultado e uso disponível, sem otimizar ainda

### Inicialização do ambiente e Codespaces

- Você pode seguir o fluxo local acima ou usar o GitHub Codespaces autorizado pelo instrutor. Na primeira abertura, a criação do contêiner e a instalação das extensões podem levar **vários minutos**. Inicie o Codespaces **antes do workshop** e aguarde o término da configuração
- Dentro do Codespaces, o editor já está aberto: executar `code .` é **desnecessário**. Use o Explorer ou **Arquivo > Abrir Pasta** para abrir a pasta do exercício
- Ao iniciar uma sessão do Copilot, a criação de um worktree pode falhar por falta de permissão de escrita. Se aparecer essa mensagem, escolha **"Continue in current workspace"** para continuar na pasta atual sem criar outro worktree. Confira a pasta aberta e preserve suas alterações; não altere permissões indiscriminadamente
- Se a opção não aparecer ou o erro persistir, registre a mensagem e peça ajuda ao instrutor. Esse contorno não resolve falhas de autenticação, quota ou criação do contêiner
- **Validação manual antes do evento:** confirme a inicialização no ambiente dos parceiros. A configuração existente está em `Resources/.devcontainer/devcontainer.json`; um Codespaces criado na raiz do repositório não deve ser presumido como configurado por esse arquivo aninhado

### Regra de medição para todo o workshop

Registre modelo, versão do cliente, data/hora, sessão e fonte de cada medida. Use dados das **execuções reais**, logs que exponham uso ou relatórios oficiais da conta. Não use o Copilot para adivinhar tokens ou custos.

- Separe tokens de entrada, saída e cache quando a fonte os distinguir; ocupação da janela de contexto **não é** total de tokens faturados
- Para estimar custo, use apenas categorias de uso medidas e tarifas oficiais vigentes, com unidade, fonte e data. Registre estimativa separadamente do consumo faturado e inclua todas as chamadas e correções da execução
- Se faltarem dados, escreva **"não disponível"** ou **"não mensurável"**, nunca zero. Texto mais longo não permite inferir tokens, custo nem raciocínio oculto
- Relatórios agregados podem ter atraso ou incluir outras sessões. Isole o intervalo e o usuário quando possível; sem atribuição confiável, não apresente o delta como custo exato do exercício
- Se a conta estiver no regime legado, registre a unidade realmente disponível sem convertê-la em tokens ou créditos por suposição. A discussão qualitativa continua válida, mas a comparação financeira fica limitada

## Critérios de sucesso

Para concluir este desafio com sucesso, você deve ser capaz de:

- Identificar o regime de cobrança da sua assinatura do GitHub Copilot
- Mostrar uma fonte real de métricas ou documentar explicitamente a indisponibilidade do detalhamento de tokens
- Mostrar que você consegue acessar o painel de uso do GitHub Copilot e visualizar seu consumo atual de créditos
- Verificar que a base de código inicial de Resources.zip está aberta no VS Code
- Demonstrar que você concluiu a tarefa de programação de referência e registrou o gasto de créditos
- Mostrar suas medições documentadas de linha de base, incluindo o uso disponível, sua fonte e a abordagem utilizada

## Recursos de aprendizagem

Os links externos abaixo solicitam abertura em nova janela/aba quando o renderizador permitir. O GitHub pode ignorar `target`; nesse caso, use Ctrl/Cmd+clique ou o menu do navegador.

- <a href="https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing" target="_blank" rel="noopener noreferrer">Cobrança baseada em uso para organizações e empresas</a>
- <a href="https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing" target="_blank" rel="noopener noreferrer">Modelos e preços do GitHub Copilot</a>
- <a href="https://code.visualstudio.com/docs/agents/agent-troubleshooting/chat-debug-view" target="_blank" rel="noopener noreferrer">Agent Debug Logs e métricas no VS Code</a>
- <a href="https://code.visualstudio.com/docs/getstarted/userinterface" target="_blank" rel="noopener noreferrer">Interface do Visual Studio Code</a>
- <a href="https://marketplace.visualstudio.com/items?itemName=GitHub.copilot" target="_blank" rel="noopener noreferrer">Extensão GitHub Copilot para VS Code</a>
- <a href="https://docs.github.com/en/codespaces/developing-in-a-codespace/creating-a-codespace-for-a-repository" target="_blank" rel="noopener noreferrer">Criar um GitHub Codespaces</a>
