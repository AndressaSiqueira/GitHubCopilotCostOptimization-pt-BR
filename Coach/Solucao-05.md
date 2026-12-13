# Desafio 05 - Gerenciamento da janela de contexto - Guia do instrutor

[< Solução anterior](./Solucao-04.md) - **[Início](./README.md)** - [Próxima solução >](./Solucao-06.md)

## Notas e orientações

Este desafio compara gerenciamento proativo do contexto com crescimento sem intervenção manual. Preserve as quatro funcionalidades do aluno e avalie qualidade, uso real e retrabalho sem anunciar economia ou degradação obrigatórias.

### Preparação comum

- O Desafio 02 não é pré-requisito. Use os recursos NYC, prepare somente o endpoint de referência quando necessário e confirme o ambiente executável fornecido
- Guarde uma base limpa fora das execuções e crie duas cópias idênticas de código, dados, instruções e configuração. B não pode começar com funcionalidades já implementadas em A
- Confira dados/data de referência e os mesmos casos de aceitação nas duas cópias; registre preparação à parte
- Antes de B, verifique a restauração integral ou a cópia limpa. Limpar o chat não restaura arquivos

### Conceitos principais a explicar

**Evolução da deterioração do contexto:**
- Não há faixas percentuais universais de qualidade
- Registre requisitos esquecidos, inconsistências e perguntas repetidas, se ocorrerem
- Janelas maiores, tarefa pequena e compactação automática podem produzir pouca diferença
- Registre ações automáticas em A; não force o cliente a falhar

**Dois comandos, objetivos diferentes:**
- `/compact` ou ação equivalente: resume a conversa, podendo perder detalhes; não garante preservação de cache
- `/clear` quando disponível, ou nova sessão: reinicia contexto de conversa, mas não apaga código nem garante menor custo

**Pontos naturais para compactação:**
- Funcionalidade concluída e testes passando
- Decisão de arquitetura tomada
- Mudança para um novo assunto/módulo
- Quando o histórico deixa de ajudar a próxima etapa, conforme evidências e controles disponíveis

### Tempo esperado

45 minutos:
- 15 minutos: observação da deterioração do contexto (Parte A)
- 20 minutos: demonstração da compactação proativa (Parte B)
- 10 minutos: documentação das descobertas

### Validação dos critérios de sucesso

Os alunos devem concluir as mesmas quatro funcionalidades em A/B a partir de arquivos idênticos, registrar ações de contexto, uso disponível e qualidade. Ausência de degradação ou economia é válida. A variabilidade não determinística exige conclusões limitadas; repetições devem partir da mesma base e registrar todos os resultados.

### Dicas para compartilhar

- Confira o indicador de contexto no campo de chat e os diagnósticos disponíveis na versão dos parceiros
- Execute `/compact` antes de sentir o problema, não depois
- Pontos naturais: "Acabei de concluir X, agora vou começar Y" — compacte na transição
- Não deduza cache ou custo a partir do comando usado
- Inclua o uso da compactação e o esforço de restabelecer contexto quando mensuráveis

**Validação manual:** teste ações de contexto e sensibilidade do exercício no cliente/modelo do evento. Consulte [gerenciamento de contexto oficial](https://docs.github.com/en/copilot/concepts/prompting-and-context/context-management).
