# Desafio 02 - Engenharia de contexto - Guia do instrutor

[< Solução anterior](./Solucao-01.md) - **[Início](./README.md)** - [Próxima solução >](./Solucao-03.md)

## Notas e orientações

Este desafio ensina aos alunos que o contexto persistente tem custos recorrentes. O objetivo é minimizar a sobrecarga permanente enquanto se mantém a qualidade por meio de instruções com escopo definido e anexos precisos.

Siga as três partes do [guia do aluno](../Student/Desafio-02.md), incluindo o endpoint NYC, a consulta ampla e a revisão humana. Diferencie instruções pessoais globais (User), regras compartilhadas do repositório (Workspace) e arquivos específicos com `applyTo`.

### Conceitos principais a explicar

**Os três tipos de custos de contexto:**

1. **Instruções persistentes (custo recorrente):**
   - `.github/copilot-instructions.md` fornece regras gerais do projeto; confirme inclusão no harness escolhido
   - Contexto recorrente pode aumentar entrada, mas uso faturado e cache precisam de medidas reais
   - Meta: regras necessárias e concisas, sem um limite universal de tokens

2. **Skills do GitHub Copilot (custo condicional):**
   - Podem ser carregadas por relevância ou invocação explícita; não prometa ativação exclusivamente manual
   - No exercício, invoque a skill de eventos e confira descoberta/carregamento nos logs
   - Mais adequadas para: padrões específicos de tarefas que não se aplicam a todo o trabalho

3. **Anexos (custo por chamada):**
   - Anexos orientam o contexto, mas não excluem outras fontes ou buscas do agente
   - Exemplo: `#file:src/api/routes.ts` só é carregado quando você o anexa
   - `#Codebase` pode trazer milhares de tokens desnecessários

### Parte 1: estratégia de definição de escopo das instruções

**Processo de auditoria:**

Ajude os alunos a categorizar suas instruções inchadas:

- **Manter gerais do repositório:**
  - Preferências de estilo de código que se aplicam universalmente (por exemplo, "prefira padrões funcionais")
  - Padrões de qualidade (por exemplo, "sempre trate erros explicitamente")
  - Convenções de toda a organização

- **Mover para instruções específicas por linguagem:**
  - `.github/instructions/python.instructions.md` com `applyTo: "**/*.py"`
  - `.github/instructions/typescript.instructions.md` com `applyTo: "**/*.ts"`
  - Confirme a aplicação aos caminhos relevantes, sem inventar nomes de arquivos de descoberta

- **Mover para instruções específicas por caminho:**
  - `.github/instructions/api.instructions.md` com `applyTo: "src/routes/**/*.ts"` na aplicação NYC
  - `.github/instructions/tests.instructions.md` com padrões de testes quando houver essa necessidade
  - Os padrões são relativos à raiz do projeto aberto

- **Converter em skills:**
  - Modelos específicos de tarefas (por exemplo, "como escrever uma migração")
  - Padrões condicionais (por exemplo, "ao adicionar um novo modelo, faça X")

**Economia esperada:**

- Não há redução numérica garantida. Meça a consulta antes/depois da reorganização, com código, modelo e anexos idênticos e conversas novas
- Peça ao Copilot uma proposta, revise regras movidas, duplicações e conflitos antes de aceitar os diffs
- Compare relevância, manutenção e completude junto do uso real; instruções menores podem perder contexto necessário

### Parte 2: implementação da rota de referência

Os participantes podem usar o GitHub Copilot para editar os arquivos, inclusive no modo agente. Oriente-os a invocar a skill criada na Parte 1 e a completar a rota existente de eventos gratuitos, sem modificar as rotas de restaurantes e bairros.

Exija revisão humana do diff: filtros de preço e data, ordenação, formato `{ count, events }` e respeito ao escopo das alterações. Essa implementação ocorre depois da medição antes/depois das instruções e antes da comparação de anexos.

### Parte 3: precisão dos anexos

