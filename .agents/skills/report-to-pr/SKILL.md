---
name: report-to-pr
description: Relate a entrega do Tsundoku por último ao usuário e gere um prompt de continuidade, inclusive em bloqueios ou sem PR.
---

# Encerrar no chat

Use português simples, uma linha por item. Agrupe itens vazios. Não publique comentários extras sem pedido.

- **Entrega** — resultado, etapa, link da PR ou branch local e estado verificado.
- **Validação** — o que passou, falhou ou não rodou. Diferencie CI pendente, auto-merge e merge confirmado.
- **Atenção** — riscos, pendências e decisões relevantes tomadas sem orientação.
- **Perguntas e decisões** — apenas as indispensáveis, com recomendação. Se não houver, diga isso.

Termine com um bloco copiável preenchido com dados reais, sem segredos. Não escreva nada depois dele.

```text
Continue o Tsundoku em Rennan-aex/Tsundoku. Leia AGENTS.md, README.md e ROADMAP.md e siga as skills locais. Confira a PR [número], branch [nome], commit [SHA]. Foi entregue [resultado] e validado [evidência]. [Pendências ou decisões].

Próxima tarefa: [etapa e objetivo], conforme a seção [etapa] de [plano]. Não inicie [etapa seguinte].

1. [Passos da tarefa, inclusive documentos a atualizar]

Nenhuma autorização anterior vale. Esta etapa precisa de [autorizações ou nenhuma]. Peça cedo, junte tudo em uma vez só e siga com o que não depende disso. Sem elas, não [limites].

Crie uma branch nova desde origin/main depois de confirmar o merge da PR [número] com gh pr view, sem esperar aviso. Outra conversa pode estar corrigindo a PR [número] na mesma pasta: confira o Git antes de trocar de branch e não descarte alterações que não sejam suas.

Conclua quando [critério e teste].

Regra de encerramento: não espere o CI da PR. Com a validação local aprovada, abra a PR, ligue o auto-merge com squash, encerre com end-session e report-to-pr, me mande o prompt da próxima tarefa e fique ocioso acompanhando o CI. Se tudo passar, só encerre. Se algo falhar, resolva e me diga o que mudou. Inclua esta regra no prompt seguinte.
```
