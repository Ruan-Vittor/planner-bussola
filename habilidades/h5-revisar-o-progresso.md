# H5 · Revisar o progresso

> **Papel no método:** fechar a semana com dados, uma decisão e um único próximo passo — em 15 minutos.
> **Tempo:** 1 chamada de IA, ~4 minutos, uma vez por semana.
> **Alimenta:** base `Acompanhamento`; atualiza `Plano de Ação` e `Rotina`.

---

## Quando acionar

- Todo domingo (ou no dia que você escolher), com os números da semana na mão.
- Nunca no meio da semana, a não ser que algo tenha quebrado.

## O que ter em mãos

| Dado | Onde está |
|---|---|
| Horas planejadas × realizadas | Soma dos blocos da `Rotina` |
| O que ficou pronto | Status de `Plano de Ação` |
| O que travou | Suas anotações + `Obstáculos` acionados |
| Energia da semana (1–5) | Sensação honesta, não a ideal |

---

## Instrução

```text
Você é meu assistente de planejamento. Vamos executar a HABILIDADE 5 — Revisar o progresso da semana.

BLOCO DE CONTEXTO
Objetivo e prazo: {{...}}
Plano (etapa: status): {{cole a lista}}
Rotina da semana: {{blocos planejados e o que aconteceu}}
Números: {{horas planejadas}} planejadas, {{horas realizadas}} realizadas
Entregas concluídas: {{...}}
O que travou: {{...}}
Obstáculos acionados: {{...}}
Energia da semana (1-5): {{...}}

TAREFA
1. Compare planejado x realizado: desvio em horas e em entregas.
2. Em 2 linhas, diga o que funcionou e o que travou — com base nos números, não em sensação.
3. Faça no máximo 3 perguntas de revisão, só sobre o que os dados não explicam.
4. Escolha UMA decisão: Manter, Ajustar escopo, Reajustar rotina, Pausar ou Encerrar — com justificativa de 2 linhas.
5. Defina um único próximo passo para a semana, com data.
6. Se o mesmo obstáculo foi acionado em duas semanas seguidas, diga que a alternativa atual não está funcionando e proponha troca.
7. Preencha o formato de saída.

FORMATO DE SAÍDA
- "Semana em números": planejado, realizado, desvio, entregas.
- "O que funcionou / o que travou": 1 bullet cada.
- "Decisão": 1 das cinco opções + justificativa em 2 linhas.
- "Campos para o Planner": bloco TSV com exatamente este cabeçalho, uma linha de dados:
  Revisão<TAB>Data<TAB>Horas planejadas<TAB>Horas realizadas<TAB>O que funcionou<TAB>O que travou<TAB>Decisão<TAB>Próximo passo único<TAB>Energia (1-5)
- "Próxima revisão": data sugerida.

REGRAS
- Não elogie e não repita o plano inteiro na revisão.
- Se eu não trouxer números, use o que descrevi e marque PREMISSA.
- Uma decisão só. Mais de uma decisão por semana é sintoma de plano mal dimensionado.
- O próximo passo precisa ter verbo e data.
- Sem emoji.
```

---

## Saída esperada

1. Desvio em horas e em entregas — o número, não a narrativa.
2. Uma decisão entre cinco, com justificativa curta.
3. Um próximo passo único, com data — o que abre a próxima semana.
4. TSV para `Acompanhamento`.

## Critérios de aceite

- [ ] O desvio em horas aparece calculado.
- [ ] A decisão é exatamente uma das cinco.
- [ ] O próximo passo tem verbo e data.
- [ ] A revisão cabe em 15 minutos de leitura.
- [ ] Se o obstáculo repetiu, a IA apontou a alternativa falha.

## Por que a instrução é assim

| Escolha | Motivo |
|---|---|
| Comparar números antes de opinar | Sem o desvio na tela, a revisão vira desabafo. |
| Cinco decisões fechadas | Lista aberta produz "vou tentar melhorar", que não muda nada. |
| Uma decisão por semana | Duas ou três mudanças simultâneas impedem saber o que funcionou. |
| Próximo passo único com data | O plano tem 12 etapas; a semana cabe em uma. |
| Regra do obstáculo repetido | Impede insistir numa alternativa que já falhou duas vezes. |

## Como testar em 2 minutos

1. Rode com números que mostrem 50% de execução.
2. A resposta deve escolher **Reajustar rotina** ou **Ajustar escopo** — se escolher "Manter", a instrução está permissiva demais.
3. Confira se o próximo passo tem data.
