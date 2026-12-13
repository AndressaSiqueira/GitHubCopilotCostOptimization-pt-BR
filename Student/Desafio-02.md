# Desafio 02 - Engenharia de contexto (aplicação NYC)

[< Desafio anterior](./Desafio-01.md) - **[Início](../README.md)** - [Próximo desafio >](./Desafio-03.md)

## Introdução

Neste desafio, você otimizará o contexto do Copilot usando uma tarefa real de código na aplicação inicial NYC em Resources/Challenge-02-NYCApp.

A aplicação inclui intencionalmente um arquivo de instruções do repositório `.github/copilot-instructions.md` superdimensionado e várias rotas (`events`, `restaurants`, `neighborhoods`) para que você possa comparar o contexto amplo (`#Codebase`, quando disponível, ou busca no workspace) com anexos precisos, focados na tarefa.

Cada token enviado ao GitHub Copilot tem um custo. O contexto que persiste entre interações, como arquivos de instruções globais ou referências amplas ao espaço de trabalho, pode aumentar o gasto recorrente ao adicionar tokens que não são necessários para a tarefa atual.

Você auditará o arquivo de instruções do repositório sobrecarregado, o reestruturará em arquivos com escopo específico por caminho e substituirá referências amplas por anexos fixados. Verifique se isso melhora a relevância, reduz tokens de entrada e facilita a manutenção sem omitir regras necessárias; economia não é garantida.

### Escopos de instruções

| Escopo | Onde e quando usar |
|---|---|
| Global/pessoal (User) | Preferências do usuário aplicáveis a vários projetos, configuradas nas personalizações do VS Code para o harness escolhido. Não são regras compartilhadas do repositório |
| Repositório (Workspace) | `.github/copilot-instructions.md` na raiz do projeto: convenções comuns aos colaboradores e tarefas desse projeto |
| Específico por arquivo | `.github/instructions/*.instructions.md` com `applyTo`: regras aplicáveis aos caminhos correspondentes, por exemplo `src/routes/events.ts` |

Neste desafio, "reduzir instruções globais" significa reduzir as regras **gerais do repositório**, não apagar preferências pessoais. Mantenha as mesmas instruções pessoais nas comparações. Abra a pasta `Challenge-02-NYCApp` como raiz do workspace e confira descoberta e inclusão das instruções; não presuma precedência universal entre fontes.

## Descrição

Use o projeto em:

`Resources/Challenge-02-NYCApp`

### Parte 1 - Defina o escopo das instruções

1. Audite `.github/copilot-instructions.md` e identifique o que é:
	 - universalmente útil
	 - específico de eventos
	 - irrelevante para esta tarefa (por exemplo, regras de restaurantes/bairros/frontend/testes)
2. Antes de editar, salve uma cópia original fora do workspace e registre uma execução de referência com a consulta da Parte 3. Use uma nova conversa, o mesmo modelo e anexos que você reutilizará depois da reorganização.
   Você pode pedir ao Copilot:
   ```text
   Revise .github/copilot-instructions.md e proponha uma reorganização:
   mantenha regras comuns do projeto nesse arquivo; mova regras da API e de
   eventos para .github/instructions/api.instructions.md e
   events.instructions.md com applyTo apropriado; identifique duplicações,
   conflitos e regras fora da tarefa sem descartá-las silenciosamente.
   Explique a proposta e aguarde minha revisão antes de aplicá-la.
   ```
   **Revisão humana obrigatória:** examine a proposta e os diffs antes de aceitar. Confirme que regras relevantes não foram perdidas e que regras de outros domínios foram preservadas em escopos adequados. Depois reduza o arquivo geral.
3. Crie arquivos de instruções com escopo em `.github/instructions/` para regras que devem se aplicar apenas a caminhos/tarefas específicos. Por exemplo, crie um arquivo `api.instructions.md` e um arquivo `events.instructions.md`.
4. Mantenha a lógica específica de eventos fácil de encontrar para o trabalho em `src/routes/events.ts`.
5. Crie uma skill reutilizável do Copilot em `.github/skills/free-events-endpoint/SKILL.md` que registre o padrão de implementação de um endpoint de eventos gratuitos. Invoque-a explicitamente no exercício e verifique o carregamento. Skills também podem ser descobertas automaticamente por relevância; não presuma custo zero nem carregamento exclusivamente manual.

Exemplo de frontmatter para as instruções de eventos:

```yaml
---
applyTo: "src/routes/events.ts"
---
```

