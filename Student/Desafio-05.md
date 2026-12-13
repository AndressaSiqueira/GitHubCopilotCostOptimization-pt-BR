# Desafio 05 - Gerenciamento da janela de contexto

[< Desafio anterior](./Desafio-04.md) - **[Início](../README.md)** - [Próximo desafio >](./Desafio-06.md)

## Pré-requisitos

- Tenha os recursos da aplicação CityScout NYC em `Resources/Challenge-02-NYCApp`; **não é necessário concluir o Desafio 02** antes deste desafio
- Conheça as opções de sessão apresentadas no Desafio 04; ele é recomendado, não um bloqueio para este experimento
- Confirme com o instrutor como executar os trechos do projeto NYC no ambiente fornecido

## Introdução

As janelas de contexto crescem a cada interação. À medida que uma sessão acumula mensagens, anexos e código gerado, o modelo tem mais histórico para processar a cada turno.

Contexto longo ou irrelevante pode prejudicar qualidade, mas não há um percentual universal de degradação. Neste desafio, você comparará crescimento sem intervenção manual com gerenciamento proativo, registrando qualidade e diferença de uso quando mensurável.

## Descrição

Você ampliará a **aplicação CityScout NYC** (do Desafio 02) com quatro novas funcionalidades e comparará duas estratégias de sessão lado a lado: uma em que você deixa o contexto crescer sem controle e outra em que o gerencia ativamente. As funcionalidades abrangem deliberadamente as três rotas e forçam mudanças de assunto — exatamente as condições que fazem o contexto crescer rapidamente.

### A tarefa: sprint de funcionalidades do CityScout

Usando a aplicação NYC em `Resources/Challenge-02-NYCApp`, implemente estas quatro funcionalidades em ordem:

- **Funcionalidade 1 – Filtragem de restaurantes:** Adicione suporte a parâmetros de consulta a `GET /restaurants` para que os clientes possam filtrar por `borough` e/ou `cuisine` (por exemplo, `/restaurants?borough=Brooklyn&cuisine=Mexican`). Retorne a lista completa quando nenhum filtro for fornecido.
- **Funcionalidade 2 – Detalhes do bairro com restaurantes:** Adicione `GET /neighborhoods/:name`, que retorna o objeto do bairro correspondente mais um array incorporado de restaurantes desse bairro (uma junção entre os dados dos arquivos `neighborhoods.ts` e `restaurants.ts`).
- **Funcionalidade 3 – Paginação (transversal):** Adicione suporte a `?page=N&limit=N` aos três endpoints de listagem (`/events/free-this-week`, `/restaurants`, `/neighborhoods`). Use a página 1 e o limite 10 como padrão. Retorne `{ page, limit, total, data }`.
- **Funcionalidade 4 – Validação de entrada e tratamento de erros:** Adicione respostas adequadas `400 Bad Request` para parâmetros de consulta inválidos e `404 Not Found` para recursos ausentes em todas as rotas.

Essas quatro funcionalidades afetam vários arquivos, exigem referências entre arquivos e criam pontos de parada naturais entre cada funcionalidade — úteis para testar estratégias de gerenciamento de contexto.

### Preparação: o mesmo original para A e B

1. Extraia uma cópia limpa dos recursos fornecidos. Antes das execuções, confirme `/events/free-this-week` com o comportamento da Parte 2 do Desafio 02 (preço zero, próximos sete dias, ordenação e `{ count, events }`). Se necessário, prepare apenas esse endpoint uma vez com o instrutor; não é preciso fazer a reorganização de contexto do Desafio 02.
2. Guarde essa base **fora dos workspaces das execuções**. Faça duas cópias idênticas, `cityscout-a` e `cityscout-b`, com os mesmos arquivos de código, dados, instruções e configuração. Abra apenas uma por vez; não copie resultados de A para B.
3. Use o mesmo modelo, esforço, ferramentas e critérios de verificação. Se usar instruções reorganizadas do Desafio 02, inclua a **mesma versão** nas duas cópias.
4. Confirme que os dados de eventos permitem verificar a janela de sete dias. Se forem históricos, combine com o instrutor uma data de referência fixa ou fixtures atualizadas **antes de copiar a base**, iguais em A e B. Uma lista vazia não demonstra paginação.
5. Registre a preparação separadamente, sem atribuí-la a uma estratégia. Se preferir reutilizar uma pasta, restaure **todos** os arquivos originais e remova apenas arquivos gerados pela execução A após guardar suas evidências. Limpar o chat não restaura arquivos; não reverta alterações de outras pessoas.

Verifique em ambas as execuções os mesmos casos: filtros separados/combinados e ausência de filtros; bairro existente/inexistente; paginação padrão e explícita nas três rotas; entradas inválidas e recursos ausentes. Registre falhas e correções.

### Execução A – Crescimento não gerenciado do contexto

