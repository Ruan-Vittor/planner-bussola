# Demonstração · Marina quer migrar para Análise de Dados

> **Dados 100% fictícios.** Marina Alves, o banco onde ela trabalha, os números e as datas não existem. O objetivo aqui é mostrar o método rodando de ponta a ponta: da frase vaga ao plano em execução, com uma semana que dá errado no meio.
>
> **Sobre as saídas:** os blocos abaixo reproduzem o formato que as habilidades entregam (mesmo cabeçalho, mesmos campos, mesma lógica). Ao rodar com o seu contexto, a resposta vem com os seus números — e os prints dessa execução vão na seção *Evidências* do README.

---

## Quem é a personagem

| | |
|---|---|
| **Nome** | Marina Alves (fictícia), 27 anos |
| **Trabalho** | Analista administrativa em um banco, São Paulo |
| **Rotina** | Trabalha 9h–18h, 1h de deslocamento, ajuda os pais à noite |
| **Objetivo declarado** | "Quero migrar para a área de dados" |
| **O que já tem** | Excel avançado, relatórios manuais, nenhum SQL, nenhum projeto público |
| **O que ela acha que tem** | 20 horas livres por semana |

O objetivo, como está, não permite planejar nada: não tem prazo, não tem resultado observável, não tem critério de sucesso. É exatamente aqui que o assistente começa.

---

## H1 · Esclarecer e registrar o objetivo

**Entrada enviada** (frase vaga + contexto):

```text
Objetivo declarado: "Quero migrar para a área de dados"
Prazo desejado: não defini
Ponto de partida: Excel avançado, relatórios manuais, nenhum SQL, nenhum projeto público
Restrições: acho que tenho 20h/semana; orçamento de R$ 150/mês
Critério de sucesso: não sei
```

**Perguntas que a IA devolveu** (5, só sobre o que faltava):

1. Migrar para dados significa qual cargo: analista, engenheiro, cientista ou BI?
2. Em quanto tempo você precisa estar empregada nessa área?
3. Você aceita começar como júnior, com possível redução salarial?
4. Tem alguma restrição de horário que não pode ser mexida (filhos, cuidado com familiares)?
5. O que faria você dizer "consegui" — a vaga, o primeiro projeto publicado, ou os dois?

**Depois das respostas:**

```text
Objetivo reescrito
Conseguir a primeira vaga como Analista de Dados, em empresa de médio porte ou maior, até 14/03/2027.

Diagnóstico
- Clareza: o pedido original não tinha cargo, prazo nem critério; agora tem os três.
- Tamanho: cabe em 26 semanas, mas só se a carga real for honesta (ver H3).
- Mensurabilidade: "conseguir a vaga" é verificável por contrato assinado; o critério de sucesso soma 3 evidências.

Campos para o Planner
Objetivo<TAB>Tipo<TAB>Resultado observável<TAB>Critério de sucesso<TAB>Prazo-alvo<TAB>Ponto de partida<TAB>Restrições<TAB>Horizonte<TAB>Confiança
Conseguir a primeira vaga como Analista de Dados<TAB>Carreira<TAB>Contrato assinado como Analista de Dados em empresa de médio porte ou maior<TAB>Aprovação em processo seletivo + 3 projetos públicos + 1 entrevista técnica concluída<TAB>2027-03-14<TAB>Analista administrativa, planilhas avançadas, sem SQL nem Python, sem portfólio<TAB>5h30/semana reais; R$ 150/mês<TAB>180 dias<TAB>Média

Premissas
- Cargo definido como Analista de Dados (resposta 1).
- Aceita júnior com redução salarial (resposta 3).
- Orçamento de R$ 150/mês é teto, não meta de gasto.

Próximo passo
H2 — com o objetivo definido e a capacidade ainda não validada.
```

**O que mudou na prática:** "migrar para dados" virou um alvo com data, cargo e três evidências verificáveis. O campo `Confiança` entrou como **Média**, porque a capacidade de 20h/semana ainda era uma crença — e a H3 ia derrubar isso.

**Registro no Planner:** 1 linha em `Objetivos`, `Status = Ativo`.

---

## H2 · Transformar o objetivo em plano de ação

**Saída — plano em fases:**

