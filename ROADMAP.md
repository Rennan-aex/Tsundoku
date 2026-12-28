# Roadmap do Tsundoku

[Produto e requisitos](README.md) · [Fluxo dos agentes](AGENTS.md)

Cada bloco começa por uma etapa de planejamento. Em X0, leia os requisitos, defina escolhas, riscos, dependências e testes, e desdobre apenas esse bloco em X1, X2 e quantas entregas pequenas forem necessárias. Registre o plano em `docs/plans/x0.md`, a partir do [modelo](docs/plans/modelo.md). Planejamento termina com critérios verificáveis para X1. Aguarde uma tarefa de implementação para começar X1.

## Parte 1 · Fundação

A casca desta parte é descartável. Fontes, núcleo e downloads são definitivos.

| Etapa | Planejar o bloco | Resultado esperado ao concluir o bloco |
| --- | --- | --- |
| [ ] A0 | Viabilidade, arquitetura e casca simples | mpv provado dentro do Tauri com controles próprios por cima do vídeo, e um capítulo e um vídeo do disco abrindo em uma casca básica. Beleza não importa |
| [ ] B0 | Sistema de fontes, o bloco mais importante | Pasta local, addons do Stremio com link direto e com torrent, e uma origem de mangá pelo Suwayomi passam nos mesmos testes de conformidade, e uma fonte quebrada de propósito não afeta o app. Se o Suwayomi reprovar no estudo, o interpretador próprio das extensões do Mihon é planejado à parte |
| [ ] C0 | Downloads offline | Um lote agendado sobrevive a queda de conexão e reinício, e abre com a internet desligada |

**Bloco A.** O [plano](docs/plans/a0.md) está escrito. O caminho das fontes foi decidido, e as demais decisões aguardam Rennan. Nenhuma etapa foi implementada: A1 prova do mpv, A2 fundação do código, A3 capítulo do disco, A4 player como módulo, A5 casca básica e fechamento.

## Parte 2 · App refinado

| Etapa | Planejar o bloco | Resultado esperado ao concluir o bloco |
| --- | --- | --- |
| [ ] D0 | Identidade, navegação, menus e sons | Protótipos HTML e amostras de som aprovados por Rennan |
| [ ] E0 | Casca nova e biblioteca | Casca refeita do zero sobre as fontes existentes, com coleções, busca, filtros e metadados |
| [ ] F0 | Leitor refinado | Modos de leitura, zoom, pré-carregamento, atalhos e progresso |
| [ ] G0 | Player refinado | Faixas de áudio e legenda, retomada, próximo episódio, pular abertura e atalhos |
| [ ] H0 | Estatísticas e conquistas | Tempo assistido, capítulos lidos, sequências e conquistas, tudo local |
| [ ] I0 | Acabamento | Desempenho medido, acessibilidade, backup e restauração, e compilação documentada para terceiros |

## Correções e ideias no meio do caminho

Um problema ou uma ideia nova não espera o bloco acabar. Entra como etapa intermediária (A2.1, entre A2 e A3), com critério de aceite e PR próprios, registrada no plano do bloco. Se for grande demais para isso, proponha um bloco intermediário a Rennan. O que ainda não tem lugar fica na lista abaixo. Se uma etapa travar, registre o motivo e o que depende dela, e proponha como próxima tarefa algo que não dependa.

**Sem etapa definida:** nada por enquanto.

Atualize o progresso na própria entrega, distinguindo plano pronto de bloco implementado. Na retomada, confirme o merge no GitHub antes de assumir que uma etapa entrou na main.
