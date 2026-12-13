# Bússola

**Assistente de planejamento com Notion + IA.** Um Planner de cinco bases e seis habilidades que transformam um objetivo vago em plano executável — e acompanham a execução até o fim, ou até a hora de mudar de rota.

> Projeto final da trilha **Santander — Criando seu agente de IA** (DIO).
> Todos os dados deste repositório são **fictícios**. A personagem da demonstração, Marina Alves, não existe.

---

## O que tem aqui

| Se você quer… | Vá para |
|---|---|
| Entender o método em 5 minutos | este README |
| Montar o Planner no Notion | [`docs/guia-de-montagem-no-notion.md`](docs/guia-de-montagem-no-notion.md) |
| Copiar as instruções das habilidades | [`habilidades/`](habilidades/) |
| Instalar o assistente no ChatGPT | [`gpt/instrucoes-do-assistente.md`](gpt/instrucoes-do-assistente.md) |
| Ver o método rodando com um caso completo | [`demonstracao/caso-marina-transicao-para-dados.md`](demonstracao/caso-marina-transicao-para-dados.md) |
| Importar dados de exemplo | [`notion/`](notion/) |
| Conferir o que falta para entregar | [`docs/checklist-de-entrega.md`](docs/checklist-de-entrega.md) |

---

## O problema e o diferencial

### O problema

Quase todo mundo que planeja um objetivo comete o mesmo erro: planeja com base no que **gostaria** de ter de tempo, e não no que **tem**. O resultado tem três sintomas conhecidos:

| Sintoma | Como aparece | Causa real |
|---|---|---|
| **Plano de gaveta** | Fica bonito no papel e é abandonado na terceira semana | Não foi dimensionado pela rotina |
| **Plano otimista** | Tem 20 etapas, todas prioritárias | Nenhuma prioridade foi testada, então nenhuma pode ser cortada |
| **Plano órfão** | Anda enquanto a motivação dura, para quando o primeiro obstáculo aparece | Obstáculo não tem sinal de alerta nem reação decidida |

A IA agrava isso quando é usada como geradora de listas: ela produz planos plausíveis, genéricos e otimistas, porque não tem acesso ao seu tempo real e não é obrigada a confrontar o plano com a agenda.

### O diferencial do Bússola

1. **A capacidade vem antes do plano.** A H3 calcula horas reais (janelas − 20% de imprevisto) e a H2 usa esse número como teto. Plano que não cabe é dito na cara, com a conta na tela.
2. **Prioridade é testável.** Toda etapa recebe `Essencial`, `Desejável` ou `Opcional`, sob a pergunta: *cortando as duas últimas, o objetivo continua alcançável?* Se sim, elas podem sair.
3. **Cada obstáculo tem gatilho e reação.** Não é lista de riscos: é `sinal de alerta` + `Se <sinal>, então <ação>`, decidido com calma, antes de o problema chegar.
4. **A revisão decide uma coisa só.** Cinco decisões fechadas (Manter, Ajustar escopo, Reajustar rotina, Pausar, Encerrar). "Vou tentar melhorar" não é uma delas.
5. **Existe uma habilidade para quando o plano quebra** (H6), com três rotas e custo declarado — em vez de recomeçar do zero ou fingir que está tudo bem.
6. **A IA escreve no formato do Planner.** Toda resposta termina em TSV com o cabeçalho igual ao nome das propriedades no Notion. É o que separa "texto bonito no chat" de "dado que entra no sistema".

**Para quem serve:** quem tem um objetivo com prazo e restrição real — estudo, carreira, negócio, saúde, finanças.
**Para quem não serve:** quem quer uma lista de tarefas ou um app de hábitos. O Bússola é para objetivos grandes o suficiente para precisar de plano.

---

## Recursos usados e por que