| Fase | O que muda | Etapas | Esforço |
|---|---|---|---|
| **Fundamento** (sem 1–9) | Sair de "não sei SQL" para "sei responder pergunta com dado" | SQL, Estatística, Python/pandas | 46h |
| **Prática** (sem 8–14) | Sair de exercício para projeto com pergunta própria | 3 projetos guiados, dashboard | 36h |
| **Portfólio** (sem 12–20) | Sair de repositório solto para evidência legível | Projeto autoral, README + LinkedIn | 26h |
| **Mercado** (sem 18–24) | Sair de invisível para candidata com retorno | 30 candidaturas, simulação, networking | 20h |

**Etapas com entrega e critério de pronto** (10 etapas, conforme `plano-de-acao.csv`):

| # | Etapa | Fase | Entrega | Critério de pronto | h | Prioridade |
|---|---|---|---|---|---|---|
| 1 | SQL: filtros, joins, agregações | Fundamento | 40 exercícios resolvidos | 8 de 10 exercícios novos sem consultar resposta | 16 | Essencial |
| 2 | Estatística descritiva aplicada | Fundamento | Caderno com 10 análises | Explicar média × mediana com exemplo em que a média engana | 10 | Essencial |
| 3 | Python para dados (pandas) | Fundamento | 3 notebooks | Limpar base suja de ponta a ponta sem copiar código | 20 | Essencial |
| 4 | Três projetos guiados | Prática | 3 repositórios com README | Cada projeto com pergunta, base, decisão e gráfico | 24 | Essencial |
| 5 | Projeto autoral ponta a ponta | Portfólio | 1 repositório com base pública | Pergunta própria respondida + recomendação em 5 linhas | 20 | Essencial |
| 6 | Reposicionar README e LinkedIn | Portfólio | Perfil orientado a problema | Recrutador entende em 30 segundos o que ela faz | 6 | Essencial |
| 7 | Dashboard em Power BI | Prática | 1 dashboard publicado | Responde 3 perguntas de negócio no navegador | 12 | Desejável |
| 8 | 30 candidaturas rastreadas | Mercado | Planilha com 30 envios | Cada candidatura com data e próximo passo | 8 | Essencial |
| 9 | Simulação de entrevista técnica | Mercado | 3 simulações gravadas | 10 perguntas de SQL sem travar 10 segundos | 6 | Desejável |
| 10 | 10 conversas de networking | Mercado | 10 conversas registradas | 1 aprendizado + 1 contato por conversa | 6 | Desejável |

**Teste de capacidade (a conta na tela):**

```text
Prazo: 14/09/2026 a 14/03/2027 = 26 semanas
Semanas efetivas: 24 (descontadas 2 semanas de fim de ano e imprevisto)
Capacidade: 24 × 5,5h = 132h
Plano total: 128h  →  folga de 4h (3%)
Essencial: 104h  |  Desejável: 24h  |  Opcional: 0h
```

**Veredito:** cabe, mas sem margem. A ordem de execução passa a ser obrigatória: **as 104h essenciais primeiro**; as 24h desejáveis só entram se a adesão média ficar acima de 80% até a semana 12.

**O que a IA cortaria primeiro:** dashboard em Power BI (12h), simulação de entrevista (6h) e networking (6h) — nessa ordem. Motivo: nenhum dos três impede a candidatura; todos melhoram a conversão.

**Decisão do método:** o plano é executado na ordem das fases, mas as **candidaturas começam na semana 18**, antes do projeto autoral estar perfeito. Sem isso, o portfólio fica pronto depois da janela de contratação.

---

## H3 · Adaptar o plano à rotina

**Entrada:** a rotina real declarada — trabalho 9h–18h, 1h de deslocamento, jantar em família, dorme 23h; janelas: terça e quinta à noite, sábado de manhã, domingo de manhã.

**Capacidade real (o número que derruba a ilusão das 20h):**

```text
Janelas declaradas:
Terça 20:00–21:30   = 1h30
Quinta 20:00–21:30  = 1h30
Sábado 09:00–12:00  = 3h00
Domingo 10:00–11:00 = 1h00
Total bruto          = 7h00
Desconto de 20% (imprevisto, cansaço, vida) = 1h24
Capacidade real      = 5h36  →  adotado 5h30 por semana
```

**Rotina proposta:**

