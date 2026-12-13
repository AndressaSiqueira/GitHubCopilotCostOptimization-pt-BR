# Desafio 06 - Competição de Token Golf - Guia do instrutor

[< Solução anterior](./Solucao-05.md) - **[Início](./README.md)**

## Notas e orientações

Token Golf é o desafio final em que as equipes aplicam competitivamente todas as técnicas de otimização. Ele é tanto uma validação do aprendizado quanto uma atividade motivadora em equipe.

### Preparação prévia do instrutor (CRÍTICA)

**Você deve concluir a tarefa do Token Golf antes do hack:**

1. Crie a aplicação de painel meteorológico descrita no Desafio 06 do aluno (somente frontend, sem backend, busca por cidade com temperatura/condição/umidade/velocidade do vento, últimas cinco cidades pesquisadas persistidas no local storage)
2. Use as técnicas de otimização dos Desafios 1–5
3. Registre seu consumo total real com fonte, modelo, unidade e intervalo — isso se torna o "par" somente quando verificável
4. Documente sua abordagem: sequência de prompts, escolhas de modelos e técnicas utilizadas
5. Prepare-se para compartilhar sua "pontuação par" no início do Desafio 06

**Definição do par:**

Sua "pontuação par" deve representar uma solução bem otimizada — não perfeita, mas competente. Busque:
- Instruções do repositório com escopo adequadamente definido (Desafio 02)
- Seleção eficiente de modelos e Fusion (Desafio 03)
- Boa higiene de sessões/ferramentas (Desafio 04)
- Gerenciamento proativo do contexto (Desafio 05)
- Abordagem de especificação primeiro, incluindo esforço de preparação (Desafio 01)

Não há pontuação par numérica validada para esta revisão. Sem uso verificável, anuncie o par como indisponível, não como um número típico.

### Conceitos principais a explicar

**Requisitos da ficha de pontuação:**

As equipes devem documentar sua abordagem completa, não apenas os créditos finais. Isso evita vitórias por "sorte" e garante a transferência do aprendizado. Elementos obrigatórios da ficha de pontuação:

- Total de uso real disponível, com fonte e intervalo segundo o Desafio 00; Saída não garante créditos
- Sequência de prompts (quais prompts, em qual ordem)
- Modelos selecionados para cada subtarefa (por exemplo, Haiku para boilerplate, Sonnet para lógica complexa)
- Técnicas dos desafios anteriores aplicadas:
  - Qual estratégia de definição de escopo das instruções (Desafio 02)
  - Restrições de saída/seleção de modelos e Fusion (Desafio 03)
  - Ferramentas removidas (Desafio 04)
  - Pontos de compactação (Desafio 05)
  - Abordagem de especificação primeiro (Desafio 01)
- Quaisquer técnicas ou estratégias próprias

**O que conta para a pontuação:**

- Todas as interações faturáveis com o Copilot: preparação, chat, edições, consultas, correções e novas sessões
- Uso exposto por fontes reais; não estime tokens pela aparência do texto. Conclusões inline/next edit suggestions não consomem créditos de IA na UBB atual
- Da preparação até cumprir os critérios funcionais e de UI do aluno, incluindo validação final

**O que não conta:**

- Digitação manual não consome créditos de IA, mas seu esforço deve ser registrado separadamente
- Execução local de linters/testes não é chamada de modelo; registre separadamente eventuais despesas de ambiente/API
- Tempo não entra no total de créditos; registre-o como esforço e retrabalho, não como consumo de IA

### Orientações para o desenho da tarefa

Todas as equipes criam o mesmo painel meteorológico, uma aplicação somente frontend, sem backend nem base de código inicial. Ela foi projetada para ser:
- Concluída em 45–60 minutos por um desenvolvedor experiente
- Avaliada pela completude em relação aos requisitos abaixo, além de uma captura de tela e do uso de créditos, em vez de passar em testes previamente escritos
- Aberta a várias abordagens de solução (fonte de dados meteorológicos, estilização, estrutura de componentes, estratégia de prompts e escolha de modelo)
- Complexa o suficiente para que as técnicas de otimização façam diferença (gerenciamento de estado, dados externos e persistência)

**Requisitos da tarefa:**

```markdown
# Tarefa do Token Golf: crie um painel meteorológico

## Requisitos funcionais
- Permita que o usuário pesquise uma cidade e veja suas informações meteorológicas
- Exiba o nome da cidade, a temperatura, a condição meteorológica, a umidade e a velocidade do vento
- Mostre as últimas cinco cidades pesquisadas pelo usuário
- Persista as pesquisas recentes usando local storage (sem backend)

## Critérios de aceitação
- Somente frontend, sem backend
- A pesquisa de uma cidade exibe todos os campos meteorológicos obrigatórios
- As pesquisas recentes (últimas cinco) persistem após atualizar a página
- O código passa no linting e na verificação de tipos
- Captura de tela do painel funcionando e uso final de créditos enviados
- Estados de carregamento, cidade inexistente e falha de rede são claros
- Fonte meteorológica real identificada e unidades legíveis, sem expor chaves privadas
```