| Recurso | Onde | Por que este, e não outro |
|---|---|---|
| **Bancos de dados relacionais** | Notion | Cada base tem um papel; a relação é o que impede a rotina de virar lista solta de "coisas a fazer" |
| **Relações (5)** | Notion | `Objetivos` centraliza; o mesmo obstáculo aparece na revisão e no objetivo sem duplicação |
| **Rollups + fórmulas** | Notion | `% concluído`, `Dias restantes`, `Risco` e `Adesão` saem calculados — a decisão da semana não depende de sensação |
| **Visões (tabela, board)** | Notion | Uma visão por momento de uso: *Agora* para executar, *Semana* para abrir no domingo, *Risco* para vigiar |
| **Notion AI (Ask AI)** | Notion | Rodar a habilidade sem sair do lugar onde os dados estão |
| **GPT personalizado** | ChatGPT | As seis instruções ficam salvas com base de conhecimento; você não repete prompt |
| **Projetos do ChatGPT** | ChatGPT | Alternativa para separar um projeto por objetivo, quando o GPT personalizado não está disponível na conta |
| **Conector do Notion** (evolução) | ChatGPT | Ler o Planner direto, sem copiar e colar — a revisão semanal agendada |
| **Markdown + Git** | GitHub | O método é texto versionado: dá para comparar versões da instrução e ver o que melhorou |

**Por que Notion e ChatGPT juntos:** o Notion guarda **estado** (o que foi decidido, o que foi feito, o que mudou); o ChatGPT faz **raciocínio sob demanda** (diagnosticar, comparar, propor). O Planner sozinho não pensa; o chat sozinho não lembra. O Bússola usa cada um no que ele é melhor.

> No plano gratuito do Notion, a IA tem limite de uso. Por isso o método é desenhado para **uma chamada detalhada por habilidade**, nunca várias mensagens curtas. Quando o limite aperta, rode no ChatGPT e cole o resultado no Planner — o Planner é o destino, não precisa ser o cérebro.

---

## Estrutura do Planner

![Diagrama das cinco bases do Planner e suas relações](imagens/estrutura-do-planner.svg)

### As cinco bases

| Base | Papel | A pergunta que ela responde |
|---|---|---|
| **Objetivos** | O centro. Guarda o alvo, o critério de sucesso e a saúde do plano | "O que eu quero, até quando, e como sei que estou no caminho?" |
| **Plano de Ação** | Etapas com entrega, esforço e prioridade | "Quais entregas levam até lá e quanto custam em horas?" |
| **Rotina** | Blocos de tempo semanais ligados às etapas | "Onde isso cabe na minha semana real?" |
| **Obstáculos** | Riscos com sinal de alerta e alternativa | "O que vai furar, como eu percebo e o que eu faço?" |
| **Acompanhamento** | Revisões semanais com números e decisão | "O que aconteceu e o que muda na semana que vem?" |

### Propriedades que fazem diferença

| Propriedade | Base | Tipo | Por que existe |
|---|---|---|---|
| `Resultado observável` + `Critério de sucesso` | Objetivos | Texto | Separa "quero melhorar" de "quero X, verificável por Y" |
| `Confiança` | Objetivos | Select | Semáforo de clareza: objetivo com confiança Baixa não deveria estar Ativo |
| `Prioridade` | Plano de Ação | Select | Permite cortar sem destruir o plano |
| `Critério de pronto` | Plano de Ação | Texto | Impede etapa "concluída" por sensação |
| `Depende de` | Plano de Ação | Relação (self) | Evita começar projeto antes de saber o fundamento |
| `Status` por bloco | Rotina | Select | É o que permite calcular horas realizadas sem confiar na memória |
| `Risco` = prob. × impacto | Obstáculos | Fórmula | Ordena o que vigiar; impede 7 riscos com a mesma urgência |
| `Adesão` = realizado ÷ planejado | Acompanhamento | Fórmula | Transforma a revisão em dado, não em desabafo |
| `Decisão` | Acompanhamento | Select | Força uma escolha entre cinco, em vez de "tentar mais" |

### Relações

```text
Objetivos ──1:N──> Plano de Ação ──1:N──> Rotina
    │                                        │
    └──1:N──> Obstáculos ──1:N──> Acompanhamento
                         └──────────┘
              (obstáculo acionado na revisão)
```

- `Objetivos` → `Plano de Ação` (1:N) — todo plano pertence a um objetivo.
- `Plano de Ação` → `Rotina` (1:N) — todo bloco atende uma etapa.
- `Objetivos` → `Obstáculos` (1:N) — risco é sempre risco **de** algo.
- `Obstáculos` → `Acompanhamento` (1:N) — a revisão registra qual alternativa foi usada; obstáculo acionado 2 semanas seguidas é sinal de alternativa falha.
- `Plano de Ação` → `Plano de Ação` (self) — dependência entre etapas.

