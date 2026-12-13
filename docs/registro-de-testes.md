# Registro de testes e captura de evidências

O desafio pede que cada habilidade tenha sido **testada** e que a demonstração mostre a **resposta**. Este arquivo tem duas partes: o registro (para você preencher) e o roteiro de captura dos prints.

---

## Parte 1 · Registro de testes

Preencha uma linha por execução. É esse registro que transforma "eu criei prompts" em "eu validei um método".

| Data | Habilidade | Objetivo usado | Passou nos critérios? | O que ajustei na instrução |
|---|---|---|---|---|
| | H1 | | | |
| | H2 | | | |
| | H3 | | | |
| | H4 | | | |
| | H5 | | | |
| | H6 | | | |

**Dica:** rode cada habilidade uma vez com o caso fictício da pasta `demonstracao/` e uma vez com um objetivo seu (sem publicar este último). O caso fictício é o que você mostra; o seu é o que prova que o método é geral.

### Ajustes que costumam aparecer

| Sintoma na resposta | Ajuste na instrução |
|---|---|
| Objetivo reescrito com "buscar", "estudar", "me dedicar" | Acrescente: *"proibido verbo de intenção; use resultado observável"* |
| Plano com 20 etapas | Reduza o teto e exija: *"máximo 12 etapas"* |
| Tudo classificado como prioridade alta | Reforce o teste: *"cortando as Desejáveis, o objetivo ainda é alcançável?"* |
| Rotina com horário que você não tem | *"proibido bloco em horário não citado"* |
| Obstáculos genéricos | *"proibido 'falta de tempo', 'falta de foco', 'procrastinação'"* |
| Revisão elogiosa e sem decisão | *"não elogie; escolha uma das cinco decisões"* |
| Resposta longa demais | Baixe o limite de palavras em 50 e teste de novo |

---

## Parte 2 · Roteiro de captura (30 minutos)

Regra de ouro: **nenhum print com dado pessoal**. Use só o caso fictício da Marina.

### Prints do Planner (5)

| Arquivo | O que enquadrar | Como deixar apresentável |
|---|---|---|
| `imagens/planner-objetivos.png` | Banco `Objetivos` em tabela, com `% concluído` e `Dias restantes` | Esconda a barra lateral; zoom em 100% |
| `imagens/planner-plano-de-acao.png` | Board por `Fase` com as 10 etapas | Deixe os cards com entrega visível |
| `imagens/planner-rotina.png` | Board por `Dia` com os blocos da semana | Destaque o bloco de sábado |
| `imagens/planner-obstaculos.png` | Tabela ordenada por `Risco` | Mostre a coluna `Alternativa` |
| `imagens/planner-acompanhamento.png` | Histórico das 4 revisões com `Adesão` | Deixe a decisão da semana 4 legível |

### Prints da IA (2 obrigatórios)

| Arquivo | O que enquadrar |
|---|---|
| `imagens/h1-resposta.png` | Resposta da H1: objetivo reescrito + diagnóstico + bloco TSV |
| `imagens/h5-resposta.png` | Resposta da H5: semana em números + decisão + próximo passo |

### Como capturar

- **Windows:** `Win + Shift + S` (recorte) → salve direto em `imagens/`, com o nome exato da tabela acima.
- **Mac:** `Cmd + Shift + 4`.
- Enquadre **só o conteúdo**, sem abas do navegador, sem nome de conta, sem foto de perfil.
- Se aparecer e-mail ou nome real em algum canto, recorte de novo — não borre depois, recorte.
- Formato `.png`. Nome em minúsculas, sem acento, com hífen.

### Depois de salvar

1. Abra cada arquivo e confirme que ele abre e está legível.
2. No `README.md`, a seção **Evidências** já tem os `![]()` apontando para esses nomes — se você usar exatamente os nomes acima, as imagens aparecem sem editar nada.
3. Se faltar alguma, apague a linha correspondente em vez de deixar um link quebrado.

### Images para colar no README

Depois de capturar os 7 prints com os nomes indicados, o bloco abaixo está pronto para a seção **Evidências** do `README.md`. Enquanto os arquivos não existirem, não cole — link quebrado pesa contra a entrega.

```markdown
### Prints do Planner e da IA

| Planner | Habilidade respondendo |
|---|---|
| ![Objetivos](imagens/planner-objetivos.png) | ![H1 esclarecendo o objetivo](imagens/h1-resposta.png) |
| ![Plano de ação](imagens/planner-plano-de-acao.png) | ![H5 revisando a semana](imagens/h5-resposta.png) |
| ![Rotina da semana](imagens/planner-rotina.png) | — |
| ![Matriz de obstáculos](imagens/planner-obstaculos.png) | — |
| ![Histórico de acompanhamento](imagens/planner-acompanhamento.png) | — |
```

---

## Parte 3 · Antes de publicar

- [ ] Rodei as 6 habilidades pelo menos uma vez
- [ ] Ajustei pelo menos uma instrução com base no que a IA devolveu (e registrei aqui)
- [ ] Os 7 prints existem, abrem e não têm dado pessoal
- [ ] O repositório está público e abre sem login
- [ ] O nome do repositório está em minúsculas, sem acento
- [ ] O link enviado é o do repositório, não o de um arquivo dentro dele
