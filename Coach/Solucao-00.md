# Desafio 00 - Pré-requisitos e linha de base - Guia do instrutor

**[Início](./README.md)** - [Próxima solução >](./Solucao-01.md)

## Notas e orientações

Este desafio estabelece a linha de base de medição com a qual todos os desafios seguintes serão comparados. Os alunos devem ser capazes de acompanhar o consumo de créditos com precisão antes de otimizar.

### Conceitos principais a explicar

**Fundamentos da cobrança baseada em uso (UBB):**
- Calcule estimativas apenas com categorias de tokens medidas e tarifas oficiais vigentes, incluindo cache quando aplicável; não confunda custo monetário com créditos sem a conversão documentada
- Modelos diferentes têm tarifas diferentes; não fixe proporções ou multiplicadores sem uma fonte atual
- O painel Saída pode não mostrar uso por interação; verifique também Agent Debug Logs, configurados antes da execução
- O painel de uso do GitHub Copilot mostra o gasto acumulado

**Objetivo da linha de base:**
- Estabelece a medição do "antes" para todas as técnicas de otimização
- Os alunos devem usar seu fluxo de trabalho natural — sem otimização ainda
- Documente a abordagem (conclusões inline, frequência do chat, referências do workspace utilizadas)
- Esta linha de base provavelmente será ineficiente — isso é intencional

### Obstáculos comuns

**UBB não habilitada:**
- Algumas contas podem estar em regime legado; confirme a unidade de cobrança da conta
- Os alunos precisam de acesso de administrador ou devem coordenar com o administrador de cobrança
- Alternativa: faça a comparação qualitativa e marque o custo como indisponível. Dados de demonstração devem ter origem identificada e nunca ser apresentados como uso do aluno

**Problemas de visibilidade dos tokens:**
- O painel Output do VS Code deve ser configurado para mostrar os logs do GitHub Copilot Chat
- A disponibilidade depende do cliente, harness, modelo e telemetria, não apenas da versão
- Atualize o cliente e teste o registro antes do evento; siga a [regra de medição do Desafio 00](../Student/Desafio-00.md#regra-de-medição-para-todo-o-workshop) para dados ausentes

**Codespaces e permissões de worktree:**
- Recomende iniciar o Codespaces antes do evento e aguardar vários minutos na primeira inicialização
- Não peça `code .` dentro do editor já aberto no Codespaces
- Se a criação de worktree falhar por permissão, oriente **"Continue in current workspace"**, confira a pasta e preserve alterações. Se o contorno não estiver disponível, trate como validação manual da versão/ambiente, sem alterar permissões indiscriminadamente

**Seleção da tarefa da linha de base:**
- A tarefa não deve ser trivial (10–20 minutos de desenvolvimento)
- A tarefa deve poder ser concluída de várias maneiras (deixa espaço para otimização)
- Tarefas sugeridas para a linha de base:
  - Implemente um endpoint de API REST com validação e tratamento de erros
  - Adicione um middleware de autenticação a um serviço existente
  - Refatore um módulo para usar injeção de dependência

### Tempo esperado

45 minutos no total:
- 15 minutos: configuração do ambiente e verificação da UBB
- 20 minutos: conclusão da tarefa de programação da linha de base
- 10 minutos: documentação das medições e da abordagem

### Validação dos critérios de sucesso

Os alunos devem demonstrar:
- Evidência da fonte de métricas disponível ou registro explícito de indisponibilidade
- Captura de tela do painel de uso do GitHub Copilot mostrando o saldo atual de créditos
- Código da tarefa da linha de base concluído (não precisa ser perfeito)
- Documentação escrita: total de créditos consumidos, funcionalidades utilizadas e abordagem adotada

### Dicas para compartilhar

- Não otimize ainda! Use seu fluxo de trabalho natural
- Documente tudo — esta é a sua fotografia do "antes"
- Se os créditos parecerem surpreendentemente altos, isso é normal e esperado
- Acompanhe não apenas o total de créditos, mas também quais interações custaram mais
- A documentação UBB atual não cobra créditos de IA por conclusões inline/next edit suggestions; não as misture ao consumo de chat nem extrapole essa regra para uma conta legada

### Medições de referência

Não há pontuação típica validada para esta revisão. Obtenha a linha de base com uma execução real, registrando modelo, fonte, intervalo, tarefas e intervenções. Não anuncie economia esperada nem preencha lacunas com exemplos numéricos.

### Recursos adicionais para o instrutor

- Defina a tarefa de referência com requisitos claros antes do evento; `baseline-task.md` não está incluído no repositório
- Considere fornecer uma implementação de referência para equipes que ficarem travadas
- Tenha exemplos de detalhamento de tokens prontos para compartilhar caso os alunos não consigam ver os próprios
- [Cobrança UBB oficial](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing)
- [Diagnósticos e métricas no VS Code](https://code.visualstudio.com/docs/agents/agent-troubleshooting/chat-debug-view)
