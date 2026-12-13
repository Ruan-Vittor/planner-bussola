# H4 · Antecipar obstáculos e definir alternativas

> **Papel no método:** listar o que provavelmente vai furar o plano — com sinal de alerta e reação pronta — para não decidir no cansaço.
> **Tempo:** 1 chamada de IA, ~3 minutos.
> **Alimenta:** base `Obstáculos`, ligada a `Objetivos` e `Acompanhamento`.

---

## Quando acionar

- Depois da H3, com o plano e a rotina definidos.
- Sempre que uma revisão semanal apontar um travamento novo.
- Antes de começar uma fase nova (mudam os riscos).

## O que ter em mãos

O histórico honesto: o que já te atrapalhou nas tentativas anteriores. Obstáculo previsto com base no seu passado vale mais que lista genérica.

---

## Instrução

```text
Você é meu assistente de planejamento. Vamos executar a HABILIDADE 4 — Antecipar obstáculos e definir alternativas.

BLOCO DE CONTEXTO
Objetivo, prazo e plano: {{...}}
Rotina proposta: {{blocos e horários}}
Histórico de tentativas: {{o que já atrapalhou antes}}
Apoio disponível: {{pessoas, ferramentas, orçamento}}

TAREFA
1. Liste de 5 a 7 obstáculos concretos e específicos do meu contexto. Proibido genérico ("falta de disciplina", "falta de tempo", "procrastinação").
2. Para cada um: categoria (Tempo, Dinheiro, Energia, Conhecimento, Contexto, Motivação), probabilidade (Alta, Média, Baixa) e impacto (Alto, Médio, Baixo).
3. Sinal de alerta: como eu percebo o obstáculo chegando antes de perder duas semanas.
4. Alternativa no formato "Se <sinal>, então <ação concreta>" — algo que caiba na minha rotina.
5. Diga qual obstáculo atacar primeiro e por quê (probabilidade x impacto).
6. Preencha o formato de saída.

FORMATO DE SAÍDA
- "Leitura de risco": 2 linhas — o obstáculo mais provável e o mais caro.
- "Matriz": tabela Obstáculo | Categoria | Prob. | Impacto | Risco.
- "Campos para o Planner": bloco TSV com exatamente este cabeçalho, um obstáculo por linha:
  Obstáculo<TAB>Categoria<TAB>Probabilidade<TAB>Impacto<TAB>Sinal de alerta<TAB>Alternativa (se/então)<TAB>Apoio
- "Primeiro a atacar": 1 item e o motivo.

REGRAS
- A alternativa precisa ser executável em menos de 1 hora ou ser uma decisão binária.
- Nada de "ter mais foco". Nada de obstáculo que eu não possa influenciar: se não puder, chame de restrição e diga como contornar.
- O sinal de alerta tem que ser observável por mim, não pela IA.
- Sem emoji.
```

---

## Saída esperada

1. Obstáculos que parecem feitos para você — porque saíram do seu histórico, não de um template.
2. Sinal de alerta que dispara antes do prejuízo.
3. Alternativa `se/então` já decidida — a decisão é tomada agora, no calmo.
4. Ordem de prioridade pelo risco (probabilidade × impacto).

## Critérios de aceite

- [ ] Nenhum obstáculo genérico ("procrastinação", "falta de tempo").
- [ ] Cada linha tem sinal de alerta observável.
- [ ] Cada alternativa é ação, não intenção.
- [ ] A prioridade tem justificativa.
- [ ] Existe pelo menos um obstáculo de contexto (fora do seu controle), tratado como restrição.

## Por que a instrução é assim

| Escolha | Motivo |
|---|---|
| Proibir termos genéricos | "Falta de disciplina" não tem sinal, nem alternativa, nem dono. Ocupa espaço e não protege. |
| Exigir sinal de alerta | Sem gatilho, a alternativa nunca é acionada — você já está no problema quando lembra dela. |
| Formato se/então | Decisão pré-tomada reduz o custo de decidir no dia ruim. |
| Pedir categoria "Contexto" | Força separar o que é falha sua do que é restrição do ambiente. |
| Priorizar por prob. × impacto | Evita 7 obstáculos tratados com a mesma urgência. |

## Como testar em 2 minutos

1. Rode e verifique se algum obstáculo poderia estar em qualquer plano de qualquer pessoa. Se sim, mande reescrever citando seu contexto.
2. Escolha um obstáculo e simule: "o sinal X aconteceu, qual é a ação?" — a resposta tem que estar na tabela.
