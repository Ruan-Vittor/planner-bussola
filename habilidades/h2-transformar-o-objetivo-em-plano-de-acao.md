# H2 · Transformar o objetivo em plano de ação

> **Papel no método:** quebrar o objetivo em fases e etapas que produzem entregas verificáveis, com esforço estimado e prioridade.
> **Tempo:** 1 chamada de IA, ~3 minutos.
> **Alimenta:** base `Plano de Ação`, ligada ao `Objetivos`.

---

## Quando acionar

- Logo depois da H1, com o objetivo já reescrito.
- Quando o objetivo mudar de prazo ou de escopo (rode de novo só para as etapas afetadas).
- Nunca antes de saber quanto tempo você tem por semana — se não souber, faça a H3 antes e volte.

## O que ter em mãos

- O objetivo no formato final da H1 (resultado + prazo + critério).
- Sua capacidade aproximada em horas por semana.
- O que você já tem pronto (curso comprado, contato, material).

---

## Instrução

```text
Você é meu assistente de planejamento. Vamos executar a HABILIDADE 2 — Transformar o objetivo em plano de ação.

BLOCO DE CONTEXTO (do meu Planner)
Objetivo: {{frase final da H1}}
Critério de sucesso: {{...}}
Prazo-alvo: {{AAAA-MM-DD}}
Ponto de partida: {{o que já tenho}}
Restrições: {{horas por semana, dinheiro, energia}}
Capacidade estimada: {{X horas por semana}} x {{Y semanas}} = {{total}} horas

TAREFA
1. Quebre o objetivo em 3 ou 4 fases, com nomes que digam o que muda em cada uma.
2. Em cada fase, liste de 2 a 4 etapas. Cada etapa precisa de: entrega concreta, critério de pronto verificável e esforço em horas inteiras.
3. Marque prioridade: Essencial, Desejável ou Opcional. Teste: cortando todas as Desejáveis e Opcionais, o objetivo ainda é alcançável?
4. Aponte dependências reais (o que não pode começar antes de quê).
5. Some o esforço por prioridade, compare com a capacidade e diga, com a conta na tela, se cabe.
6. Se não couber, diga o que sai primeiro. Não encolha o objetivo sem me avisar.
7. Preencha o formato de saída.

FORMATO DE SAÍDA
- "Leitura do objetivo": 2 linhas, sem repetir o contexto.
- "Plano em fases": tabela Markdown Fase | O que muda | Etapas | Esforço (h).
- "Campos para o Planner": bloco TSV com exatamente este cabeçalho, uma etapa por linha:
  Etapa<TAB>Fase<TAB>Entrega<TAB>Critério de pronto<TAB>Esforço (h)<TAB>Prioridade<TAB>Depende de
- "Teste de capacidade": horas disponíveis, horas necessárias, folga ou déficit.
- "O que eu cortaria primeiro": até 3 itens, com motivo.

REGRAS
- Máximo 12 etapas. Nenhuma etapa sem artefato ou prática verificável.
- Esforço realista para quem está começando, não para especialista.
- Não crie etapa de "estudar mais" sem entrega associada.
- Sem emoji. Sem frase de motivação.
```

---

## Saída esperada

1. Fases que descrevem mudança de estado ("Fundamento → Prática → Portfólio → Mercado").
2. Etapas com entrega e critério de pronto — não com assunto.
3. Bloco TSV para colar em `Plano de Ação`.
4. A conta de capacidade, inclusive quando o resultado é desconfortável.

## Critérios de aceite

- [ ] Toda etapa tem entrega nomeada (arquivo, número, publicação).
- [ ] Todo critério de pronto é verificável por outra pessoa.
- [ ] As Desejáveis podem ser cortadas sem inviabilizar o objetivo.
- [ ] O somatório de esforço aparece explicitamente.
- [ ] Se o plano não cabe, a IA disse isso — e não escondeu o déficit.

## Por que a instrução é assim

| Escolha | Motivo |
|---|---|
| Prioridade com teste de corte | Sem isso a IA classifica 100% como "alta prioridade" e o plano vira lista de desejos. |
| Esforço em horas inteiras | Estimativa em "semanas" esconde a conta e o plano estoura. |
| Exigir a conta de capacidade na resposta | Foi o ajuste que mais mudou o resultado: obriga a IA a confrontar plano e rotina. |
| Proibir etapa sem artefato | Evita plano de "assistir aula", que não gera evidência de progresso. |
| Máximo 12 etapas | Acima disso o plano é abandonado na terceira semana. |

## Como testar em 2 minutos

1. Rode com a capacidade **subestimada** de propósito.
2. A resposta deve acusar o déficit e sugerir corte — se ela disser que cabe, a instrução está fraca.
3. Confira se a soma das horas bate com a soma dos itens do TSV.