### Fórmulas principais

```text
Concluída?      (Plano de Ação)  if(prop("Status") == "Concluído", 1, 0)
% concluído     (Objetivos)      Etapas concluídas ÷ Etapas   [rollup]
Dias restantes  (Objetivos)      dateBetween(prop("Prazo-alvo"), now(), "days")
Risco           (Obstáculos)     probabilidade × impacto (1 a 9)
Adesão          (Acompanhamento) horas realizadas ÷ horas planejadas
```

Passo a passo com todos os tipos de propriedade: [`docs/guia-de-montagem-no-notion.md`](docs/guia-de-montagem-no-notion.md).

---

## As seis habilidades

![Ciclo das seis habilidades](imagens/ciclo-das-habilidades.svg)

Cada habilidade tem um arquivo próprio, com instrução completa, critérios de aceite e como testar: [`habilidades/`](habilidades/).

| # | Habilidade | O que faz | Base que alimenta |
|---|---|---|---|
| **H1** | Esclarecer e registrar o objetivo | Converte frase vaga em resultado observável + prazo + critério, e classifica a confiança | `Objetivos` |
| **H2** | Transformar o objetivo em plano de ação | 3–4 fases, até 12 etapas com entrega, critério de pronto, horas e prioridade; testa se cabe | `Plano de Ação` |
| **H3** | Adaptar o plano à rotina | Calcula capacidade real (−20%), propõe no máximo 3 blocos fixos e a regra do mínimo viável | `Rotina` |
| **H4** | Antecipar obstáculos e definir alternativas | 5–7 riscos com sinal de alerta e alternativa `se/então`; prioriza por prob. × impacto | `Obstáculos` |
| **H5** | Revisar o progresso | Compara planejado × realizado, escolhe uma decisão entre cinco e define um próximo passo com data | `Acompanhamento` |
| **H6** | Recalcular a rota *(extra)* | Diagnostica a causa da quebra e oferece 3 rotas com custo — a etapa que a trilha não cobre | `Objetivos` + `Acompanhamento` |

### H1 · Esclarecer e registrar o objetivo

**O que faz:** faz no máximo 5 perguntas (só sobre o que falta), reescreve o objetivo com resultado observável, prazo e critério de sucesso, diagnostica se ele é vago ou grande demais e devolve os campos prontos para o Notion. Termina apontando a próxima habilidade.

**Por que o limite de 5 perguntas:** a primeira versão fazia 8–10 e virava interrogatório. Cinco é o ponto em que você ainda responde.

<details>
<summary>Ver a instrução completa</summary>

```text
Você é meu assistente de planejamento. Vamos executar a HABILIDADE 1 — Esclarecer e registrar o objetivo.

BLOCO DE CONTEXTO
Objetivo declarado: "{{frase vaga, como eu disse}}"
Prazo desejado: {{data ou "não defini"}}
Ponto de partida: {{o que já sei, tenho ou faço hoje}}
Restrições: {{horas por semana, dinheiro, energia, apoio}}
Critério de sucesso: {{como eu saberia que deu certo, ou "não sei"}}

TAREFA
1. Liste no máximo 5 perguntas de esclarecimento, apenas sobre o que falta. Não repita o que já está no contexto.
2. Reescreva o objetivo em uma frase com: resultado observável + prazo + critério de sucesso.
3. Diga se o objetivo é vago, grande demais ou já está pronto, e o que fazer em cada caso.
4. Classifique a confiança do objetivo (Alta, Média, Baixa) e justifique em uma linha.
5. Preencha os campos do Planner no formato de saída.

FORMATO DE SAÍDA
- "Objetivo reescrito": 1 frase.
- "Diagnóstico": até 3 bullets (clareza, tamanho, mensurabilidade).
- "Campos para o Planner": bloco TSV com exatamente este cabeçalho e uma linha de dados:
  Objetivo<TAB>Tipo<TAB>Resultado observável<TAB>Critério de sucesso<TAB>Prazo-alvo<TAB>Ponto de partida<TAB>Restrições<TAB>Horizonte<TAB>Confiança
- "Premissas": o que você assumiu quando eu não informei.
- "Próximo passo": qual habilidade usar agora (H2, ou repetir H1 com as respostas).

REGRAS
- Não invente números, datas ou fatos meus. Se faltar, marque PREMISSA.
- Datas no formato AAAA-MM-DD.
- Não proponha plano de ação nesta etapa: só o objetivo.
- Sem emoji. Máximo 350 palavras fora da tabela.
```

