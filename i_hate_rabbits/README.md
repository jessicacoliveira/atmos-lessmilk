# I Hate Rabbits

Port do jogo **I Hate Rabbits!** do desafio *12 Games in 12 Weeks* (Lessmilk), de Phaser para a linguagem Atmos.

Original: [Lessmilk Game: I Hate Rabbits](https://www.lessmilk.com/i-hate-rabbits/)

# Versões

| Ferramenta | Versão |
|---|---|
| **Atmos**| 0.8 |
| **pico-sdl** | 0.7 |
| **Phaser (original)** | 1.1.3 |

# Instruções

- Um vilão anda em volta de um círculo, dando uma volta completa a cada 5 segundos;
- A cada volta começa uma fase nova. Os coelhos sobreviventes somem e os novos entram pelas bordas da tela.
- São 9 fases, no total;
- O jogador aperta **espaço** (ou clica com o mouse) para fazer o próximo coelho pular. **Cada coelho pula apenas uma vez**;
- O coelho que está no chão quando o vilão passa é atingido e morre;
- A tela final mostra quantos coelhos foram salvos e o melhor resultado entre as rodadas jogadas na partida.
- Apertar a tecla de spaço (ou clique na tela) começa outra partida.

# Fluxo das telas (main.atm)



No Phaser, o jogo tem cinco states (`Boot`, `Load`, `Menu`, `Play` e `End`). Cada um termina com um `game.state.start(...)` para o próximo estado. O `Menu` aparece apenas quando o jogador inicia o jogo, com as telas de `End` e `Play`trocando o controle entre si. A pontuação e o melhor pontuação são alocadas em variáveis globais (`score`, `best_score`) e por isso sobrevivem às trocas de tela. O mesmo ocorre com o número da fase (`level`), que o `End` lê para tocar o som de vitória.

![Phaser](i_hate_rabbits/prints_readme/ihr_phaser_flow.png) ![Atmos](i_hate_rabbits/prints_readme/ihr_atmos_flow.png)

Na versão em Phaser:
1. O `start("Boot")` registra a primeira tela quer será iniciada pelo framework;
2. `Boot` passa o controle para `Load`;
3. `Load` passa o controle para `Menu`, cujo método create inscreve start_game na barra de espaço.
4. O update testa a presença de cliques e quando detecta, pede a troca de controle para Play;
5. Quando o jogador pressiona a tecla de espaço, o framework chama start_game (callback), também passando o controle para Play.

>Obs: **O jogador pode iniciar a partida pressionando a tecla de espaço ou clicando em qualquer parte da tela.**
Então, essa parte mistura os estilos e a detecção ocorre tanto por **inscrição** para a tecla (a start_game() existe só para colocar o game.state.start("Play") como reação à tecla) e **polling** para o mouse.

7. A cada volta completa do *vilão*, o update chama draw_level() para carregar a fase;
8. Na décima chamada (são 9 níveis), a troca para `End` ocorre no meio dessa função, antes de criar, de fato, a fase seguinte;
9. No `End`, a barra de espaço faz o framework chamar outro start_game(), que transfere o controle para Play após 500ms;

A pontuação, o recorde e o número da fase sobrevivem aos saltos por estarem em variáveis globais (score, best_score, level).

Em Atmos, todo esse fluxo é entendido como a sequência de um loop curto. O `await Menu()` está antes do laço porque só roda no início do jogo. Dentro dele há o `await Play()`, que devolve a pontuação, seguido de `await End(score)`.
