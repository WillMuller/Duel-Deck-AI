# Duel Deck AI 🎴

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

**▶️ Jogue agora:** https://willmuller.github.io/Duel-Deck-AI/

Assistente de Yu-Gi-Oh! que monta decks contra o meta, com simulador de duelo contra a IA e duelos com amigos por link.

## O que faz

- **Counter decks por matchup** — escolha o deck inimigo (Snake-Eye Fire King, Yubel, Tenpai, Voiceless Voice, Ryzeal) e veja o ponto fraco dele e 3 decks counter, com explicação de por que funcionam.
- **Deck completo** — Main Deck (40), Extra Deck (15) e Side Deck (15), com cartas separadas por Monstros, Magias e Armadilhas, imagem oficial de cada carta, quantidade editável e preço aproximado em US$ e R$.
- **Duelar contra a IA** — simulador jogável: 8000 LP, compra, Fase Principal, Batalha e Final, com efeitos simplificados de Ash Blossom, Infinite Impermanence, Nibiru, Raigeki, Dark Hole e mais. Log completo do duelo e tela de vitória/derrota.
- **Campo estilo Duel Links** — campo de Speed Duel com 3 zonas de monstro e 3 de magia/armadilha por lado, em paisagem, com as imagens das cartas como nos jogos clássicos de Yu-Gi-Oh!.
- **Visualizador de cartas** — toque em qualquer carta (mão, campo, cemitério ou deck) para vê-la grande, com o efeito completo e botões de Invocar, Ativar, Virar e mudar de posição.
- **Fusões** — Polimerização, Super Polimerização (usando até monstros do oponente) e Fusão Instantânea abrem um painel para escolher a Fusão e os materiais da mão e do campo; a IA também faz fusões.
- **Duelar com um amigo por link** — jogue seu turno e compartilhe o link no WhatsApp; seu amigo abre o link e joga o turno dele. Sem servidor, sem cadastro.
- **Guia de Side Deck** — o que tirar e o que colocar nos jogos 2 e 3 contra cada matchup.
- **Combos passo a passo** — a linha de combo de cada deck, carta por carta, até o campo final.
- **Teste de mão inicial** — sorteia 5 cartas e avalia se a mão é boa, média ou ruim, com plano de jogo.
- **Minha coleção** — marque as cartas que você já tem; o deck mostra o que falta e quanto custa só o que falta.
- **Importar e exportar** — importe um deck por arquivo `.ydk` e exporte em `.ydk` (EDOPro / Dueling Nexus) ou texto.
- **Escanear carta pela câmera** — fotografe a carta e digite o código de 8 dígitos impresso nela para encontrá-la na hora.
- **Compartilhar deck** — gere um código do seu deck e mande no WhatsApp.

## Como usar

Acesse pelo link acima ou abra o `index.html` no navegador. Não precisa instalar nada nem fazer cadastro.

As cartas e imagens vêm da API pública do [YGOPRODeck](https://ygoprodeck.com/), que é atualizada sempre que saem cartas novas — por isso o app acompanha os lançamentos sozinho. As listas de meta e counters são revisadas a cada formato.

## 🎮 Controles no duelo

- **Toque numa carta** da mão ou do campo para ver o efeito completo e as ações (Invocar, Ativar, Virar, mudar de posição)
- Use os botões de fase para avançar: Compra → Principal → Batalha → Final
- No celular, jogue em **paisagem** (celular deitado) para o campo estilo Duel Links caber inteiro na tela

## Decks incluídos

| Deck | Contra |
| --- | --- |
| Labrynth Anti-Meta | Snake-Eye Fire King |
| Kashtira Shifter | Yubel, Tenpai |
| Floowandereeze Shifter | Voiceless Voice, Ryzeal |

## Tecnologias

- HTML, CSS e JavaScript puros (sem frameworks)
- API pública YGOPRODeck para dados e imagens das cartas
- Funciona no celular e no computador

## Autor

Willian Muller — [@WillMuller](https://github.com/WillMuller)
