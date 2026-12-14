# What The Hack - Otimização de custos com GitHub Copilot

## Introdução

O GitHub Copilot transforma a produtividade de quem desenvolve software. Nas funcionalidades sujeitas à cobrança baseada em uso (UBB), o consumo de tokens contribui para os créditos de IA; modelos, categorias de tokens e recursos têm custos diferentes. Este What The Hack ensina equipes de engenharia a avaliar qualidade e uso com medições reais.

Você aprenderá a controlar três fatores de custo: o que entra no contexto (instruções, anexos e ferramentas MCP), o que o modelo produz (seleção do modelo e restrições de saída) e a eficiência no uso da sessão (organização da janela de contexto e ciclos de feedback determinísticos). Ao final, você entenderá que otimizar custos do Copilot não significa, em geral, restringir o uso, mas preparar entradas e fluxos de trabalho melhores. Economia e qualidade devem ser avaliadas com execuções reais, não presumidas.

Esta é a versão **Full Workshop**, destinada à Thoughtworks e a outros parceiros, com os desafios 00–06 e a experiência prática completa. Consulte a [agenda de dia inteiro](Coach/README.md#formato-de-dia-inteiro-67-horas). As fontes de medição, limitações do produto e dados indisponíveis devem ser registrados conforme o [Desafio 00](Student/Desafio-00.md#regra-de-medição-para-todo-o-workshop).

## Objetivos de aprendizagem

Neste workshop, você aprenderá técnicas práticas para otimizar os custos de uso do GitHub Copilot:

- Reduzir a sobrecarga de instruções persistentes usando arquivos de configuração com escopo definido por caminho
- Escolher modelos adequados e aplicar restrições de saída para controlar os custos de geração
- Selecionar ferramentas MCP relevantes e comparar seus efeitos nas chamadas, na qualidade e no uso de recursos
- Gerenciar a janela de contexto e comparar seus efeitos na qualidade e no uso, sem presumir economia
- Usar ciclos de feedback determinísticos (testes, linters e verificações de tipos) para controlar o consumo de tokens
- Medir e comparar o consumo de créditos em diferentes fluxos de desenvolvimento

## Desafios

- Desafio 00: **[Pré-requisitos](Student/Desafio-00.md)**
   - Preparar o ambiente do workshop
- Desafio 01: **[Desenvolvimento orientado por especificações](Student/Desafio-01.md)**
   - Comparar prompt direto e especificação com verificação manual, incluindo preparação, qualidade e retrabalho
- Desafio 02: **[Engenharia de contexto](Student/Desafio-02.md)**
   - Reorganizar instruções do repositório com revisão humana e comparar contexto amplo com anexos focados
- Desafio 03: **[Seleção de modelos e restrições de saída](Student/Desafio-03.md)**
   - Comparar dois modelos de preços diferentes e o Copilot Fusion em uma tarefa verificável e um plano simples, avaliando qualidade, iterações, uso e custo
- Desafio 04: **[Configuração da sessão (ferramentas)](Student/Desafio-04.md)**
   - Comparar configurações MCP com mais e menos ferramentas, sem pressupor economia
- Desafio 05: **[Gerenciamento da janela de contexto](Student/Desafio-05.md)**
   - Comparar estratégias de contexto com as mesmas alterações e arquivos originais
- Desafio 06: **[Competição de Token Golf](Student/Desafio-06.md)**
   - Comparar custo medido, funcionalidade e qualidade da interface do painel meteorológico

## Pré-requisitos

- Assinatura do GitHub Copilot
- Conhecimento dos fundamentos do GitHub Copilot
- Visual Studio Code OU uma IDE de sua preferência com a extensão do GitHub Copilot instalada

## Conteúdo do repositório

- [Student/Resources/](Student/Resources/) - Código inicial com configuração do Copilot intencionalmente pouco otimizada para as equipes aprimorarem
- [Coach/Solutions/](Coach/Solutions/) - Implementações de referência e dados de medição dos desafios
- [Guia de instrutores](Coach/README.md) - Orientações e soluções dos desafios
- [Apresentação](Coach/Apresentacao.pptx) - Modelo de apresentação do material original, traduzido; contém espaços reservados e texto de exemplo, não uma aula pronta

**Validação manual da apresentação:** a preparação ainda menciona ferramentas Azure/ARM/Bicep que este workshop não exige. Use os desafios como fonte das instruções e revise a apresentação antes do evento; o arquivo não foi atualizado nesta revisão documental.

## Origem e tradução

Esta é uma tradução para português do Brasil do workshop [076-GitHubCopilotCostOptimization](https://github.com/Whowong/WhatTheHack/tree/xxx-GitHubCopilotCostOptimization/076-GitHubCopilotCostOptimization), do projeto What The Hack, baseada na revisão [`2c07574ed16b2ef160628f401dab207974c27195`](https://github.com/Whowong/WhatTheHack/commit/2c07574ed16b2ef160628f401dab207974c27195).

O conteúdo completo dessa pasta foi preservado, incluindo desafios, soluções, recursos e slides. Os guias e materiais de apoio usam nomes em português; nomes de código, comandos, identificadores técnicos e pastas de recursos foram mantidos quando a compatibilidade ou a convenção do projeto importa. Prompts e explicações foram traduzidos. Os resultados de medição publicados são históricos, do material original; não são medições repetidas em português, de Copilot Chat ou de Fusion. A tradução pode alterar respostas e uso.

A [licença MIT](LICENSE), em sua versão original, e os créditos foram mantidos. Links para recursos gerais do projeto What The Hack continuam apontando para a origem.

## Colaboradores do material original

- Andy Huang
- Andressa Siqueira
- Anastasia Nefedova
- Anahita Afshari
- Devanshi Thakar
