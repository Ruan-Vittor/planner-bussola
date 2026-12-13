# H3 · Adaptar o plano à rotina

> **Papel no método:** converter o plano em blocos de tempo que caibam na sua semana real — com 20% de folga, mínimo viável e hora de descanso.
> **Tempo:** 1 chamada de IA, ~3 minutos.
> **Alimenta:** base `Rotina`, ligada a `Plano de Ação`.

---

## Quando acionar

- Depois da H2, para transformar intenção em agenda.
- Quando a semana quebrar duas vezes seguidas (a H3 falhou, não você).
- Quando mudar de emprego, de turno ou de fuso.

## O que ter em mãos

Seja específico. "Tenho as noites livres" produz rotina que não existe; "saio do trabalho às 18h30, chego 19h40, durmo 23h" produz rotina que existe.

---

## Instrução

```text
Você é meu assistente de planejamento. Vamos executar a HABILIDADE 3 — Adaptar o plano à rotina.

BLOCO DE CONTEXTO
Objetivo e prazo: {{...}}
Plano de ação (etapa: esforço em horas): {{cole a lista}}
Rotina real da semana: {{trabalho, deslocamento, família, sono, compromissos fixos}}
Janelas que eu acho que tenho: {{dias e horários}}
Energia por período: {{manhã, tarde, noite; dias melhores e piores}}
Histórico: {{rotinas que já funcionaram ou falharam antes}}

TAREFA
1. Calcule a capacidade real: pegue as janelas que eu declarei, desconte 20% para imprevisto e chegue a horas por semana.
2. Proponha no máximo 3 blocos fixos por semana, com dia, horário, duração, tipo (estudo focado, prática, revisão) e energia exigida.
3. Diga qual etapa do plano cada bloco atende.
4. Defina a regra do mínimo viável: o que conta como semana cumprida, mesmo no pior cenário.
5. Aponte o conflito mais provável entre plano e rotina, e como resolver.
6. Preencha o formato de saída.

FORMATO DE SAÍDA
- "Capacidade real": conta explícita (janelas − 20% = horas por semana).
- "Rotina proposta": tabela Dia | Horário | Duração | Bloco | Etapa | Energia.
- "Campos para o Planner": bloco TSV com exatamente este cabeçalho, um bloco por linha:
  Bloco<TAB>Etapa<TAB>Dia<TAB>Início<TAB>Duração (min)<TAB>Tipo<TAB>Energia<TAB>Recorrente
- "Regra do mínimo viável": 1 frase, executável no pior dia.
- "Conflito provável": 1 bullet com a solução.

REGRAS
- Não coloque bloco em horário que eu não citei.
- Bloco de estudo focado entre 45 e 90 minutos; acima disso, quebre em dois.
- Se a capacidade real for menor que o plano exige, diga isso claramente e recomende voltar à H2 para cortar escopo.
- Nenhum bloco depois do meu horário de dormir declarado.
- Sem emoji.
```

---

## Saída esperada

1. A conta de capacidade, sem arredondar para cima.
2. No máximo 3 blocos fixos — o resto é bônus.
3. Uma regra de mínimo viável que sobrevive a uma semana ruim.
4. TSV para a base `Rotina`.

## Critérios de aceite

- [ ] A conta desconta os 20% de imprevisto.
- [ ] Nenhum bloco em horário que você não declarou.
- [ ] Existe um piso ("semana cumprida") alcançável mesmo num dia ruim.
- [ ] A carga total por semana cabe no que sobra depois de sono, trabalho e deslocamento.
- [ ] A etapa do plano aparece em cada bloco.

## Por que a instrução é assim

| Escolha | Motivo |
|---|---|
| Desconto fixo de 20% | A primeira versão usava 100% das janelas e gerava rotina quebrada na semana 2. O desconto é o "imprevisto já orçado". |
| Máximo 3 blocos fixos | Três blocos cumpridos valem mais que sete planejados. Bloco extra é opcional, não compromisso. |
| Bloco de 45–90 min | Acima de 90 minutos, a taxa de abandono sobe e o plano perde credibilidade. |
| Regra do mínimo viável | Impede o efeito "quebrei a sequência, então desisti". |
| Proibir horário não citado | A IA tende a inventar "sábado à tarde" para fechar a conta. |

## Como testar em 2 minutos

1. Declare menos janelas do que o plano exige.
2. A resposta deve recusar o encaixe e mandar cortar escopo — não deve inventar horário.
3. Verifique se a soma dos blocos bate com a capacidade calculada.