</details>

### H2 · Transformar o objetivo em plano de ação

**O que faz:** organiza o caminho em 3–4 fases, escreve até 12 etapas com entrega concreta e critério de pronto, estima horas, classifica prioridade e **testa a capacidade** — mostrando disponível, necessário, folga ou déficit. Se não couber, diz o que cortar primeiro.

**O ajuste que mais mudou o resultado:** exigir a conta de capacidade dentro da resposta. Sem isso, a IA entrega um plano de 200h para quem tem 60h e chama de "possível".

<details>
<summary>Ver a instrução completa</summary>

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

</details>

### H3 · Adaptar o plano à rotina

**O que faz:** pega as janelas de tempo reais, desconta 20% de imprevisto, propõe no máximo 3 blocos fixos de 45–90 min, liga cada bloco a uma etapa e define a **regra do mínimo viável** — o que conta como semana cumprida mesmo no pior cenário.

**O que ela se recusa a fazer:** encaixar horas que você não tem. Se a capacidade real for menor que o plano, a resposta manda voltar à H2 e cortar escopo.

<details>
<summary>Ver a instrução completa</summary>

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

</details>

### H4 · Antecipar obstáculos e definir alternativas

**O que faz:** lista de 5 a 7 obstáculos **específicos do seu contexto** (proibido "falta de tempo" e "falta de foco"), cada um com categoria, probabilidade, impacto, risco calculado, sinal de alerta observável e alternativa `Se <sinal>, então <ação>`. Fecha dizendo qual atacar primeiro.

**Por que o sinal de alerta é obrigatório:** sem gatilho, a alternativa nunca é lembrada — você só se lembra dela quando já está dentro do problema.

<details>
<summary>Ver a instrução completa</summary>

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

</details>

### H5 · Revisar o progresso

**O que faz:** compara planejado × realizado, calcula o desvio, diz o que funcionou e o que travou com base nos números, faz no máximo 3 perguntas e escolhe **uma** decisão entre cinco — Manter, Ajustar escopo, Reajustar rotina, Pausar, Encerrar. Termina com um único próximo passo datado.

**Regra extra:** se o mesmo obstáculo foi acionado duas semanas seguidas, a IA avisa que a alternativa atual não está funcionando e propõe troca.

<details>
<summary>Ver a instrução completa</summary>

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

</details>

### H6 · Recalcular a rota *(habilidade extra)*

**O que faz:** quando o plano quebra de verdade — duas revisões seguidas com o mesmo problema, adesão abaixo de 50% por três semanas, etapa bloqueada há um mês — diagnostica a causa (escopo, rotina, método ou contexto), apresenta **exatamente três rotas** com custo declarado e recomenda uma. Gera um registro de decisão datado.

**Por que existe:** as cinco habilidades da trilha cobrem planejar e revisar. Nenhuma cobre o momento em que o plano deixa de ser viável. Sem essa etapa, o padrão é abandonar o objetivo — ou pior, fingir que ainda está de pé.

<details>
<summary>Ver a instrução completa</summary>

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

</details>

---

## As instruções aplicadas

### A anatomia de cada instrução

Todas as seis seguem a mesma estrutura — é isso que faz a IA parar de improvisar:

| Bloco | Função |
|---|---|
| `BLOCO DE CONTEXTO` | Os dados do Planner, no mesmo vocabulário nas seis habilidades |
| `TAREFA` | Passos numerados, um por decisão |
| `FORMATO DE SAÍDA` | Seções nomeadas + TSV com cabeçalho fixo |
| `REGRAS` | O que a IA **não** pode fazer (inventar, elogiar, encaixar hora inexistente) |

### O contrato de saída

Toda habilidade termina com um bloco TSV cujo cabeçalho é idêntico ao nome das propriedades no Notion:

