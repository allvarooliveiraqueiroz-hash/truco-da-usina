# MAPA — Truco da Usina

| Arquivo | O que faz |
|---|---|
| `index.html` | O app inteiro: visual (CSS), telas e lógica (JS) |
| `README.md` | Apresentação do repositório |
| `.nojekyll` | Faz o GitHub Pages servir os arquivos como estão |
| `MAPA.md` | Este mapa |

Banco: Supabase, tabelas `truco_pessoas` e `truco_rodadas`.
Fotos: tabela `truco_fotos` (`id` = pessoa, `foto` = JPEG 320 x 320 em texto).
Em `duplas` (coluna de `truco_rodadas`), `c` = os 2 adversários; só existe no que foi lançado em Confronto.
Site: https://allvarooliveiraqueiroz-hash.github.io/truco-da-usina/ (GitHub Pages: push na branch padrão publica sozinho).
Link antigo: https://truco-da-usina.netlify.app (Netlify, versão anterior, mesmo banco).
Origem do `index.html`: artifact "Truco da Usina · Coruripe (Netlify)".

| Quer mudar | Mexa em (`index.html`) |
|---|---|
| Cores | `:root` e `html.dark` |
| Pontos e desempate | `ranking()`; o "3 pontos" também está em `secLancar`, `resumoTxt`, `secRodadas`, `gravarRodadas` e nos textos |
| Datas da safra | `safraDe()` |
| Tela inicial / campeões | `secInicio()` / `secCampeoes()` |
| Tabela, G4 e Z4 | `secRanking()` |
| Gráfico (aproveitamento + vitórias / vitórias) | `secGrafico()`; fórmula em `aprov()` e `indice()` |
| Mínimo de jogos do gráfico (10) | `gMin` em `const U` |
| Lançar rodada | `secLancar()`, `cardsConf()` (confronto), `montarRodadas()` e `gravarRodadas()` |
| Setinhas ▲▼ | `posAntes()` e `seta()` |
| Quem ganha de quem | `secConfrontos()` e `contra()` |
| Histórico por dia | `secRodadas()` |
| Pódio na tela (dia, semana, mês, safra) | `podio()` e `secPodio()` |
| Imagem do pódio | `imagemPodio()` e `compartilharPodio()` |
| Jogadores / ficha | `secJogadores()` / `abrirFicha()` |
| Fotos dos jogadores | `carregarFotos()`, `avatar()` e `recortarFoto()` |
| Tirar do ranking / voltar | `fora` na pessoa: `ativo()`, `mudarFora()` e a lista em `secJogadores()` |
| Regras | `secRegras()` |
| Conexão com o banco | `SUPA_URL`, `carregar()`, `gravar()`, `apagar()` |