Use a rubrica do [Desafio 06](../Student/Desafio-06.md#avaliação-comum): funcionalidade obrigatória, UI com cinco itens de 0–2 e custo real com fonte. Não anuncie vencedor financeiro se o custo não for comparável/verificável.

### Opções de formato da competição

**Opção 1: todas as equipes com a mesma tarefa (padrão)**
- Todos implementam a mesma funcionalidade
- Comparação direta dos custos em créditos
- Mais simples de avaliar

**Opção 2: as equipes escolhem a tarefa (avançado)**
- Forneça 2–3 tarefas de complexidade semelhante
- As equipes escolhem qual implementar
- Compensa diferenças de habilidade/interesse

Essa opção é uma variação para eventos futuros, não o formato deste Full Workshop: aqui todas as equipes constroem o mesmo painel meteorológico.

**Opção 3: classificação ao vivo (alta energia)**
- As equipes enviam as pontuações conforme concluem
- Exiba na tela a classificação atualizada
- Cria um clima competitivo

### Obstáculos comuns

**As equipes não sabem por onde começar:**

Dica: aplique o ciclo pesquisar → planejar → implementar:
1. Pesquisar: leia os requisitos, escolha uma fonte de dados meteorológicos e entenda os critérios de aceitação
2. Planejar: defina os tipos e a estrutura de componentes, estabeleça uma especificação
3. Implementar: use o GitHub Copilot para programar conforme a especificação

**As equipes otimizam a velocidade, não o custo:**

Lembre: isto é Token Golf, não golfe de velocidade. Avalie o planejamento/testes e retrabalho com medidas reais, sem prometer economia fixa.

**As equipes chegam a becos sem saída e queimam créditos na recuperação:**

Avalie limpar a conversa ou iniciar nova sessão quando o histórico deixar de ajudar, sem garantir economia. Preserve código útil e registre o custo da recuperação.

### Tempo esperado

60 minutos no total:
- 5 minutos: explicação da tarefa e das regras, anúncio da "pontuação par"
- 45 minutos: implementação e medição pelas equipes
- 10 minutos: discussão final e estratégias vencedoras

### Critérios de avaliação

**Principal:** verifique todos os requisitos funcionais antes de comparar custo. Apresente lado a lado uso real, UI (0–10, pela mesma rubrica) e retrabalho. Não some créditos a notas nem premie uma solução incompleta por ser barata.

Reconheça menor custo entre soluções funcionais e melhor equilíbrio custo/funcionalidade/UI. Justifique ganhos de interface e custo adicional; não declare ROI financeiro não medido.

**Desempates (na ordem):**
1. Qualidade da UI pela rubrica comum
2. Menor retrabalho documentado; persistindo empate, reconheça as equipes, sem privilegiar envio mais rápido

**Desclassificações:**
- Requisitos funcionais ausentes (busca por cidade, todos os campos obrigatórios, últimas cinco pesquisas, persistência no local storage)
- Nenhuma captura de tela ou ficha de uso enviada; dados indisponíveis devem ser explicitados e impedem classificação financeira, não a avaliação qualitativa
- Ficha de pontuação não documentada (não é possível verificar as técnicas utilizadas)

### Pontos para a discussão final

Depois de anunciar o vencedor, discuta:

**Estratégias vencedoras:**
- Quais técnicas dos Desafios 1–5 o vencedor aplicou?
- Onde as outras equipes gastaram créditos desnecessários?
- O que você faria de forma diferente na próxima vez?

**Lições principais:**
- "Escreva o teste primeiro" é tanto uma boa prática de TDD quanto uma boa prática de economia de tokens
- Modelos mais baratos com restrições rígidas frequentemente superam modelos caros com saída prolixa
- Os maiores desperdícios de créditos são os ciclos de recuperação — evite-os com especificações antecipadas
- A higiene do cache importa — a deterioração do contexto força recuperações caras

### Variações para eventos futuros

**Sistema de compensação:**
- Dê às equipes menos experientes um bônus de créditos (por exemplo, +10 créditos)
- Equilibra a competição sem deixar de recompensar a otimização

**Formato de revezamento:**
- As equipes implementam funcionalidades diferentes em sequência
- Cada equipe herda a base de código da equipe anterior
- Testa estratégias de gerenciamento do cache e de transferência de contexto

**Restrições do mundo real:**
- Limite a seleção de modelos (por exemplo, somente Haiku — força eficiência máxima)
- Introduza alterações de requisitos no meio da tarefa (testa o tratamento da invalidação do cache)

### Pontuações par de referência

Use somente a execução real do painel meteorológico nas condições do evento, com todos os requisitos funcionais e a mesma avaliação de UI. Não há faixas de créditos validadas por duração.

Diferenças entre equipes podem vir de modelos, fontes de dados, contexto e retrabalho; não conclua calibração por uma porcentagem arbitrária. Valide previamente acesso meteorológico, CORS e políticas dos parceiros.

### Acompanhamento após o evento

Incentive as equipes a:
- Documentar as "diretrizes de Token Golf" da organização com base no aprendizado
- Compartilhar internamente as estratégias vencedoras
- Aplicar estas técnicas ao trabalho real (medir antes/depois em tarefas de produção)
- Acompanhar a redução do gasto de créditos de toda a equipe nos próximos 30 dias