Mantenha esta comparação separada da Parte 1: código, instruções e modelo iguais, conversas novas e variação apenas dos anexos. Registre tokens de entrada e saída e a fonte do uso real quando disponíveis, distinguindo-os da ocupação da janela de contexto.

**Antipadrão comum:**

```
Prompt: "Refatore a lógica de autenticação"
Anexos: #Codebase
```
Busca ampla pode recuperar contexto adicional, mas não significa enviar todo o repositório.

**Padrão otimizado:**

```
Prompt: "Refatore a lógica de autenticação"
Anexos:
  - #file:src/auth/middleware.ts:1-50
  - #file:src/auth/types.ts
  - #file:tests/auth.test.ts
```
Anexos focados podem reduzir ruído; confirme que não faltam dependências importantes, sem atribuir contagem de tokens não medida.

**Exercício de demonstração:**

Peça aos alunos que concluam a mesma refatoração duas vezes:
1. Com `#Codebase` (registre o uso de tokens disponível e sua fonte)
2. Com arquivos fixados (registre as mesmas métricas disponíveis)

Esse exemplo de refatoração é suplementar. No desafio NYC, preserve a consulta e o endpoint do aluno. Registre uso real e dados ausentes, sem resultados típicos presumidos.

### Obstáculos comuns

**Os alunos não sabem o que manter global:**

Regra prática: se uma regra só se aplica a 20% da sua base de código, ela não deve ser global.

**Instruções específicas por caminho não são carregadas:**

Abra NYC como raiz do workspace e confira descoberta, frontmatter `applyTo`, inclusão e comportamento nos diagnósticos. Use `.github/instructions/*.instructions.md` para escopo específico; não dependa de descoberta de arquivos aninhados sem suporte documentado.

**Não é possível medir a redução de tokens:**

- Use fontes reais conforme o Desafio 00; Agent Debug Logs pode expor uso nas versões compatíveis
- Sem dados, registre indisponibilidade. Ocupação da janela e tamanho do arquivo não são tokens faturados

### Tempo esperado

60 minutos no total:
- 20 minutos: auditoria e categorização das instruções globais
- 20 minutos: reestruturação em arquivos com escopo definido
- 20 minutos: teste da precisão dos anexos e medição da economia

### Validação dos critérios de sucesso

Os alunos devem demonstrar:
- `.github/copilot-instructions.md` reorganizado e revisado, com regras gerais preservadas
- Pelo menos um arquivo de instruções específico por caminho ou linguagem criado
- Comparações de uso disponível antes/depois das instruções e de anexos amplos/focados, sem exigir economia
- Endpoint correto, rotas de outros domínios inalteradas e avaliação da cobertura da consulta sobre toda a aplicação

### Dicas para compartilhar

- Comece perguntando: "Esta regra se aplica a TODO código que escrevo?" Se não, defina seu escopo
- Use arquivos específicos por linguagem para regras de linting/formatação que variam conforme a linguagem
- Use arquivos específicos por caminho para padrões arquiteturais (por exemplo, convenções de API em `src/api/`)
- Fixe arquivos quando souber exatamente do que precisa; use `#Codebase` apenas para descoberta
- O objetivo não é ter zero instruções — é ter instruções do tamanho certo

### Soluções de referência

Reestruturação típica:

**Antes (estrutura, sem medição de tokens):**
```
.github/copilot-instructions.md (todas as regras)
```

**Depois (estrutura ilustrativa; na aplicação NYC, use API/eventos):**
```
.github/copilot-instructions.md (regras gerais do projeto)
.github/instructions/python.instructions.md (applyTo para Python)
.github/instructions/typescript.instructions.md (applyTo para TypeScript)
.github/instructions/api.instructions.md (applyTo para rotas)
```

Valide quais regras foram incluídas e se foram seguidas; não calcule consumo a partir dessa estrutura. Consulte [instruções no VS Code](https://code.visualstudio.com/docs/agent-customization/custom-instructions).