Implemente as quatro funcionalidades em uma única sessão sem compactação **manual**:

- Deixe o contexto acumular naturalmente à medida que passa de uma funcionalidade para outra
- Não inicie novas sessões entre funcionalidades
- Acompanhe o uso de créditos após a conclusão de cada funcionalidade
- Observe sinais de degradação de qualidade à medida que o contexto cresce:
  - O Copilot esquece requisitos anteriores (por exemplo, o formato de paginação difere entre as rotas)
  - Sugestões contraditórias (por exemplo, formatos de erro diferentes em rotas diferentes)
  - Repetição de perguntas de esclarecimento que você já respondeu
  - Aumento de retrabalho ou correções manuais

Registre uma breve observação de evidência após cada funcionalidade: o que funcionou e o que piorou.

O cliente pode compactar automaticamente mesmo em A. Registre se e quando isso ocorrer; não desabilite mecanismos internos para forçar degradação.

### Execução B – Gerenciamento proativo do contexto

Antes de B, confirme que está usando a cópia limpa `cityscout-b` ou a base integralmente restaurada, **sem as funcionalidades de A**. Inicie uma conversa nova e implemente as mesmas quatro funcionalidades, gerenciando o contexto:

- `/compact` ou a ação de compactação oferecida pelo cliente para resumir e continuar
- `/clear`, se disponível, para limpar a conversa e restabelecer o contexto necessário
- Inicie uma nova sessão pelo controle da interface (ou `/new`, se disponível) em um ponto de parada

O objetivo é manter o contexto enxuto e o gasto de créditos baixo. Acompanhe o total de créditos de todo o sprint (incluindo quaisquer novas sessões que você iniciar) e compare com a Execução A. Documente quais ações de gerenciamento de contexto você realizou e por quê.

Use a [regra de medição do Desafio 00](./Desafio-00.md#regra-de-medição-para-todo-o-workshop).

| Execução | Funcionalidade | Ação de contexto (manual/automática) | Uso/custo real e fonte | Qualidade/casos verificados | Retrabalho |
|---|---|---|---|---|---|
| A | Registrar 1–4 e total | | | | |
| B | Registrar 1–4 e total | | | | |

### Limitações e interpretação

As quatro funcionalidades continuam permitindo observar transições de assunto e coerência entre rotas, mas o projeto é pequeno: janelas maiores e compactação automática podem produzir diferenças pequenas ou nenhuma diferença. Isso não invalida o exercício.

Respostas são não determinísticas. A ordem A/B, instalações, cache e intervenções humanas também podem afetar o resultado. Não force sinais de degradação ou economia; relate ausência de diferença. Se repetir, use novas cópias da mesma base e alterne a ordem, registrando todas as execuções. Sem dados de uso confiáveis, limite a conclusão à qualidade e às ações observadas.

**Validação manual:** confirme previamente os comandos/ações de contexto e se a versão/modelo escolhidos permitem observar diferenças. Não transplante limiares do CLI para o VS Code nem atribua toda variação à janela de contexto.

## Critérios de sucesso

Para concluir este desafio com sucesso, você deve ser capaz de:

- Registrar sinais concretos de degradação na Execução A ou documentar que não foram observados
- Mostrar uma comparação de créditos lado a lado entre a Execução A e a Execução B para as mesmas quatro funcionalidades
- Avaliar se a estratégia de B mudou o gasto e a qualidade, sem exigir redução
- Explicar as vantagens e desvantagens de `/compact`, `/clear` e iniciar uma nova sessão
- Mostrar um registro conciso de evidências para ambas as execuções (ações de gerenciamento de contexto realizadas, créditos por funcionalidade, total de créditos)
- Confirmar que A e B partiram de arquivos idênticos e que todas as quatro funcionalidades foram implementadas nas duas

## Recursos de aprendizagem

- [Gerenciamento de contexto no GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/context-management)
- [Gerenciar sessões no VS Code](https://code.visualstudio.com/docs/agents/run/sessions/manage-sessions)
- [Gerenciamento de conversas longas com assistentes de IA](https://www.promptingguide.ai/)

## Dicas

- Não otimize primeiro pela velocidade; otimize para comparações claras de créditos entre as execuções
- Mantenha as quatro funcionalidades idênticas entre a Execução A e a Execução B para que a comparação de créditos seja significativa
- Registre os créditos após cada funcionalidade, não apenas no final — isso mostra onde os custos aceleram
- Não há uma única estratégia "certa" para a Execução B; `/compact`, `/clear` e `/new` têm vantagens e desvantagens
- A compactação preserva um resumo, não cada detalhe; inclua seu uso quando exposto e não presuma preservação de cache
- Limpar/iniciar uma sessão exige restabelecer contexto e não garante menor custo por turno
- A melhor estratégia frequentemente combina abordagens, dependendo de quanto contexto anterior a próxima funcionalidade precisa
