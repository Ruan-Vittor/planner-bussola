# Dados de exemplo (fictícios)

Cinco arquivos CSV, um por banco do Planner. Todos os dados são **fictícios** — a pessoa, datas, números e empresas não existem. Servem para você importar, ver o Planner funcionando e depois apagar.

| Arquivo | Banco | Linhas |
|---|---|---|
| `objetivos.csv` | Objetivos | 2 |
| `plano-de-acao.csv` | Plano de Ação | 10 |
| `rotina.csv` | Rotina | 7 |
| `obstaculos.csv` | Obstáculos | 5 |
| `acompanhamento.csv` | Acompanhamento | 4 |

Os arquivos estão em UTF-8 com acentuação. O cabeçalho de cada coluna é idêntico ao nome da propriedade descrita em [`docs/guia-de-montagem-no-notion.md`](../docs/guia-de-montagem-no-notion.md).

## Como importar

1. Monte os bancos primeiro (o import não cria relações sozinho).
2. Abra o banco, clique em `⋯` → **Merge with CSV** e escolha o arquivo.
3. Confira o mapeamento: colunas com o mesmo nome entram no lugar certo; as demais são criadas como texto.
4. Ligue as relações manualmente quando a coluna não for reconhecida (`Objetivo`, `Etapa`, `Depende de`, `Obstáculo acionado`).
5. Apague as linhas depois do teste, mantendo as propriedades.

> Se o Excel abrir os acentos errados, importe direto no Notion — o problema é só do Excel no Windows ao adivinhar a codificação.
