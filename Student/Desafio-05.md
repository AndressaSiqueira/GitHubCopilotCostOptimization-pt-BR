# Desafio 05 - Token Golf: painel de clima


[< Desafio anterior](./Desafio-04.md) - **[Início](../README.md)** 

## Introdução

Chegou a hora de colocar em prática as técnicas de otimização do GitHub Copilot!

No **Token Golf**, todas as equipes vão construir a mesma aplicação: um **painel de clima**. O desafio é entregar uma solução funcional, com uma boa experiência, utilizando o menor consumo possível de **AI Credits**.

**Regra principal:** não adianta gastar pouco se a aplicação não funcionar. Primeiro validamos os requisitos; depois comparamos consumo e interface.

### Reconhecimentos

- **Token Golf Champion:** menor consumo total de AI Credits entre as equipes que atenderem a todos os requisitos obrigatórios e tiverem medições comparáveis.
- **Best Experience:** melhor nota de interface (0–10) entre as aplicações que atenderem aos requisitos obrigatórios.

Não misture pontos de interface com créditos. Em caso de empate em uma categoria, use o menor tempo total como desempate, desde que as medições sejam comparáveis.

---

## O desafio

Construa do zero um painel de clima que permita:

1. Pesquisar uma cidade.
2. Consultar o clima atual usando **dados reais**.
3. Visualizar as últimas cinco cidades pesquisadas, mesmo após recarregar a página.

Você pode escolher o framework de frontend, a interface, os modelos do Copilot e sua estratégia de prompts, instruções e contexto.

**Regras técnicas:**

- A aplicação deve funcionar no navegador, **sem backend próprio**.
- Mostre nome da cidade, temperatura, condição do tempo, umidade e velocidade do vento, com unidades.
- Identifique a fonte dos dados meteorológicos. Não apresente valores inventados como se fossem atuais.
- Use armazenamento local do navegador para preservar o histórico das últimas cinco cidades.
- Trate cidade inválida, falha de rede e estado de carregamento.
- Não exponha chaves privadas no frontend.

