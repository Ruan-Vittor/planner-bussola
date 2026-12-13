# H1 · Esclarecer e registrar o objetivo

> **Papel no método:** transformar uma frase vaga em um objetivo com resultado observável, prazo e critério de sucesso — já no formato dos campos do Planner.
> **Tempo:** 1 chamada de IA, ~2 minutos.
> **Alimenta:** base `Objetivos`.

---

## Quando acionar

- Todo objetivo novo, mesmo que você já ache que está claro.
- Objetivo antigo que ficou 3 semanas sem avançar (sinal de que ele está mal definido, não de que você é preguiçoso).
- Quando alguém te pede ajuda com um objetivo: use a mesma instrução com os dados da pessoa.

## O que ter em mãos

| Campo | Por que importa |
|---|---|
| Frase do objetivo, do jeito que você diria em voz alta | É o material bruto; não precisa estar bonito |
| Prazo desejado | Sem prazo não há plano, só intenção |
| Ponto de partida | O plano muda se você já sabe 30% ou 0% |
| Restrições | Horas, dinheiro, energia, apoio — o que limita de verdade |
| Critério de sucesso | Como você saberia, sem dúvida, que deu certo |

---

## Instrução

Copie o bloco abaixo, preencha o contexto e envie **uma única vez** (economiza o limite de IA do plano gratuito).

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

---

## Saída esperada

1. Uma frase de objetivo que qualquer pessoa entenderia sem te conhecer.
2. Diagnóstico honesto — inclusive quando o objetivo está bom e não precisa de mais nada.
3. Um bloco TSV que cola direto na tabela do banco `Objetivos`.
4. A habilidade seguinte, indicada explicitamente.

## Critérios de aceite

- [ ] A frase tem resultado **observável** (algo que outra pessoa poderia verificar).
- [ ] Tem prazo com data, não "em breve".
- [ ] Tem critério de sucesso que não depende de opinião.
- [ ] As restrições aparecem — objetivo sem restrição é desejo.
- [ ] A IA não inventou nenhum dado seu.
- [ ] A resposta tem menos de 350 palavras fora da tabela.

## Por que a instrução é assim

| Escolha | Motivo |
|---|---|
| Máximo 5 perguntas | Na primeira versão a IA fazia 8–10 perguntas e virava interrogatório; 5 é o limite em que você ainda responde. |
| "Não repita o que já está no contexto" | Evita gastar a chamada (e sua paciência) com perguntas já respondidas. |
| Pedir premissa explícita em vez de bloquear | Você pode seguir sem ter todas as respostas, mas nunca sem saber o que foi assumido. |
| Proibir plano de ação na H1 | Misturar as etapas produz planos bonitos para objetivos mal definidos. |
| Saída em TSV | Cola direto na tabela do Notion; a tabela Markdown fica só para leitura. |

## Como testar em 2 minutos

1. Use um objetivo real e deliberadamente vago ("quero aprender inglês").
2. Rode a instrução.
3. Verifique os critérios de aceite acima.
4. Se a IA reescreveu o objetivo com verbos de intenção ("buscar", "estudar"), mande: *"Reescreva com resultado observável e critério verificável"*. Se precisar, ajuste a instrução e registre o motivo.
