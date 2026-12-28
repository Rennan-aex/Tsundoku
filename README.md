# Tsundoku

Aplicativo de PC para assistir vídeos (animes, séries, filmes) e ler mangás e webtoons, com biblioteca local, fontes instaláveis e download para uso offline.

O nome vem do japonês *tsundoku* (積ん読): o hábito de juntar livros e deixá-los empilhados sem ler.

[Roadmap](ROADMAP.md) · [Guia dos agentes](AGENTS.md)

> **Status:** planejamento. Ainda não há versão utilizável.

## Resultado esperado

- **Casca neutra.** O app não traz conteúdo. A pessoa aponta pastas do PC ou instala as fontes que quiser, no espírito do Stremio (vídeo) e do Mihon (mangá).
- **Offline é prioridade.** Deixar baixando de madrugada e depois assistir ou ler sem depender da conexão.
- **Tudo local.** Biblioteca, progresso, estatísticas e conquistas ficam no computador, sem servidor próprio e sem telemetria.

| Componente | Papel |
| --- | --- |
| Núcleo | Banco local com biblioteca, progresso, histórico e configurações |
| Fontes | Um contrato único: buscar, listar capítulos ou episódios, entregar páginas ou vídeo. Adaptadores ligam a ele os formatos que já existem |
| Downloads | Fila que pega das fontes, salva no disco e avisa a biblioteca |
| Player | Baseado em mpv |
| Leitor | Página única, página dupla e rolagem vertical para webtoon |

## Decisões tomadas

| Decisão | Motivo |
| --- | --- |
| Aproveitar os formatos de fonte que já existem | Nesta ordem: pasta local, addons do Stremio com link direto, addons com torrent e, para mangá, estudo da conexão com o Suwayomi. Se ele não servir, um interpretador próprio das extensões do Mihon. O app não embute nem sugere nenhuma fonte |
| mpv como motor de vídeo | Toca MKV, MP4, WebM, AVI e streams como HLS, com legendas |
| Tauri, com Rust por baixo e TypeScript na tela | Rust cuida de fontes, downloads, banco e controle do mpv. A tela aproveita os protótipos HTML aprovados. Já há experiência com essa stack em outro projeto |
| Interface web só se for fluida | Desempenho é requisito. Slint e Iced foram considerados, mas encaixar o mpv com controles por cima daria mais trabalho |
| Construção em duas partes | Primeiro uma casca grosseira e as fontes com rigor. Depois a casca é refeita do zero, e fontes, núcleo e downloads permanecem |
| Windows 11 x64 como único sistema suportado de início | É onde dá para testar. Linux pode ser avaliado depois |
| Licença GPL-3.0-or-later | Quem distribuir uma versão modificada precisa abrir o código. O arquivo de licença entra em A2 |
| Núcleo, player, fontes e downloads em módulos separados da casca | A casca pode ser refeita sem mexer neles |
| Repositório público, sem releases | Quem quiser usar compila o próprio |

As metas de desempenho iniciais e a prova do mpv dentro do Tauri estão no [plano do bloco A](docs/plans/a0.md). A viabilidade do mpv com controles próprios por cima ainda não foi provada: é a etapa A1.

## Limites

- O projeto não hospeda, inclui nem distribui conteúdo.
- As fontes mantidas aqui usam apenas pastas locais, domínio público, licenças abertas ou serviços oficiais cujos termos permitam o acesso.
- O app não contorna DRM, login, paywall ou proteção contra cópia. Netflix, Crunchyroll e similares não são baixados por ele.

## Compilar e testar

Ainda não há código do aplicativo. Para conferir os documentos, com Python 3.11 ou mais novo:

```text
python -m pip install PyYAML==6.0.2
python scripts/check_docs.py
```
