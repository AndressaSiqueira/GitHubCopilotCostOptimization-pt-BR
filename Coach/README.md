# What The Hack - Otimização de custos do GitHub Copilot - Guia do instrutor

## Introdução

Boas-vindas ao guia do instrutor do What The Hack sobre otimização de custos do GitHub Copilot. Aqui você encontrará links para orientações específicas para instrutores em cada desafio.

Este hack ensina as equipes a avaliar a qualidade do código e o uso medido do GitHub Copilot em contextos de cobrança baseada em uso (UBB). O foco são técnicas práticas de engenharia: engenharia de contexto, seleção de modelos, higiene de sessões e desenvolvimento orientado por especificações. Não prometa redução de custos sem medições comparáveis.

**OBSERVAÇÃO:** Se você participa do hackathon, este é o guia de respostas. Não prejudique seu aprendizado consultando estas respostas durante o hack! Vá aprender algo. :)

## Guias do instrutor

- Desafio 00: **[Pré-requisitos e linha de base](./Solucao-00.md)**
   - Configure o ambiente e estabeleça a linha de base usando as fontes de uso disponíveis
- Desafio 01: **[Desenvolvimento orientado por especificações](./Solucao-01.md)**
   - Compare prompt direto e especificação, contabilizando preparação, qualidade e retrabalho
- Desafio 02: **[Engenharia de contexto](./Solucao-02.md)**
   - Organize instruções com revisão humana e avalie a precisão dos anexos
- Desafio 03: **[Seleção de modelos e restrições de saída](./Solucao-03.md)**
   - Compare dois modelos de preços diferentes e o Copilot Fusion, medindo qualidade, iterações e custo por execução e por resultado útil
- Desafio 04: **[Configuração da sessão (ferramentas)](./Solucao-04.md)**
   - Compare configurações MCP com mais e menos ferramentas, medindo chamadas, qualidade e uso
- Desafio 05: **[Gerenciamento da janela de contexto](./Solucao-05.md)**
   - Compare estratégias de contexto partindo de arquivos originais idênticos
- Desafio 06: **[Competição de Token Golf](./Solucao-06.md)**
   - Compare uso medido, funcionalidade e qualidade da interface do painel meteorológico

## Pré-requisitos do instrutor

