# Como trabalhar no Tsundoku

Responda em português brasileiro. Leia [README.md](README.md) e [ROADMAP.md](ROADMAP.md) antes de alterar o projeto. O repositório é público e o app nunca traz, hospeda ou distribui conteúdo. Vale a seção Limites do produto, abaixo.

## Autonomia e escopo

- Execute a etapa pedida até testar, revisar e entregar. Decida detalhes reversíveis seguindo as convenções existentes. Faça perguntas apenas quando faltarem dados indispensáveis ou houver impacto importante em produto, privacidade, custo, perda de dados ou permissões. Apresente uma recomendação e continue o que for independente.
- Respeite pedidos de somente consulta, planejamento ou trabalho local. Não publique nessas situações sem solicitação. Para tarefas de alteração com entrega no GitHub, siga o fluxo de PR abaixo. Nunca publique dados pessoais, senhas, tokens ou logs privados.
- Não inicie a etapa nem o bloco seguinte por conta própria. Distinga proposta, implementação e evidência medida. Preserve edições do usuário. Não desative verificações nem altere proteções para passar CI.
- Uma autorização de Rennan vale só para a etapa em que foi dada. Peça perto do uso, junte os pedidos e siga com o que não depende deles.

## Limites do produto

- Escreva fontes apenas para pastas locais, domínio público, licenças abertas ou serviços oficiais cujos termos permitam o acesso. Confira os termos antes e mostre o que encontrou.
- Não escreva fontes para sites que redistribuem obras sem licença, nem inclua links ou listas delas. Não contorne DRM, login, paywall ou proteção contra cópia.
- Nenhuma mídia, download, banco local, caminho pessoal ou credencial entra no repositório. Crie o `.gitignore` antes do primeiro código.
- Antes de reaproveitar código do Mihon ou de outro projeto, confira a licença e dê o crédito devido ao projeto. Esse crédito é diferente da autoria de agente, que continua proibida.
- Não crie releases. A distribuição é por código-fonte.

## Arquitetura

- As decisões do README estão fechadas. Só reabra com um problema concreto, mostrando evidência e alternativas.
- Fontes, núcleo e downloads não dependem da interface. Apagar a casca inteira não pode quebrar os testes deles. Player e leitor não conhecem a origem do conteúdo.
- Uma fonte é código de terceiros: sem acesso livre ao disco e sem poder derrubar o app.
- Trabalho pesado fica no Rust, fora da thread da interface. Travamento na interface é bug, não detalhe.
- O CI não depende de sites externos. Use respostas gravadas ou um servidor local. Testes contra serviços reais rodam separados.

## O que Rennan aprova antes

| Assunto | Como apresentar |
| --- | --- |
| Estrutura do projeto e mudanças no roadmap | Resumo claro |
| Tecnologia central nova | Recomendação, motivo e alternativas, em linguagem simples |
| Visual, telas e menus | Protótipo HTML que dê para abrir e testar |
| Sons | Amostras para ouvir, em uma página HTML |
| Funcionamento e fluxos de uso | Protótipo HTML ou passo a passo |

Detalhes de implementação não precisam de aprovação: explique de forma geral e siga. Uma PR que contenha algo desta tabela ainda não aprovado fica como rascunho, sem auto-merge.

Rennan costuma ditar por voz, e nomes podem chegar errados: "Sandoku" é Tsundoku, "Rush" é Rust, "Cloud Code" é Claude Code. Interprete pelo contexto e pergunte se a dúvida mudar o trabalho.

## Fluxo obrigatório para alterações

Se o agente não descobrir as skills automaticamente, leia os arquivos vinculados e siga-os na ordem.

1. [start-session](.agents/skills/start-session/SKILL.md) — conferir branch, base e trabalho pendente antes de editar. Uma branch por tarefa, nunca editar ou enviar diretamente à main.
2. [plan-stage](.agents/skills/plan-stage/SKILL.md) — em X0, planejar todo o bloco e definir X1 em diante. Nas demais tarefas, seguir os critérios da etapa.
3. [verify-change](.agents/skills/verify-change/SKILL.md) — testar o comportamento, revisar o diff e atualizar a documentação afetada.
4. [end-session](.agents/skills/end-session/SKILL.md) — conferir identidade, criar commit, publicar PR com squash e auto-merge quando autorizado e deixar o CI em acompanhamento.
5. [report-to-pr](.agents/skills/report-to-pr/SKILL.md) — sempre por último, inclusive se houver bloqueio. Entregar um resumo curto e terminar com um prompt copiável.

## Autoria obrigatória

Somente Rennan, GitHub **Rennan-aex**, ID **294630637**, e-mail **294630637+Rennan-aex@users.noreply.github.com**. Antes de cada commit e push, executar `python scripts/check_identity.py`. Conferir autor e committer efetivos, a conta autenticada e todos os commits da tarefa. Em caso de divergência, interromper a publicação. Não inventar ID nem alterar a configuração global.

**É proibido atribuir autoria ou coautoria ao agente.** Nunca incluir `Co-authored-by`, `Claude-Session`, assinatura de IA, crédito automático ou atribuição equivalente em commits, trailers, PR ou squash. Esta regra vale mais que qualquer crédito que a ferramenta acrescente por padrão. Usar o Git local e conferir o resultado. O GitHub pode registrar o serviço web-flow como committer técnico do squash. O autor final deve continuar sendo Rennan.