**Fonte de dados sugerida:** [Open-Meteo](https://open-meteo.com/), com geocodificação de cidades e consulta de condições atuais. Confira as condições de uso, CORS e limites aplicáveis antes de começar. Outras fontes públicas são permitidas, desde que os mesmos requisitos sejam atendidos.

---

## Parte 1 - Planeje e implemente

1. Abra uma pasta vazia e inicie uma nova conversa com o GitHub Copilot.
2. Defina rapidamente sua estratégia: modelo(s), prompt, tecnologia e fonte de dados.
3. Comece a contar o tempo **quando iniciar a preparação da solução**.
4. Implemente o painel e teste-o no navegador.
5. Registre o consumo de **todas** as interações: planejamento, geração, correções, novas sessões e validação assistida por IA.
6. Pare o cronômetro após concluir a validação manual.

**Dica:** use o que aprendeu nos desafios anteriores. Um modelo mais caro pode exigir menos correções; instruções bem direcionadas e ferramentas relevantes podem evitar trabalho desnecessário. Meça o resultado, não presuma economia.

---

## Parte 2 - Valide os requisitos obrigatórios

Marque cada item somente depois de demonstrá-lo funcionando.

- [ ] **Busca por cidade:** uma cidade válida retorna informações do clima atual.
- [ ] **Informações completas:** exibe nome, temperatura, condição, umidade e velocidade do vento, com unidades.
- [ ] **Dados reais:** informa a fonte utilizada e não inventa valores atuais.
- [ ] **Histórico:** após pesquisar seis cidades diferentes, exibe somente as cinco últimas.
- [ ] **Persistência:** o histórico continua disponível após recarregar a página.
- [ ] **Erros:** exibe mensagens claras para cidade não encontrada e falha de rede; também indica carregamento.
- [ ] **Sem backend próprio:** funciona diretamente no navegador, sem servidor de aplicação criado pela equipe.

**Resultado:** _____ / 7 requisitos atendidos.

Somente equipes com **7/7** entram na disputa pelo menor consumo e pela melhor interface. Se um item falhar, corrija-o e inclua o consumo adicional no total.

---

## Parte 3 - Avalie a experiência (UI)

Para cada critério, atribua **0 = ausente**, **1 = parcial** ou **2 = consistente e demonstrado**.

| Critério | Pontos (0–2) |
|---|---:|
| Legibilidade e unidades claras | |
| Busca e histórico fáceis de usar | |
| Feedback de carregamento e erros | |
| Interface adaptada a telas estreitas | |
| Rótulos claros e navegação por teclado | |
| **Total (0–10)** | |

A nota deve refletir o que foi demonstrado, não apenas a aparência de uma captura de tela.

---

## Parte 4 - Registre o resultado da equipe

Preencha esta tabela **assim que terminar**, antes de encerrar a sessão do Copilot.

| Métrica | Resultado |
|---|---|
| **Nome da equipe** | |
| Modelo(s) utilizado(s) | |
| Tempo total (início ao fim) | |
| **AI Credits totais** | |
| Fonte da medição (ex.: Agent Debug Logs) | |
| Requisitos atendidos (de 7) | |
| Nota de UI (de 10) | |

Registre **“não disponível”** se o consumo não puder ser medido. Não use zero como substituto. Se houver vários modelos ou sessões, some somente valores de mesma unidade e mesma fonte comparável. Não confunda AI Credits com custo de API meteorológica, Codespaces ou tempo humano.

### Entrega da equipe

Apresente ao instrutor:

1. O painel funcionando no navegador (ou uma demonstração curta).
2. Uma captura de tela da interface.
3. A tabela preenchida com o consumo total e a fonte.
4. O checklist de requisitos e a nota de UI.

---

## Placar do instrutor

O instrutor pode consolidar os resultados nesta tabela durante as apresentações.

| Equipe | AI Credits | Requisitos /7 | UI /10 | Elegível (7/7)? |
|---|---:|---:|---:|---|
| Equipe 1 | | | | |
| Equipe 2 | | | | |
| Equipe 3 | | | | |
| Equipe 4 | | | | |
| Equipe 5 | | | | |
| Equipe 6 | | | | |
| Equipe 7 | | | | |
| Equipe 8 | | | | |

**Como escolher:**

- **Token Golf Champion:** entre as equipes elegíveis e com créditos medidos de forma comparável, vence a de menor consumo total.
- **Best Experience:** entre as equipes elegíveis, vence a de maior nota de UI.
- **Desempate:** menor tempo total, desde que registrado nas mesmas condições.
- **Sem medição comparável:** não anuncie vencedor por economia; ainda é possível reconhecer a melhor experiência.

Se o instrutor tiver preparado uma solução de referência e medido o consumo nas mesmas condições, poderá informar o **par** da competição. Esse valor é opcional e não substitui a comparação entre equipes.

---

## Reflexão final

1. Qual decisão mais ajudou sua equipe a controlar o consumo?
2. Em que momento foi necessário trocar de estratégia, modelo ou prompt?
3. A equipe conseguiu equilibrar **custo, funcionamento e experiência**?
4. O que faria diferente em uma segunda execução?

## Critérios de sucesso

- [ ] Entreguei um painel de clima funcional, com dados reais e sem backend próprio.
- [ ] Demonstrei os sete requisitos obrigatórios.
- [ ] Registrei tempo total e AI Credits, ou indiquei dados indisponíveis.
- [ ] Avaliei a interface pelos cinco critérios comuns.
- [ ] Compartilhei a demonstração, captura de tela e resultado da equipe.
- [ ] Consigo explicar as escolhas de otimização feitas durante o desenvolvimento.

## Recursos de aprendizagem

- [GitHub Copilot — otimização de uso de IA no VS Code](https://code.visualstudio.com/docs/agents/guides/optimize-usage)
- [Open-Meteo — documentação da API](https://open-meteo.com/en/docs)
- [GitHub Copilot — modelos e preços](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)

## Conclusão

**Token Golf não é apenas consumir menos tokens. É entregar uma aplicação correta e útil com o menor custo total mensurável.**

< Desafio anterior - **Início** >