Este hack tem pré-requisitos que o instrutor é responsável por entender e/ou configurar ANTES de organizar um evento. Consulte o [guia de organização do What The Hack](https://aka.ms/wthhost) para obter informações sobre como organizar um evento de hack.

O guia aborda as etapas comuns de preparação que um instrutor precisa realizar antes de qualquer evento What The Hack, incluindo como configurar corretamente o Microsoft Teams.

### Recursos dos alunos

Antes do hack, é responsabilidade do instrutor baixar e empacotar o conteúdo da pasta `/Student/Resources` deste hack em um arquivo "Resources.zip". O instrutor deve então fornecer uma cópia do arquivo Resources.zip a todos os alunos no início do hack.

A pasta Student/Resources contém os trechos iniciais NYC, recursos de seleção de modelos e uma configuração de contêiner aninhada. Ao preparar o pacote, confira:

- **Base de código inicial** com uma configuração do GitHub Copilot intencionalmente abaixo do ideal:
  - `.github/copilot-instructions.md` intencionalmente sobrecarregado para o Desafio 02, sem atribuir contagem de tokens não medida
  - Servidor MCP do GitHub autorizado e configuração de ferramentas para o Desafio 04; as ferramentas não vêm habilitadas automaticamente pelo pacote
  - Código de exemplo com oportunidades para comparar a abordagem de especificação primeiro com a de tentativa e erro
- **Tarefa de programação da linha de base** para o Desafio 00: defina requisitos e verificação iguais para as equipes; o repositório não inclui `baseline-task.md`
- **Prompts de seleção de modelos + modelo de medição** (`Challenge-03-ModelSelection/`) para o Desafio 03

O Desafio 06 (Token Golf) não exige uma base de código inicial nem um arquivo de especificação — a tarefa do painel meteorológico e seus critérios de aceitação são descritos diretamente no guia do Desafio 06 do aluno.

Sempre encaminhe os alunos ao [site do What The Hack](https://aka.ms/wth) para acessar o guia do aluno: [https://aka.ms/wth](https://aka.ms/wth)

**OBSERVAÇÃO:** Os alunos **não** devem receber um link para o repositório do What The Hack antes ou durante um hack. O guia do aluno **NÃO** contém links para o guia do instrutor nem para o repositório do What The Hack no GitHub.

### Pré-requisitos adicionais do instrutor

**O instrutor deve preparar o Desafio 06 (Token Golf) antes do hack:**

- Conclua você mesmo a tarefa do painel meteorológico usando os critérios funcionais e de UI dos alunos
- Registre uso real, fonte, modelo, unidade e condições; anuncie um "par" financeiro somente se a medição for verificável
- Se o uso não puder ser atribuído ou medido, informe que não há pontuação par financeira; não substitua por valores típicos

**Prepare as ferramentas de medição:**

- Verifique as métricas realmente disponíveis no painel Saída e nos Agent Debug Logs; não garanta que atualizar o cliente exponha todos os tokens
- Teste o acesso ao painel de uso do GitHub Copilot
- Padronize a [regra de medição dos alunos](../Student/Desafio-00.md#regra-de-medição-para-todo-o-workshop): fonte, unidade, intervalo, dados ausentes e custo estimado separado de faturado

### Validação antes do workshop Thoughtworks e parceiros

- Inicie um Codespaces com antecedência; confira permissões, quota, extensões e o contorno **"Continue in current workspace"** quando a criação de worktree falhar. Confirme como usar o contêiner aninhado em `Student/Resources/.devcontainer/devcontainer.json`
- Os recursos NYC são trechos de rotas/dados, sem `package.json`, servidor ou scripts de execução. Teste previamente o projeto executável fornecido pelo instrutor e os casos de data dos eventos, sem presumir que o pacote inicia sozinho
- Confirme que os alunos terão pelo menos dois modelos de preços diferentes disponíveis no seletor, a partir da tabela oficial (sem exigir modelos específicos). Confirme também o acesso dos alunos ao **Fusion**, os níveis disponíveis e as políticas da organização; os dados históricos do GitHub Models não são medições do Copilot/Fusion
- Valide `Chat: Open Customizations` > **Tools/MCP Servers** e Agent Debug Logs no cliente/harness dos parceiros. Sem telemetria, sinalize uso não verificável
- Prepare cópias idênticas e limpas de CityScout para A/B no Desafio 05, sem exigir a conclusão do Desafio 02
- Execute o painel meteorológico do Desafio 06, valide a fonte de clima e registre um par real com a mesma rubrica funcional/UI
- Revise os slides antes de apresentar: são um modelo com espaços reservados, não uma aula validada para esta revisão. O slide de preparação menciona WSL, CLI/cmdlets Azure, ARM Tools e Bicep; esses requisitos não pertencem a este workshop e não devem ser passados aos participantes

Mantenha a agenda completa de dia inteiro e todas as partes/exercícios. As estimativas de duração são as existentes; reserve margem operacional para instalações e discussões, sem eliminar atividades.

## Requisitos do Azure

Este hack não exige recursos do Azure. Todo o trabalho é feito localmente com o GitHub Copilot no Visual Studio Code.

## Agenda sugerida para o hack

Este hack pode ser realizado como um evento de meio dia ou de um dia inteiro:

### Formato de meio dia (4 horas)

Esta é uma seleção parcial de desafios, não o Full Workshop: não inclui o Desafio 05.
- Desafio 00: Pré-requisitos e linha de base (30 minutos)
- Desafio 01: Desenvolvimento orientado por especificações (45 minutos)
- Desafio 02: Engenharia de contexto (45 minutos)
- Desafio 03: Seleção de modelos e restrições de saída (45 minutos)
- Desafio 04: Configuração da sessão (30 minutos)
- Desafio 06: Competição de Token Golf (45 minutos)

### Formato de dia inteiro (6–7 horas)
- Desafio 00: Pré-requisitos e linha de base (45 minutos)
- Desafio 01: Desenvolvimento orientado por especificações (60 minutos)
- Desafio 02: Engenharia de contexto (60 minutos)
- Intervalo (15 minutos)
- Desafio 03: Seleção de modelos e restrições de saída (60 minutos)
- Desafio 04: Configuração da sessão (45 minutos)
- Desafio 05: Gerenciamento da janela de contexto (45 minutos)
- Intervalo (15 minutos)
- Desafio 06: Competição de Token Golf (60 minutos)
- Discussão final e estratégias vencedoras (30 minutos)

## Conteúdo do repositório

- `./Coach`
  - Guia do instrutor e arquivos relacionados
- `./Coach/Solutions`
  - Arquivos de solução com exemplos de medições e técnicas para cada desafio
- `./Student`
  - Guia de desafios do aluno
- `./Student/Resources`
  - Trechos de código inicial e recursos de seleção de modelos, para empacotar. O instrutor define a tarefa da linha de base; os requisitos do Token Golf estão no Desafio 06.
