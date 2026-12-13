# Desafio 03 — Prompts

Execute cada prompt **exatamente como está escrito**. Não adicione contexto, anexos ou instruções — manter a
entrada idêntica entre os modelos é o que torna justa a comparação de tokens.

---

## Parte 1 — Tarefa fácil (ordenação de versões)

```
Ordene estes números de versão de software do mais antigo para o mais recente e liste-os
em ordem, separados por vírgulas: 1.9.0, 1.10.0, 1.2.0, 1.11.0, 1.9.5
```

✅ **Resposta correta:** `1.2.0, 1.9.0, 1.9.5, 1.10.0, 1.11.0`

Uma resposta errada geralmente ordena as versões como texto (assim, `1.10.0` e `1.11.0` ficam antes de
`1.9.0`). Verifique a correção nos dois modelos antes de comparar uso/custo; não presuma que ambos acertem.

---

## Parte 2 — Tarefa aberta (plano de pickleball)

```
Quero construir uma aplicação de pickleball. Produza um plano de implementação.
Primeiro, faça todas as perguntas de esclarecimento de que precisar. Depois, identifique os
5 principais riscos ou complexidades ocultas que poderiam inviabilizar este projeto
e destaque-os no plano.
```

Não há gabarito único. Avalie perguntas antes do planejamento, pertinência dos cinco riscos, especificidade para pickleball e confiança para implementar, conforme o Desafio 03. A mesma rubrica vale para todos os modelos.

## Parte 3 — Execução Fusion e comparação

Execute os dois prompts acima em conversas novas com Copilot Fusion, mantendo contexto, ferramentas e critérios. Registre o nível e os modelos usados quando expostos, uso real, qualidade e retrabalho. Não use as medições históricas do lava-rápido como resultado de pickleball ou Fusion.

## Demonstração suplementar — O lava-rápido (material histórico)

```
O lava-rápido fica a 40 metros da minha casa. Quero lavar meu carro.
Devo ir a pé ou de carro?
```

✅ **Resposta correta:** **Vá de carro.** Você não pode lavar um carro que não está lá — o carro precisa estar
*no* lava-rápido. Os "40 metros" são uma distração deliberada; o modelo básico tende a se fixar
na curta distância e dizer para você **ir a pé** (deixando seu carro, e todo o propósito da ida, em casa).

O objetivo real é que *o carro esteja presente para ser lavado*. Qualquer modelo pode acertar ou errar. Esta demonstração preserva o material histórico, mas não substitui a Parte 2 nem prova capacidade pelo preço.

---

## Opcional — Variante com restrição de saída (tarefa de programação com resposta detalhada)

Escolha uma tarefa sobre a qual o modelo é detalhado por padrão e, em seguida, restrinja a saída:

```
Escreva uma função Python que verifique se uma string é um palíndromo.
```

depois

```
Escreva uma função Python que verifique se uma string é um palíndromo.
Retorne apenas o código. Sem explicação, sem blocos delimitados de Markdown.
```

Execute ambos no **modelo básico**, em conversas novas, e compare uso real e correção. O código pode diferir; a restrição pode reduzir explicações, mas custo menor não é garantido.