```text
Etapa	Fase	Entrega	Critério de pronto	Esforço (h)	Prioridade	Depende de
```

**Por que TSV:** colando valores separados por tabulação na visualização de tabela de um banco no Notion, cada linha vira uma página. Tabela Markdown vira uma tabela comum — bonita e inútil para acompanhar.

**Se o TSV não colar** (varia por navegador e versão do Notion): copie a tabela Markdown e crie as linhas manualmente. O contrato vale pela consistência dos nomes, não pelo formato.

### As cinco regras que se repetem

1. **Uma chamada por habilidade.** No plano gratuito a IA tem limite; pedido detalhado gasta menos que cinco mensagens curtas.
2. **Nunca inventar dado.** Faltou? A IA escreve `PREMISSA` e segue com a hipótese conservadora.
3. **Sem emoji e com teto de palavras.** O que vai para o Planner precisa ser curto.
4. **Uma decisão por vez.** A habilidade que decide escolhe uma coisa só.
5. **A resposta tem que passar nos critérios de aceite.** Se não passar, corrija com uma frase objetiva antes de mexer na instrução.

### Onde as instruções ficam instaladas

| Forma | Onde | Vantagem |
|---|---|---|
| **Custom GPT "Bússola"** | ChatGPT | Instrução do sistema + 6 habilidades na base de conhecimento; não repete prompt |
| **Páginas no Notion** | Notion | Roda com Ask AI ao lado dos dados |
| **Arquivos deste repositório** | Qualquer IA | Portátil: Claude, Gemini, Copilot — a instrução é texto |

Instalação detalhada: [`gpt/instrucoes-do-assistente.md`](gpt/instrucoes-do-assistente.md).

---

## Demonstração prática

**Caso:** Marina Alves (fictícia), 27 anos, analista administrativa, quer "migrar para a área de dados". Acha que tem 20h livres por semana. Não tem SQL, não tem portfólio, não tem prazo.

**O que aconteceu, em ordem:**

| Etapa | Entrada | Saída que importa |
|---|---|---|
| **H1** | "Quero migrar para a área de dados" | Objetivo com cargo, data (14/03/2027) e 3 critérios verificáveis. `Confiança = Média` |
| **H2** | Objetivo + capacidade estimada | 4 fases, 10 etapas, **104h essenciais** e 24h desejáveis; folga de só 4h |
| **H3** | Rotina real | **20h declaradas viraram 5h30 reais** (7h de janelas − 20%). 3 blocos fixos + revisão |
| **H4** | Plano + rotina | 5 riscos com sinal e se/então; o mais caro é travar em Python (risco 9) |
| **H5** | Semana 4: 5h30 planejadas, 3h realizadas | Adesão 55% → decisão **Reajustar rotina** (não cortar escopo) |
| **H6** | Semana 9: 3 semanas a 61% | Diagnóstico **ROTINA**; 3 rotas com custo; recomendação: rota C |

### Trecho 1 — a H1 respondendo

> **Objetivo reescrito:** Conseguir a primeira vaga como Analista de Dados, em empresa de médio porte ou maior, até 14/03/2027.
>
> **Diagnóstico:** o pedido original não tinha cargo, prazo nem critério; agora tem os três. Cabe em 26 semanas, mas só se a carga real for honesta. "Conseguir a vaga" é verificável por contrato assinado.
>
> **Premissas:** cargo definido como Analista de Dados; aceita júnior com redução salarial; R$ 150/mês é teto, não meta.
>
> **Próximo passo:** H2 — com o objetivo definido e a capacidade ainda não validada.

### Trecho 2 — a H5 respondendo (semana 4)

> **Semana em números:** planejado 5h30 | realizado 3h00 | desvio −2h30 (55% de adesão). Etapa 1 concluída (SQL); etapa 2 em andamento (1 de 10 análises).
>
> **O que funcionou:** a quinta rendeu mesmo numa semana pesada — o bloco âncora cumpriu o papel.
> **O que travou:** o fechamento de mês consumiu a terça e parte do sábado.
>
> **Decisão:** **Reajustar rotina** — as horas existem, a semana é que mudou. O plano tem folga de 4h e o gargalo é o dia, não o tamanho.
>
> **Próximo passo único:** mover a terça para sábado 11h e fechar as 10 análises até 25/10.

