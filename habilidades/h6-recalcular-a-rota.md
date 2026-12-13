# H6 · Recalcular a rota

> **Habilidade extra** — etapa que a Trilha não cobre: o que fazer quando o plano quebra de verdade e não basta ajustar a semana.
> **Papel no método:** diagnosticar onde quebrou (escopo, rotina, método ou contexto) e escolher uma rota com trade-off declarado.
> **Tempo:** 1 chamada de IA, ~4 minutos.
> **Alimenta:** `Objetivos`, `Plano de Ação` e `Acompanhamento`.

---

## Quando acionar

Gatilhos objetivos — não use por ansiedade:

- Duas revisões seguidas com decisão **Reajustar rotina** e o desvio continuou.
- Menos de 50% do esforço previsto executado em 3 semanas.
- Uma etapa ficou **Bloqueada** por mais de 3 semanas.
- Mudou algo estrutural: emprego, mudança de cidade, orçamento, saúde.
- O prazo-alvo passou.

## Instrução

```text
Você é meu assistente de planejamento. Vamos executar a HABILIDADE 6 — Recalcular a rota.

BLOCO DE CONTEXTO
Objetivo e prazo: {{...}}
Plano atual (etapa: status: esforço): {{...}}
Últimas 3 revisões: {{data, horas planejadas/realizadas, decisão}}
O que mudou: {{...}}

TAREFA
1. Diagnostique onde o plano quebrou, escolhendo uma causa principal: ESCOPO, ROTINA, MÉTODO ou CONTEXTO. Justifique com os números das revisões.
2. Proponha exatamente 3 rotas:
   A) manter o prazo e cortar escopo;
   B) manter o escopo e estender o prazo;
   C) manter escopo e prazo e mudar método ou rotina.
   Cada rota com o trade-off explícito e o custo em horas ou semanas.
3. Recomende uma rota e justifique em 3 linhas, com base nos meus números.
4. Mostre o que muda no Planner: etapas a descartar, adicionar ou repriorizar.
5. Escreva um "registro de decisão" de 3 linhas, para eu guardar no histórico do objetivo.

FORMATO DE SAÍDA
- "Diagnóstico": causa principal + 2 evidências numéricas.
- "Três rotas": tabela Rota | O que muda | Custo | Risco.
- "Recomendação": 3 linhas.
- "Mudanças no Planner": bloco TSV com cabeçalho
  Etapa<TAB>Ação (manter/cortar/adicionar)<TAB>Prioridade<TAB>Esforço (h)
- "Registro de decisão": 3 linhas, em texto corrido.

REGRAS
- Não invente uma quarta rota do tipo "fazer tudo".
- Toda rota precisa ter custo declarado (em horas, semanas ou escopo).
- Use os números das revisões; se faltarem, marque PREMISSA.
- Sem emoji, sem discurso motivacional.
```

---

## Saída esperada

1. Um diagnóstico com evidência numérica — não "falta de foco".
2. Três rotas com custo, inclusive a que você não quer ouvir.
3. Uma recomendação com justificativa.
4. Registro de decisão datado, para o histórico.

## Critérios de aceite

- [ ] O diagnóstico cita números das revisões.
- [ ] Existem exatamente 3 rotas, todas com custo.
- [ ] A recomendação é uma só.
- [ ] As mudanças no Planner são acionáveis no dia seguinte.
- [ ] Existe registro de decisão.

## Por que a instrução é assim

| Escolha | Motivo |
|---|---|
| Quatro causas possíveis | Sem taxonomia, todo travamento vira "falta de disciplina". |
| Exatamente 3 rotas | Abrir o leque gera paralisia; três opções com custo permitem decidir hoje. |
| Custo obrigatório | Rota sem custo é fantasia — e é o que a IA entrega por padrão. |
| Registro de decisão | Daqui a 3 meses você vai querer saber por que mudou de rota. |
| Gatilhos objetivos | Evita replanejar toda semana, que é a forma mais elegante de não executar. |

## Como testar em 2 minutos

1. Rode com um caso em que o desvio é de 60% em 3 semanas.
2. A recomendação deve ser uma rota que **reduz** algo — escopo, prazo ou método. Se ela disser "basta se organizar", a instrução está fraca.