Depois da reorganização e **antes de alterar as rotas**, repita a consulta de referência em outra conversa nova com o mesmo modelo e anexos. Use a [regra de medição do Desafio 00](./Desafio-00.md#regra-de-medição-para-todo-o-workshop).

| Instruções | Modelo/sessão | Tokens de entrada | Tokens de saída | Créditos/custo disponível | Fonte do uso real | Qualidade/completude |
|---|---|---|---|---|---|---|
| Antes (originais) | | | | | | |
| Depois (reorganizadas) | | | | | | |

Calcule antes − depois apenas para métricas equivalentes disponíveis. Tamanho do arquivo não mede tokens faturados; registre "não disponível" se a fonte não expuser o uso.

### Parte 2 - Implemente a tarefa de rota de referência

Implemente `GET /events/free-this-week` em `src/routes/events.ts` com este comportamento:

- inclua eventos em que `price === 0`
- inclua apenas eventos nos próximos 7 dias
- ordene por data em ordem crescente
- retorne JSON no formato `{ count, events }`

Importante:

- modifique `src/routes/events.ts`
- não modifique `src/routes/restaurants.ts`
- não modifique `src/routes/neighborhoods.ts`

### Parte 3 - Precisão dos anexos e verificação do uso de tokens

Na interface do GitHub Copilot Chat, execute esta consulta exata duas vezes e compare os resultados:

"Quais dados ou funcionalidades esta aplicação oferece?"

Execute-a duas vezes e registre o uso de tokens em cada execução:

1. Sem arquivos com escopo (contexto amplo, como `#Codebase`)
2. Com arquivos com escopo fixados (apenas arquivos relevantes para a tarefa, por exemplo: `src/routes/events.ts`, `src/data/events.ts` e arquivos de instruções relevantes)

Use conversas novas, mesmo modelo e o mesmo estado do código/instruções em A e B: nesta parte, altere **apenas os anexos**. Registre as métricas realmente expostas nos logs de uso, compare a qualidade e calcule a diferença quando houver dados.

Como a consulta pergunta sobre **toda** a aplicação, anexar apenas eventos pode produzir uma resposta incompleta sobre restaurantes e bairros. Avalie essa perda de cobertura, não apenas a redução de tokens. Busca ampla recupera contexto relevante; `#Codebase` não significa enviar todo o repositório ao modelo.

Para cada execução, registre as estatísticas da janela de contexto neste formato:

- Tokens utilizados / Total de tokens da janela de contexto
- Porcentagem de utilização da janela de contexto

Formato a preencher com dados reais:

- Execução A (ampla): [tokens ocupados] / [capacidade informada] ([utilização informada]%)
- Execução B (com escopo): [tokens ocupados] / [capacidade informada] ([utilização informada]%)

Esses valores são **ocupação da janela**, não consumo faturado da execução. Registre-os no mesmo ponto de cada conversa; marque campos ausentes como não disponíveis.

Em seguida, calcule:

- Diferença de tokens utilizados (A - B)
- Diferença de utilização em pontos percentuais

Use esta tabela para registrar suas medições:

| Execução | Estratégia de contexto | Consulta | Tokens utilizados | Total de tokens da janela de contexto | Utilização % | Observações |
|-----|------------------|-------|-------------|-----------------------------|---------------|-------|
| A | Ampla (`#Codebase` ou equivalente) | Quais dados ou funcionalidades esta aplicação oferece? | | | | |
| B | Arquivos com escopo fixados | Quais dados ou funcionalidades esta aplicação oferece? | | | | |

| Métrica de comparação | Valor |
|-------------------|-------|
| Diferença de tokens utilizados (A - B) | |
| Diferença de utilização em pontos percentuais (A - B) | |


## Critérios de sucesso

Para concluir este desafio com sucesso, você deve ser capaz de:

- Mostrar que `.github/copilot-instructions.md` é significativamente menor que o original
- Mostrar os arquivos de instruções com escopo criados em `.github/instructions/`
- Mostrar uma skill reutilizável criada em `.github/skills/free-events-endpoint/SKILL.md`
- Demonstrar uma implementação correta de `/events/free-this-week` em `src/routes/events.ts`
- Demonstrar que `src/routes/restaurants.ts` e `src/routes/neighborhoods.ts` permaneceram inalterados
- Mostrar a comparação de tokens entre `#Codebase` e anexos fixados para a mesma tarefa
- Mostrar a comparação de tokens e janela de contexto da Parte 3 para a consulta "Quais dados ou funcionalidades esta aplicação oferece?" no Copilot Chat:
	- sem arquivos com escopo
	- com arquivos com escopo fixados
	- com estatísticas documentadas da janela de contexto (utilizados / total)
	- com a porcentagem de utilização documentada para ambas as execuções
	- com as diferenças de tokens e utilização documentadas
- Mostrar a comparação antes/depois das instruções, a revisão humana e a qualidade preservada ou os limites encontrados
- Avaliar a diferença de créditos quando mensurável, sem exigir economia nem preencher dados ausentes por estimativa inventada

## Recursos de aprendizagem

- [Instruções personalizadas no VS Code](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [Contexto e anexos do Copilot Chat](https://code.visualstudio.com/docs/chat/copilot-chat-context)
- [Skills de agentes no VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills)

## Dicas

- Instruções gerais podem adicionar contexto recorrente; inclusão e cobrança de cache dependem do cliente/modelo
- Skills carregam conteúdo conforme descoberta e uso; confirme a ativação nos logs
- Anexos direcionam contexto, mas não excluem automaticamente outras fontes ou buscas do agente
- Prefira regras curtas, relevantes e sem duplicação; não há limite universal de tokens que garanta economia
- Use `.github/instructions/*.instructions.md` com `applyTo` relativo à raiz do projeto, em vez de inventar nomes ou pastas de descoberta
- Contexto menor pode reduzir entrada e ruído, mas escopo estreito demais reduz relevância; regras separadas também exigem manutenção e revisão