**Por que "Reajustar rotina" e não "Ajustar escopo":** a adesão caiu por um evento externo, não porque o plano é grande. Cortar escopo ali seria reagir ao sintoma errado — e é exatamente o tipo de decisão que a H5 existe para impedir.

Demonstração completa, com as seis saídas e os TSVs: [`demonstracao/caso-marina-transicao-para-dados.md`](demonstracao/caso-marina-transicao-para-dados.md).

---

## Evidências

### Diagramas do método (prontos)

| Estrutura do Planner | Ciclo das habilidades |
|---|---|
| ![Cinco bases do Planner e relações](imagens/estrutura-do-planner.svg) | ![Ciclo das seis habilidades](imagens/ciclo-das-habilidades.svg) |

### Prints do Planner e da IA (a capturar)

Os prints são a evidência que mais pesa. O roteiro completo — o que enquadrar, como evitar dado pessoal e como nomear os arquivos — está em [`docs/registro-de-testes.md`](docs/registro-de-testes.md#parte-2--roteiro-de-captura-30-minutos).

| Print | Arquivo | Mostra |
|---|---|---|
| Objetivos | `imagens/planner-objetivos.png` | `% concluído`, `Dias restantes`, `Confiança` |
| Plano de ação | `imagens/planner-plano-de-acao.png` | Board por fase, com entregas |
| Rotina | `imagens/planner-rotina.png` | Blocos da semana por dia |
| Obstáculos | `imagens/planner-obstaculos.png` | Matriz de risco ordenada |
| Acompanhamento | `imagens/planner-acompanhamento.png` | Histórico de revisões e adesão |
| H1 respondendo | `imagens/h1-resposta.png` | Objetivo reescrito + TSV |
| H5 respondendo | `imagens/h5-resposta.png` | Semana em números + decisão |

Ao capturar com esses nomes, basta colar o bloco de imagens (disponível em [`docs/registro-de-testes.md`](docs/registro-de-testes.md#images-para-colar-no-readme)) na seção acima.

> **Transparência:** este repositório traz o método, as instruções testáveis e a demonstração no formato contratado. Os prints precisam sair da sua conta do Notion e do seu chat, com os dados fictícios da Marina — nenhuma imagem deste repositório simula uma captura de tela real.

---

## Como reproduzir em 6 passos

| # | Passo | Tempo |
|---|---|---|
| 1 | Crie a página **Bússola** no Notion e os 5 bancos seguindo o [guia](docs/guia-de-montagem-no-notion.md) | 30–40 min |
| 2 | Importe os CSVs de [`notion/`](notion/) para ver o Planner populado | 5 min |
| 3 | Instale as instruções: Custom GPT no ChatGPT ou páginas no Notion | 10 min |
| 4 | Rode a H1 com um objetivo vago e compare com os [critérios de aceite](habilidades/h1-esclarecer-e-registrar-o-objetivo.md#critérios-de-aceite) | 5 min |
| 5 | Rode H2 → H3 → H4 com o mesmo objetivo e cole os TSVs no Planner | 15 min |
| 6 | Abra a revisão no domingo (H5) e use a H6 se o desvio repetir | semanal |

**Atalho:** se você só quer ver o método funcionando, pule o passo 1 e leia a [demonstração](demonstracao/caso-marina-transicao-para-dados.md) com os CSVs abertos ao lado.

---

## Decisões de projeto e o que foi ajustado

| Problema encontrado | Ajuste na instrução | Efeito |
|---|---|---|
| A IA fazia 8–10 perguntas na H1 | Teto de 5 perguntas, só sobre o que falta | A conversa deixa de ser interrogatório |
| Objetivo reescrito com "buscar", "me dedicar" | Exigir resultado observável + critério verificável | O objetivo passa a ser verificável por terceiros |
| Plano com 20 etapas e tudo "alta prioridade" | Teto de 12 + teste de corte das Desejáveis | O plano passa a ter o que cortar |
| Plano de 200h para 60h disponíveis | Conta de capacidade obrigatória na resposta | O déficit aparece antes de você começar |
| Rotina com horários que não existem | Proibir bloco em horário não citado + desconto de 20% | A rotina sobrevive à semana 2 |
| Obstáculos genéricos ("falta de foco") | Proibir termos genéricos; exigir sinal observável | O risco vira gatilho acionável |
| Revisão que elogiava e não decidia | Cinco decisões fechadas, uma só | A revisão termina em ação |
| Replanejar toda semana (fuga disfarçada) | H6 só com gatilho objetivo (2–3 semanas de desvio) | Replanejar deixa de ser procrastinação |

O registro dos seus próprios testes (data, resultado, ajuste) fica em [`docs/registro-de-testes.md`](docs/registro-de-testes.md).

---

## Limitações e próximos passos

**Limitações honestas:**

- O método depende de você informar horas reais. Se você mentir na H3, o plano inteiro herda a mentira.
- A IA não sabe o que aconteceu na sua semana; a H5 só funciona com números na entrada.
- O `% concluído` mede etapas, não qualidade — uma etapa pode ser concluída e entregar pouco.
- No plano gratuito do Notion, o limite de IA obriga a rodar uma habilidade por vez; não dá para "conversar" com o assistente.

**Evoluções que fazem sentido:**

- **Revisão semanal agendada** no ChatGPT, lendo os objetivos ativos pelo conector do Notion (instrução pronta em [`gpt/instrucoes-do-assistente.md`](gpt/instrucoes-do-assistente.md#automação-de-revisão-semanal-evolução-opcional)).
- **Google Agenda:** transformar os blocos da `Rotina` em eventos recorrentes; a agenda passa a ser a fonte da verdade das horas realizadas.
- **H7 — Negociar o objetivo:** quando o objetivo é de outra pessoa (chefe, cliente), uma habilidade para alinhar escopo e critério antes de planejar.
- **Planner enxuto de 3 bases** (Objetivo, Etapa, Revisão) para objetivos de até 30 dias.

---

## Estrutura do repositório

```text
planner-bussola/
├── README.md                          # este documento
├── habilidades/                        # as 6 instruções, uma por arquivo
│   ├── LEIA-ME.md
│   ├── h1-esclarecer-e-registrar-o-objetivo.md
│   ├── h2-transformar-o-objetivo-em-plano-de-acao.md
│   ├── h3-adaptar-o-plano-a-rotina.md
│   ├── h4-antecipar-obstaculos-e-definir-alternativas.md
│   ├── h5-revisar-o-progresso.md
│   └── h6-recalcular-a-rota.md
├── notion/                             # CSVs para importar + instruções
│   ├── objetivos.csv
│   ├── plano-de-acao.csv
│   ├── rotina.csv
│   ├── obstaculos.csv
│   ├── acompanhamento.csv
│   └── LEIA-ME.md
├── gpt/
│   └── instrucoes-do-assistente.md     # instrução do sistema + instalação
├── demonstracao/
│   └── caso-marina-transicao-para-dados.md
├── docs/
│   ├── guia-de-montagem-no-notion.md
│   ├── registro-de-testes.md
│   └── checklist-de-entrega.md
└── imagens/
    ├── estrutura-do-planner.svg
    ├── ciclo-das-habilidades.svg
    └── LEIA-ME.md
```

---

## Publicar no GitHub

```bash
# na pasta do projeto
git init
git add .
git commit -m "Bússola: assistente de planejamento com Notion e IA"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/planner-bussola.git
git push -u origin main
```

Antes de enviar o link, confira:

- [ ] Repositório **público** e abrindo em janela anônima
- [ ] Nome em minúsculas, sem acento (`planner-bussola`, não `Planner Bússola`)
- [ ] Link enviado é o do **repositório**, não o de um arquivo
- [ ] Prints adicionados em `imagens/` e sem dado pessoal
- [ ] Nenhuma imagem citada quebrada

Checklist completo: [`docs/checklist-de-entrega.md`](docs/checklist-de-entrega.md).

---

## Contexto

Projeto final da trilha **Santander — Criando seu agente de IA**, da [DIO](https://www.dio.me/), com o método de planejamento da Expert Elidiana adaptado para cinco bases relacionadas, seis habilidades e um contrato de saída que liga a IA ao Planner.

Todo o conteúdo é fictício e pode ser reutilizado como base para o seu próprio assistente.
