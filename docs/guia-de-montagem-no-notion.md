# Como montar o Planner no Notion

Tempo estimado: **30 a 40 minutos**. Cinco bancos de dados, quatro relações, três rollups e três fórmulas. Funciona no plano gratuito (bancos de dados, relações e rollups estão disponíveis; a IA tem limite de uso).

> **Nomes importam.** O cabeçalho de cada CSV é idêntico ao nome da propriedade no Notion. Se você renomear uma propriedade, renomeie a coluna correspondente na instrução das habilidades — é isso que faz a resposta da IA colar sem ajuste.

---

## Passo 0 · Antes de começar

1. Crie uma página chamada **Bússola**.
2. Dentro dela, crie uma página **Planner** (onde ficam os bancos) e uma página **Habilidades** (onde ficam as instruções).
3. Baixe a pasta `notion/` deste repositório.

---

## Passo 1 · Banco `Objetivos`

Crie uma página com tabela inline chamada **Objetivos** e configure:

| Propriedade | Tipo | Opções / observação |
|---|---|---|
| `Objetivo` | Título | — |
| `Tipo` | Select | Carreira, Estudo, Negócio, Saúde, Finanças, Pessoal |
| `Resultado observável` | Texto | O que existe no mundo quando terminar |
| `Critério de sucesso` | Texto | Como se verifica, sem opinião |
| `Prazo-alvo` | Data | Data final |
| `Ponto de partida` | Texto | O que já existe hoje |
| `Restrições` | Texto | Horas, dinheiro, energia, apoio |
| `Horizonte` | Select | 30 dias, 60 dias, 90 dias, 180 dias |
| `Confiança` | Select | Alta, Média, Baixa |
| `Status` | Select | Esclarecendo, Ativo, Pausado, Concluído, Encerrado |

> `Confiança` é o semáforo de clareza: **Baixa** significa "não sei medir o sucesso ainda" e o objetivo não deveria estar `Ativo`.

---

## Passo 2 · Banco `Plano de Ação`

| Propriedade | Tipo | Opções / observação |
|---|---|---|
| `Etapa` | Título | Verbo + objeto ("SQL para análise") |
| `Fase` | Select | Fundamento, Prática, Portfólio, Mercado |
| `Entrega` | Texto | O artefato que sobra ao final |
| `Critério de pronto` | Texto | Verificável por outra pessoa |
| `Esforço (h)` | Número | Horas inteiras |
| `Prioridade` | Select | Essencial, Desejável, Opcional |
| `Status` | Select | A fazer, Em andamento, Concluído, Bloqueado, Descartado |
| `Data alvo` | Data | — |
| `Objetivo` | Relação → `Objetivos` | Bidirecional (cria `Planos` no outro lado) |
| `Depende de` | Relação → `Plano de Ação` (ele mesmo) | Bidirecional |
| `Concluída?` | Fórmula | `if(prop("Status") == "Concluído", 1, 0)` |

**Por que `Depende de`:** impede começar um projeto de portfólio antes de saber limpar dados. Sem essa relação, a IA propõe etapas em paralelo que você não consegue executar.

---

## Passo 3 · Banco `Rotina`

| Propriedade | Tipo | Opções / observação |
|---|---|---|
| `Bloco` | Título | Nome curto do bloco ("Terça — estudo focado") |
| `Dia` | Select | Segunda … Domingo |
| `Início` | Texto | "20:00" — bloco semanal recorrente não tem data |
| `Duração (min)` | Número | 45 a 90 |
| `Tipo` | Select | Estudo focado, Prática, Revisão |
| `Energia` | Select | Alta, Média, Baixa |
| `Recorrente` | Checkbox | Marque os blocos fixos |
| `Status` | Select | Planejado, Feito, Remarcado, Perdido |
| `Objetivo` | Relação → `Objetivos` | — |
| `Etapa` | Relação → `Plano de Ação` | — |

**Por que `Status` por bloco:** é o que permite calcular horas realizadas na revisão sem depender da memória.

---

## Passo 4 · Banco `Obstáculos`

| Propriedade | Tipo | Opções / observação |
|---|---|---|
| `Obstáculo` | Título | Específico, nunca "falta de tempo" |
| `Categoria` | Select | Tempo, Dinheiro, Energia, Conhecimento, Contexto, Motivação |
| `Probabilidade` | Select | Alta, Média, Baixa |
| `Impacto` | Select | Alto, Médio, Baixo |
| `Risco` | Fórmula | Ver bloco de fórmulas abaixo |
| `Sinal de alerta` | Texto | Como você percebe chegando |
| `Alternativa (se/então)` | Texto | Ação já decidida |
| `Apoio` | Texto | Pessoa, ferramenta, orçamento |
| `Status` | Select | Monitorando, Acionado, Resolvido, Descartado |
| `Acionamentos` | Número | Quantas vezes a alternativa foi usada |
| `Objetivo` | Relação → `Objetivos` | — |

---

## Passo 5 · Banco `Acompanhamento`