| Dia | Horário | Duração | Bloco | Etapa | Energia |
|---|---|---|---|---|---|
| Terça | 20:00 | 90 min | Estudo focado | Etapa 2 — Estatística | Média |
| Quinta | 20:00 | 90 min | Prática | Etapa 2 — Estatística | Média |
| Sábado | 09:00 | 90 min | Estudo focado (bloco profundo) | Etapa 2 — Estatística | Alta |
| Domingo | 10:00 | 60 min | Revisão da semana (H5) | — | Baixa |
| Quarta | 07:00 | 30 min | Leitura leve (opcional) | — | Baixa |

**Composição:** 3 blocos fixos de estudo (terça, quinta, sábado) + 1 bloco obrigatório de revisão (domingo) + 1 opcional de 30 min. A revisão e o opcional não contam como carga de estudo — por isso não violam o teto de 3 blocos fixos.

**Regra do mínimo viável:** *semana cumprida = 2 dos 3 blocos fixos feitos. Um bloco + a revisão de domingo já mantém o plano vivo.*

**Conflito provável:** fechamento de mês no banco come as noites de terça e quinta. Solução: terça vira bloco espelho de 45 min no sábado; a quinta é preservada como âncora.

**O que a H3 recusou fazer:** encaixar as 20h declaradas. A IA poderia ter distribuído 20h na semana e produzido um plano bonito e inexequível — a instrução proíbe horário não declarado justamente para isso.

---

## H4 · Antecipar obstáculos e definir alternativas

**Leitura de risco:** o obstáculo **mais provável** é o fechamento de mês (Alta × Médio = 6); o **mais caro** é travar em Python (Alta × Alto = 9), porque interrompe a fase inteira.

| Obstáculo | Categoria | Prob. | Impacto | Risco | Sinal de alerta | Alternativa (se/então) |
|---|---|---|---|---|---|---|
| Fechamento de mês come as noites | Tempo | Alta | Médio | 6 | Duas semanas sem cumprir a terça | Se houver fechamento, então move a terça para sábado 11h e reduz a meta da semana pela metade |
| Travar em exercício de Python > 3 dias | Conhecimento | Alta | Alto | 9 | Mesmo erro repetido e vontade de não abrir o editor | Se travar 2 sessões no mesmo exercício, então pega a solução comentada, recria do zero e segue |
| Perfeccionismo adia a publicação | Motivação | Média | Alto | 6 | Reescrevendo o README pela 3ª vez | Se reescrever pela 3ª vez, então publica a versão atual e abre tarefa de melhoria |
| Candidaturas sem retorno | Contexto | Média | Alto | 6 | 20 candidaturas, zero retorno | Se chegar a 20 sem retorno, então pede revisão do currículo a 2 pessoas de dados e troca o texto de apresentação |
| Cansaço derruba a qualidade | Energia | Média | Médio | 4 | Dois blocos pulados + estudo depois das 23h | Se pular 2 blocos, então troca por 20 min de revisão ativa e dorme no horário |

**Primeiro a atacar:** travar em Python (risco 9). Não é o mais provável, é o que mais custa: dois blocos perdidos no mesmo exercício podem virar três semanas de fase.

**Detalhe do método:** o obstáculo "candidaturas sem retorno" é de **contexto** — não é falha dela. Tratá-lo como falha pessoal geraria a alternativa errada ("me esforçar mais"); tratá-lo como contexto gera a alternativa certa ("pedir revisão a quem contrata").

---

## H5 · Revisar o progresso (semana 4)

**Entrada:** 5h30 planejadas, 3h realizadas, etapa 1 concluída, etapa 2 iniciada, terça perdida, energia 2.

**Saída:**

```text
Semana em números
Planejado: 5h30 | Realizado: 3h00 | Desvio: -2h30 (55% de adesão)
Entregas: etapa 1 concluída (SQL) | etapa 2 em andamento (1 de 10 análises)

O que funcionou
A quinta rendeu mesmo numa semana pesada — o bloco âncora cumpriu o papel.

O que travou
O fechamento de mês consumiu a terça e parte do sábado; sem o bloco de terça, a estatística parou.

Decisão
Reajustar rotina — as horas existem, a semana é que mudou. Não é caso de cortar escopo:
o plano tem folga de só 4h e o gargalo é o dia, não o tamanho.

Próximo passo único
Mover a terça para sábado 11h e fechar as 10 análises até 25/10.

Próxima revisão
18/10/2026, domingo, 10h.
```

