# Missão Comunitá 30 Anos — Cultura

Jogo web de cultura institucional da Rede Comunitá, feito para celebrar os 30 anos da instituição e reforçar os pilares do Jeito de Ser entre os colaboradores.

## Como jogar

Abra o `index.html` no navegador ou acesse a versão publicada no GitHub Pages. Não há dependências externas nem etapa de build: é um único arquivo HTML com CSS e JavaScript embutidos.

1. Informe seu nome e unidade e escolha um herói.
2. Supere as fases de plataforma (setas/WASD no teclado ou botões na tela no celular).
3. Responda ao quiz dos pilares da cultura ao final de cada etapa.
4. Ao concluir, seu score entra no ranking de Guardiões.

Controles: setas ou WASD para mover/pular, J/Z/E para ação, K/X para magia. Há botões de tela cheia e som na interface.

## Ranking

Os recordes ficam salvos no `localStorage` do navegador (`comunita_persia_rank_v2`), ou seja, cada aparelho tem seu próprio ranking local com os 10 melhores scores. Limpar os dados do navegador apaga os recordes.

## Publicação

Publicado via GitHub Pages a partir da branch `main`. Para atualizar, basta alterar o `index.html` e fazer push.