| Propriedade | Tipo | Opções / observação |
|---|---|---|
| `Revisão` | Título | "Semana 4" |
| `Data` | Data | Dia da revisão |
| `Horas planejadas` | Número | Soma dos blocos |
| `Horas realizadas` | Número | Soma dos blocos com `Feito` |
| `Adesão` | Fórmula | `if(prop("Horas planejadas") == 0, 0, prop("Horas realizadas") / prop("Horas planejadas"))` — formate como % |
| `O que funcionou` | Texto | Uma linha |
| `O que travou` | Texto | Uma linha |
| `Decisão` | Select | Manter, Ajustar escopo, Reajustar rotina, Pausar, Encerrar |
| `Próximo passo único` | Texto | Verbo + data |
| `Energia (1-5)` | Número | — |
| `Objetivo` | Relação → `Objetivos` | — |
| `Obstáculo acionado` | Relação → `Obstáculos` | — |

---

## Passo 6 · Fórmulas

**`Plano de Ação` → `Concluída?`** (fórmula)

```text
if(prop("Status") == "Concluído", 1, 0)
```

**`Objetivos` → `Etapas`** (rollup)
Relação `Planos` → propriedade `Etapa` → calcular **Contar tudo**.

**`Objetivos` → `Etapas concluídas`** (rollup)
Relação `Planos` → propriedade `Concluída?` → calcular **Soma**.

**`Objetivos` → `% concluído`** (fórmula, formato porcentagem)

```text
if(prop("Etapas") == 0, 0, prop("Etapas concluídas") / prop("Etapas"))
```

**`Objetivos` → `Dias restantes`** (fórmula)

```text
dateBetween(prop("Prazo-alvo"), now(), "days")
```

**`Obstáculos` → `Risco`** (fórmula, 1 a 9)

```text
if(prop("Probabilidade") == "Alta", 3, if(prop("Probabilidade") == "Média", 2, 1))
*
if(prop("Impacto") == "Alto", 3, if(prop("Impacto") == "Médio", 2, 1))
```

**`Obstáculos` → `Faixa de risco`** (fórmula, opcional)

```text
if(prop("Risco") >= 6, "Alto", if(prop("Risco") >= 3, "Médio", "Baixo"))
```

> Escreva `prop("Nome exato da propriedade")`, com acento e espaço, igual ao cabeçalho. Um nome diferente gera erro de propriedade não encontrada.
>
> Se você usa o editor de fórmulas antigo do Notion, `dateBetween`, `now` e `if` têm a mesma lógica, mas a sintaxe pode variar — nesse caso, mantenha as fórmulas e consulte a documentação da sua versão.

---

## Passo 7 · Importar os dados de exemplo

1. Em cada banco, clique em `⋯` → **Merge with CSV** (ou arraste o CSV para dentro da tabela aberta).
2. Confira o mapeamento das colunas: o Notion reconhece pelo nome do cabeçalho.
3. **Relações:** o CSV traz apenas o nome do objetivo/etapa. Se a coluna não for mapeada automaticamente como relação, deixe-a como texto e ligue as relações manualmente — são poucas linhas.
4. Depois do import, ajuste os tipos que o Notion tiver criado como texto.

Ordem recomendada: `Objetivos` → `Plano de Ação` → `Rotina` → `Obstáculos` → `Acompanhamento` (as relações apontam para o que já existe).

---

## Passo 8 · Visões que fazem o Planner ser usado

| Banco | Visão | Configuração | Para quê |
|---|---|---|---|
| `Objetivos` | **Painel** | Tabela com `% concluído`, `Dias restantes`, `Confiança` | Ver a saúde de todos os objetivos |
| `Objetivos` | **Ativos** | Filtro `Status = Ativo` | Foco da semana |
| `Plano de Ação` | **Agora** | Filtro `Status ≠ Concluído`, ordenar por `Data alvo` | O que fazer em seguida |
| `Plano de Ação` | **Por fase** | Board agrupado por `Fase` | Ver o caminho inteiro |
| `Rotina` | **Semana** | Board agrupado por `Dia`, filtro `Recorrente = marcado` | Abrir no domingo |
| `Obstáculos` | **Risco** | Tabela ordenada por `Risco` desc, filtro `Status = Monitorando` | Saber o que vigiar |
| `Acompanhamento` | **Histórico** | Tabela ordenada por `Data` desc | Ver tendência de adesão |

---

## Passo 9 · Página de habilidades dentro do Notion

Crie uma página por habilidade em **Habilidades**, com:

1. O nome (ex.: `H1 · Esclarecer e registrar o objetivo`).
2. Um bloco de código com a instrução completa (copie do arquivo na pasta `habilidades/`).
3. Um callout com o bloco de contexto vazio, para preencher.

**Como acionar:** abra a página da habilidade, selecione o texto da instrução, clique em **Ask AI** e cole o contexto + o pedido. Uma chamada por habilidade.

> Alternativa sem gastar IA no Notion: rode a habilidade no ChatGPT (com a instrução salva) e cole o resultado no Planner. O Planner é o destino, não precisa ser o cérebro.

---

## Estrutura final

```text
Bússola
├── Planner
│   ├── Objetivos          (1:N) Plano de Ação
│   ├── Plano de Ação      (1:N) Rotina
│   ├── Rotina
│   ├── Obstáculos         (1:N) Acompanhamento
│   └── Acompanhamento
└── Habilidades
    ├── H1 · Esclarecer e registrar o objetivo
    ├── H2 · Transformar o objetivo em plano de ação
    ├── H3 · Adaptar o plano à rotina
    ├── H4 · Antecipar obstáculos e definir alternativas
    ├── H5 · Revisar o progresso
    └── H6 · Recalcular a rota
```