**Por que "Reajustar rotina" e não "Ajustar escopo":** a diferença é diagnóstica. A adesão caiu por causa de um evento externo (fechamento), não porque o plano é grande demais. Cortar escopo aqui seria reagir ao sintoma errado — e é exatamente o tipo de decisão que a H5 existe para evitar.

**Registro no Planner:** linha na base `Acompanhamento`, obstáculo `Fechamento de mês` com `Status = Acionado` e `Acionamentos = 1`. A rotina ganha duas linhas v2 (terça 45 min + sábado 11h), marcadas como `Planejado`.

---

## H6 · Recalcular a rota (semana 9, quando o padrão aparece)

**Gatilho:** duas revisões seguidas com a mesma decisão (`Reajustar rotina`) e adesão média de 61% nas últimas três semanas — abaixo dos 80% previstos na H2.

**Diagnóstico:** quebrou na **ROTINA**, não no escopo. Evidências: 3 de 9 blocos perdidos sempre no mesmo dia (terça), e as etapas concluídas cumpriram o critério de pronto quando executadas.

| Rota | O que muda | Custo | Risco |
|---|---|---|---|
| **A. Cortar escopo** | Remove dashboard, simulação e networking (−24h) | Perde 3 evidências de conversão | Prazo mantido com portfólio mais fraco |
| **B. Estender prazo** | Move o alvo de 14/03 para 02/05/2027 | +7 semanas de busca de vaga | Janela de contratação pior (fim de ano) |
| **C. Mudar a rotina** | Terça vira 2× 45 min (07:00 e 21:00) + revisão ativa de 30 min no domingo | Mesma carga semanal, exige acordar 40 min mais cedo | Depende de disciplina de manhã |

**Recomendação:** rota **C**. O gargalo é um único dia, não a carga total: 5h30 cabem na semana, mas não cabem todas à noite. A rota A sacrifica conversão de candidatura por um problema que não é de escopo; a B empurra a busca para a pior janela do ano.

**Mudanças no Planner:**

| Etapa | Ação | Prioridade | Esforço (h) |
|---|---|---|---|
| Terça — bloco espelho 45 min (07:00) | Adicionar em `Rotina` | — | — |
| Dashboard em Power BI | Manter, mover para semana 20 | Desejável | 12 |
| Simulação de entrevista | Manter | Desejável | 6 |
| 10 conversas de networking | Manter | Desejável | 6 |

**Registro de decisão:** *Em 16/11/2026, a rota foi alterada para C (mudança de rotina) após 3 semanas com 61% de adesão e perda recorrente do bloco de terça. Escopo e prazo mantidos. Reavaliar na semana 14; se a adesão não passar de 75%, aplicar a rota A.*

---

## O que a demonstração prova

| Habilidade | O que entregou | Evidência no Planner |
|---|---|---|
| H1 | Frase vaga → objetivo com cargo, data e 3 critérios | 1 linha em `Objetivos`, `Confiança = Média` |
| H2 | 4 fases, 10 etapas com entrega, critério e prioridade | 10 linhas em `Plano de Ação`, 104h essenciais |
| H3 | 20h declaradas → 5h30 reais, 3 blocos fixos, mínimo viável | 5 linhas em `Rotina` |
| H4 | 5 obstáculos com sinal de alerta e alternativa decidida | 5 linhas em `Obstáculos`, risco 9 no topo |
| H5 | Revisão de 4 semanas com desvio calculado e 1 decisão | 4 linhas em `Acompanhamento`, adesão média 82% |
| H6 | Diagnóstico com evidência e 3 rotas com custo | 1 registro de decisão, rotina v2 |

**Adesão acumulada das 4 semanas:** 18h realizadas de 22h planejadas = **82%**. Acima do mínimo viável, abaixo do ideal — o que faz o plano ser ajustado em vez de abandonado.

**O que o assistente não fez:** não prometeu que ela vai conseguir a vaga, não inventou dados que ela não forneceu e não trocou escopo sem registrar. O assistente estrutura o plano; a execução continua sendo dela.
