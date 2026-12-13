# As habilidades do Bússola

Instruções prontas para copiar e colar. Cada arquivo é autossuficiente: contexto, instrução, saída, critérios de aceite e como testar.

| # | Habilidade | Responde a pergunta | Base do Planner |
|---|---|---|---|
| H1 | [Esclarecer e registrar o objetivo](h1-esclarecer-e-registrar-o-objetivo.md) | "O que exatamente eu quero e como sei que terminei?" | `Objetivos` |
| H2 | [Transformar o objetivo em plano de ação](h2-transformar-o-objetivo-em-plano-de-acao.md) | "Quais entregas levam até lá e quanto custam em horas?" | `Plano de Ação` |
| H3 | [Adaptar o plano à rotina](h3-adaptar-o-plano-a-rotina.md) | "Onde isso cabe na minha semana real?" | `Rotina` |
| H4 | [Antecipar obstáculos e definir alternativas](h4-antecipar-obstaculos-e-definir-alternativas.md) | "O que vai furar e o que eu faço quando furar?" | `Obstáculos` |
| H5 | [Revisar o progresso](h5-revisar-o-progresso.md) | "O que aconteceu e o que muda na semana que vem?" | `Acompanhamento` |
| H6 | [Recalcular a rota](h6-recalcular-a-rota.md) *(extra)* | "O plano quebrou: o que eu corto, estendo ou troco?" | `Objetivos` + `Acompanhamento` |

## O bloco de contexto

Toda habilidade usa o mesmo bloco no topo. Preencha uma vez e reaproveite na conversa:

```text
Objetivo: {{frase final da H1}}
Prazo-alvo: {{AAAA-MM-DD}}
Critério de sucesso: {{...}}
Ponto de partida: {{...}}
Restrições: {{horas/semana, dinheiro, energia, apoio}}
Capacidade real: {{horas por semana}} x {{semanas}} = {{total}} horas
Última revisão: {{data, horas planejadas/realizadas, decisão}}
```

Manter o mesmo vocabulário nas seis habilidades é o que faz a IA parar de inventar contexto — e o que faz as respostas se encaixarem umas nas outras.

## O contrato de saída

Toda habilidade termina com um bloco **TSV** (`Campos para o Planner`) cujo cabeçalho é idêntico ao nome das propriedades no Notion.

**Por que TSV e não tabela Markdown:** o Notion cria uma linha nova quando você cola valores separados por tabulação na visualização de tabela de um banco. A tabela Markdown, no Notion, vira uma tabela comum — bonita e inútil para o acompanhamento.

**Se o TSV não colar** (varia por navegador e versão): copie a tabela Markdown e crie as linhas manualmente. O contrato vale pela consistência dos nomes, não pelo formato.

## Regras que valem para as seis

1. **Uma chamada por habilidade.** Peça tudo de uma vez; no plano gratuito, a IA tem limite de uso.
2. **Nunca deixe a IA inventar dado.** Se faltar, ela marca `PREMISSA`.
3. **Saída sem emoji e com limite de palavras** — o que você vai colar no Planner precisa ser curto.
4. **Uma decisão por vez.** A habilidade que decide, decide uma coisa só.
5. **Se a resposta não passar nos critérios de aceite**, mande corrigir com uma frase objetiva ("Reescreva o critério de pronto com verbo e número") antes de ajustar a instrução.
