# Save the City

![Save the City](prints_readme/stc_screenshot.gif)

Port do jogo **Save the City!** do desafio *12 Games in 12 Weeks* (Lessmilk), de Phaser para a linguagem Atmos.

Original: [Lessmilk Game: Save the City](https://www.lessmilk.com/save-the-city/)

# Versões

| Ferramenta | Versão |
|---|---|
| **Atmos**| 0.8 |
| **pico-sdl** | 0.7 |
| **Phaser (original)** | 1.1.3 |

# Instruções

- O jogador deve digitar as frases que aparecem na tela, uma letra por vez;
- Ao terminar uma frase, outra surgirá em sequência. São 14 frases que vão ficando cada vez mais embaralhadas;
- Cada letra que é disparada contra a bomba, a empurra para cima enquanto os habitantes fogem;
- A colisão com a cidade é inevitável, porém quanto mais letras atingirem a bomba, mais tempo os habitantes terão para fugir; 
- Quando a bomba chega à cidade, ela explode e a partida acaba;
- A tela final mostra quantas vidas foram salvas, e o botão de restart, a ser clicado com o mouse, começa outra partida.

# Fluxo das telas (main.atm)

```mermaid
stateDiagram-v2
    [*] --> Play
    Play --> End: bomba atinge a cidade
    End --> Play: clique em "restart"
```

No Phaser, o jogo tem três states (`Boot`, `Load` e `Play`), e **não existe estado de fim** nessa implementação. Quando a bomba atinge a cidade, a tela final é animada dentro do próprio `Play` por uma cadeia de callbacks (animações estruturadas com Tween). Recomeçar a partida é fazer o próprio `Play` chamar `game.state.start("Play")`, sobrescrevendo a si mesmo.

Em Atmos, o fluxo é lido como um **laço infinito sequencial** em que a task `Play()` termina retornando a pontuação para o loop. A `End()` é uma task separada, chamada em seguida, que anima a tela final e exibe a pontuação.

![Phaser](prints_readme/stc_phaser_flow.png) ![Atmos](prints_readme/stc_atmos_flow.png)

Essa troca de estados explícita através do `game.state.start(...)` é um exemplo clássico de continuation passing - *quando a conclusão de uma atividade longa carrega consigo a ação a ser executada em seguida* - que aparece de forma recorrente nos jogos do Lessmilk.

No Save the City, o mesmo padrão aparece também fora da troca de estados, no sinal `onComplete` do Tween, que guarda a ação a ser executada quando uma animação termina.

A tela final do Save the City exibe uma animação da cidade destruída (explosão, fade out da fumaça e tremor), enquanto a pontuação e o botão de *restart* aparecem lentamente por cima. É uma composição entre as duas coisas acontecendo ao mesmo tempo. O Lessmilk pareceu optar por manter tudo no `Play` porque criar um estado à parte chamaria `world.destroy()` durante a troca e limparia a cena inteira. Então, na prática, o que seria o estado "final" virou três funções dentro da própria `Play()` e uma flag: `end()`, `annimation_ended()`, `restart()` e `dead`.

- `end()`: chamada quando o `update` detecta que a bomba atingiu a cidade. Ela torna a flag `dead` verdadeira, inicia a explosão, o tremor e o fade out da explosão, e registra no `onComplete` do tween de crescimento a função que montará a tela final.
- `annimation_ended()`: callback registrado dentro da `end()` que é chamado pelo framework quando a explosão termina de crescer. Troca a cidade pela imagem destruída e mostra a mensagem final com a pontuação.
- `restart()`: callback registrado dentro da `annimation_ended()` que é chamado pelo framework quando o jogador clica em `restart`. Ela chama `game.state.start("Play")`, que reinicia o próprio `Play` (o `create` roda de novo e sobrescreve a partida anterior), recomeçando a partida.
- `dead`: uma flag testada na primeira linha do `update`. Quando a bomba chega na cidade, o framework continua chamando o `update`, mas ele passa a retornar sem fazer nada.

A `annimation_ended()` é um callback registrado no `onComplete` de um Tween, que deve ser executado quando aquela animação termina. Ela ajuda na composição da cena, pois permite que a tela final comece exatamente quando a explosão atinge o tamanho máximo, enquanto o tremor e o fade out continuam acontecendo ao mesmo tempo. Isto é, a conclusão de uma atividade longa (a explosão) carrega consigo a ação a ser executada em seguida (montar a tela final).

A versão em Atmos separa `Play()` e `End()` em duas tasks com o objetivo de tornar o código mais legível, mas paga um preço por isso. Quando a `Play()` termina, a cena da explosão termina junto e a `End()` precisa reconstruí-la, desenhando de novo a explosão e a cidade para só então começar a animação de fade out da fumaça, além das aparições do texto e do botão. Uma diferença importante em relação ao Phaser, no entanto, é que a tela final poderia ter continuado dentro da `Play()`, em sequência, sem nenhuma flag, porque, quando a partida terminasse, os blocos concorrentes de detecção das teclas digitadas e colisão já deixariam de existir no impacto da bomba.

# Entidades
## 1. Letra (letter.atm)

**Letter() é a task de cada letra da frase.**

A `Play()` cria uma para cada caractere, exceto espaços, dentro da pool `all_letters`. Cada letra aparece em um efeito cascata calculado a partir da sua posição na frase, espera ser digitada, voa até a bomba e morre ao colidir com ela (ou quando a cidade explode).
A task recebe quatro parâmetros:


* `charac:` o caractere a desenhar. A Play() precisa dessa informação para saber qual tecla esperar do jogador.
* `pos_sentence:` a posição do caractere na frase. Define o atraso da entrada em cascata.
* `x0:` a posição horizontal em que a letra fica.
* `num_sentence:` o número da frase. Usado com a posição para calcular uma chave única na criação da layer de texto.


```
task Letter (charac, pos_sentence, x0, num_sentence){
    val char_rect = [ '%', x = x0, y = LETTER.y, w = LETTER.spacing, h = LETTER.h ]

    ;; Play() precisa conhecer o caractere que a letra representa e sua posição
    set pub = [
        letter = charac,
        rect = char_rect
    ]
    
    ;; letras aparecem em efeito cascata na tela
    spawn{ 
        ;; espera (pos_sentence - 1) * LETTER.delay e configura alpha do fade in
    }

    par:any {
        ;; espera :typed que vem de Play() quando o player acerta a tecla
        ;; toca som de disparo e tecla voa em direção à bomba
    } with {
        ;; desenha a letra
    } with {
        ;; espera o :hit emitido ao colidir com a bomba ou quando a bomba atingiu a cidade
    }
}
```
## 2. Bomba (bomb.atm)

**Bomb() é a task da bomba.**

A `Bomb()` nasce parada um pouco acima da tela e começa a cair quando o jogador digita a última letra da frase do tutorial (recebendo um `:start` da `Play()`). A partir de então, ela cai em velocidade constante, mas recua um pouco sempre que uma letra disparada a acerta. Como a queda é inevitável, a bomba morre quando recebe :kill ao colidir com a cidade.

```
task Bomb (){
    val bomb_rect = [ '%', x = 0.5, y = BOMB.y, w = BOMB.w, h = BOMB.h ]

    ;; Play() lê a posição para testar colisão
    set pub = [
        rect = bomb_rect
    ]

    ;; aguarda até o final da frase de tutorial
    await :start
    par:any{
        ;; cai BOMB.speed por segundo
    } with {
        ;; a cada :hit, toca som e sobe BOMB.push em BOMB.push_time
    } with {
        ;;desenha a bomba
    } with {
        await :kill ;; que vem da Play() quando a bomba chega à cidade
    }
}
```

## 3. Partida (play.atm)

**Play() é a task que gerencia a partida.**

Ela mostra as instruções iniciais, desenha a cidade, cria a bomba e as letras de cada frase, espera a digitação do jogador e verifica as colisões entre as entidades. Quando a bomba chega à cidade, a partida acaba e a pontuação é repassada ao laço principal quando a task morre.

```
task Play(){
    var score = 0

    ;; instruções "use your keyboad / to type the sentence below"
    spawn{
        par:any {
            ;; espera a primeira letra da frase e faz o fade out das instruções
        } with {
            ;; desenha as instruções
        }
    }

    ;; cidade ao fundo
    spawn{
        ;; desenha a cidade intacta
    }

    pin bomb = spawn Bomb() ;; a bomba
    pin all_letters = tasks() ;; pool com as letras de todas as frases

    par:any{
        loop i in #sentences{
            ;; cria uma Letter() para cada caractere, exceto espaços
            ;; na 2ª frase, emite :start para a bomba começar a cair
            par:any {
                ;; para cada letra: espera a tecla certa, emite :typed para ela e soma SCORE_LETTER na pontuação
            } with {
                ;; verifica colisão entre letras e bomba -> emite :hit para as duas
            }
        }
    } with{
        ;; espera a bomba colidir com a cidade
        ;; emite :kill para a bomba, :hit para todas as letras e toca o som da explosão
    }

    ;; animação final
    par:any {
        par:all {
            ;; a explosão cresce em EXPLOSION.grow
        } with {
            ;; a tela treme
        }
    } with {
        ;; aplica o deslocamento do tremor à cena
    } with {
        ;; desenha a explosão
    }
    score   ;; score é repassado para o loop principal
}
```

## 4. End (end.atm)

**End() é a task da tela final.**

A task anima a cena de explosão e exibe a pontuação final ao jogador.

Ela recebe um parâmetro:

- `score:` pontuação devolvida pela Play(), equivalente ao número de vidas salvas.

```
task End (score){
    par:any{
        ;; espera um clique sobre o botão restart
    } with {
        par{
            ;; animação de fade out da nuvem de explosão
        } with {
            ;; animação de fade in do botão de restart
        } with {
            ;; animação de fade in da pontuação
        } with {
            ;; desenha as entidades na tela
        }
    }
}
```

# Padrões
## Máquinas de Estado
### Bomba

Quando a bomba começa a cair, ela assume três comportamentos que acontecem ao mesmo tempo: a queda, o recuo quando uma letra a acerta e o desenho.

<img src="prints_readme/stc_hsm_phaser_flow.png" alt="HSM" width="50%">

Na versão em Phaser, a bomba nasce no create, com velocidade inicial igual a zero (parada). Quando o jogador digita a última letra da primeira frase, o update detecta que o índice chegou ao fim da frase e chama o `draw_sentence()` (1), que soma 1 ao level e, na segunda frase, atribui velocidade à bomba (2). A transição de `Parada` para `Ativa` acontece como efeito colateral da criação da segunda frase. Quando uma letra disparada colide com a bomba, o forEachAlive do update cria um tween que a empurra 20 px para cima (3). O motor anda esse tween por 50 ms, ao mesmo tempo em que a física continua fazendo a bomba cair, e o recuo termina dentro do motor, sem nenhuma linha do jogo (4). Se outra letra encosta durante o recuo, outro tween é criado, e os empurrões acumulam. Quando a bomba chega à cidade, a última linha do update chama o end (5), tornando a flag dead verdadeira e impedindo que o update rode ao retornar na primeira linha (6).

Os estados dessa máquina nem sempre têm nome no código e existem **implicitamente** como condições sobre variáveis:

- **Caindo** pode ser interpretado como o momento em que "a velocidade vale 90";
- O **fim** pode ser marcado quando a flag dead é true;
- **Parada** é interpretada como o momento inicial em que a velocidade é igual a zero;
- **Ativa** é a combinação "a velocidade já é 90 e dead ainda é falso";
- **Esperando** é quando não há tween puxando a bomba para cima (qual variável registra isso?).
- A flag dead é uma variável escrita e lida pelo jogo;
- A velocidade é um campo do framework que o jogo usa uma vez, mas apenas o motor lê;

A especificação do comportamento é a mesma tanto para Phaser quanto para Atmos, mas a forma como é expressa em código difere entre os modelos.

> A máquina escrita em Phaser existe, mas está **fragmentada entre funções, variáveis e framework**.

> Em Atmos, os estados também são implícitos, mas **codificados na sequência e estrutura do programa**, e não em variáveis.

<img src="prints_readme/stc_hsm.png" alt="HSM" width="50%">
<img src="prints_readme/stc_hsm_atmos.png" alt="HSM" width="50%">

<img src="prints_readme/stc_hsm_phaser.png" alt="HSM" width="50%">

## Tempo de vida
### Letras

![Save the City](prints_readme/stc_phaser_lifespan.png)

Cada número é uma ação: as setas são saltos de execução e os círculos sem seta são ações que acontecem naquela linha. Em destaque verde é a atribuição que o próximo `create` sobrescreve.

Na versão em Phaser, **o tempo de vida de uma letra fica fragmentado entre o `draw_sentence`, o `update`, o `end` e a troca de tela**.

Diferente do Run, o Save the City não usa uma pool de verdade. O Lessmilk não recicla os objetos, apenas os cria conforme a demanda do jogo, troca a flag, mas não *mata* ou reutiliza.
O `group_text`, criado no `create`, só guarda as letras mas nenhuma é reaproveitada, porque não há usos de `getFirstExists` nem `reset` no código. A cada frase, o `draw_sentence` cria um texto novo para cada letra, e o grupo cresce ao longo da partida.

1. O `draw_sentence()` cria um texto para cada letra da frase, transparente e com um fade in em cascata;
2. A letra entra no `group_text`;
3. Quando o jogador acerta a tecla, o `update()` chama o `fire_letter()` que faz a letra voar até a bomba;
4. A cada quadro, o `forEachAlive` do `update()` percorre as letras *vivas*. Se a letra passou do topo da tela ou alcançou a bomba, o jogo atribui `alpha = 0` e `alive = false` direto no objeto;
5. Quando a bomba chega à cidade, o `update()` chama o `end()`;
6. O `end()` faz o mesmo com todas as letras que ainda estão vivas;
7. O `state.start("Play")`, chamado pelo botão de restart, tira as letras do mundo sem destruí-las.

As letras não recebem `kill`. O jogo só muda a flag `alive` e deixa o texto transparente (o suficiente para que a letra não seja mais selecionada pelo `forEachAlive`). As flags `exists` e `visible` continuam verdadeiras, então a letra *morta* continua no grupo e no mundo, só que invisível.

Como no Run, a troca de tela (state.start()) tira os objetos do mundo, mas não destrói nada. O objeto da tela Play é o mesmo a cada partida, então o grupo de letras continua existindo em `this.group_text` até que o próximo `create` o sobrescreva e permita que coletor de lixo consiga liberá-lo.

| Mecanismo | O que muda | Sai da tela? | Sai da memória? |
|---|---|---|---|
| `alpha = 0` e `alive = false` | a letra fica transparente e sai do `forEachAlive` | fica invisível, mas continua no mundo | não, continua no `group_text` |
| `state.start("Play")` | sai da lista de exibição | sim | não, continua em `this.group_text` |
| próximo `create` | `this.group_text` passa a apontar para um grupo novo | já tinha saído | sim, pelo coletor de lixo |
| `destroy` | anula as referências e destrói os tratadores de eventos | sim | sim, mas nunca é chamado no Save the City |

![Save the City](prints_readme/stc_atmos_lifespan.png)

Em Atmos, **o tempo de vida está restrito ao próprio bloco de código**.

1. 1. A letra nasce como uma task dentro da pool `all_letters`, declarada no bloco da Play();
2. Quando o jogador acerta a tecla, o `:typed` acorda o primeiro ramo, e a letra voa até a bomba;
3. O `par:any` termina quando a colisão com a bomba emite `:hit` para ela ou quando o voo termina;
4. A task termina e sai da pool;
5. Quando a bomba chega à cidade, `emit @all_letters :hit` encerra de uma vez todas as letras que restam.

### Recursos que acumulam

A princípio, o Save the City também não sofre com *lapsed listener* no sentido estrito. O teclado é consultado a cada quadro com `isDown`, o `onComplete` morre junto com o tween, o `restart` do botão deixa de disparar depois da troca de tela.
Mas ha dois recursos que acumulam durante a execução do jogo:

- **Sons.** A cada rodada, o `create` cria três objetos de som (`fire`, `exp` e `hit`). Na versão 1.1.3, não há como liberá-los, então são 3 objetos acumulados por rodada;
- **Botões.** Cada tela final cria um botão de restart novo. Ao ser criado, ele entra na lista de objetos clicáveis do motor (`game.input.interactiveItems`). A troca de tela desliga a entrada do botão, mas não o tira da lista, então o número de cópias cresce em 1 por rodada.

Em Atmos, cada letra criada em `Letter()` cria a sua própria camada de texto, com uma chave por letra e por frase. Essa layer não é apagada quando a task termina, apenas quando o `pico.pop()` é chamado no final da rodada. É o equivalente, no port, do `group_text` crescendo no Phaser. A diferença é que o `pop` libera tudo de uma vez. Mas, novamente, esse ponto é do pico-sdl e não da linguagem.

## Variáveis de controle

Tudo o que o jogo precisa lembrar entre um frame e outro (qual letra, qual frase, se a tecla está pressionada, se a partida acabou) fica guardado em campos do objeto da tela `this.` ou das letras, e é testado em condicionais dentro do `update`. 

| Variável | Descrição | Em Atmos |
|---|---|---|
| `this.dead` | "impede" o `update` de rodar depois que a bomba chega à cidade: `if (this.dead) return` | o `par:any` da `Play()` termina e seus ramos deixam de existir |
| `this.keyReset` | só aceita a tecla de novo depois que ela é solta | `await :key.dn` e `await :key.up [key=evt.key]` |
| `this.i` | posição da letra que o jogo espera na frase | a posição no próprio laço `loop k, letra in frase` |
| `this.level` | número da frase (faz a bomba cair na 2ª frase) | o contador do próprio laço `loop i in #sentences` (`if i == 2 => emit @bomb :start`) |
| `e.alpha` e `e.alive` | marcam a letra que já acertou a bomba ou saiu da tela | a task `Letter()` termina e sai da pool |

São **6 variáveis de controle no Phaser e nenhuma em Atmos**.

**`this.dead`.** Como não existe uma tela de fim, o `Play` continua ativo durante a explosão e a tela final. Sem testar essa flag, o jogo continuaria lendo o teclado, disparando letras, testando colisões e chamando `end()` de novo. Em Atmos, quando a bomba chega à cidade, o `par:any` simplesmente termina.

**`this.keyReset`.** O `isDown` é verdadeiro enquanto a tecla estiver pressionada. O `keyReset` é uma flag para evitar que o jogador marque dois pontos seguidos sem digitar como no caso do `e` em "keep" (tem que digitar um `e` e depois outro). Em Atmos, além do `:key.dn` o port espera a mesma tecla subir (`await :key.up [key=evt.key]`) antes de aceitar a próxima, sem flags.

**`this.i`.** Índice de um loop *rasgado* pelo update. No Phaser, `this.i` guarda a posição da letra que o jogo espera na frase entre as chamadas do update. Como o `update` é um *callback* que roda a cada quadro e precisa retornar, ele não pode ficar parado no meio de um laço. A mesma variável ainda serve de índice de dados (`fire_letter` usa `this.text[this.i]`), acumulando dois papéis.

**`this.level`.** É o contador do loop das frases, o laço de fora. O início fica no `create`, o avanço dentro do `draw_sentence`, e não há teste de fim. Quando a frase acaba, o jogo precisa zerar o contador de dentro e avançar o de fora juntos (`this.i = 0; this.draw_sentence();`). Ele também é lido por outras partes do jogo e as instruções somem quando ele vale 1,a bomba começa a cair quando ele vale 2.

**`e.alpha` e `e.alive`.** `alpha` é a transparência usada para desenhar e `alive` é o que o `forEachAlive` usa para escolher quais letras *vivas* percorrer. Ambas são usadas internamente pelo framework. O jogo usa as duas para marcar a letra como "morta" (alive recebe false). Em Atmos, a letra termina quando o seu `par:any` acaba e a transparência (`fade.alpha`) é só um dado de desenho.

## Laços de longa duração

Provavelmente um bom exemplo de **stack ripping** (porque tem um exemplo do laço inteiro e outro dele repartido).

Há dois laços que percorrem **a mesma frase** em situações distintas.

### Laço 1: criando as letras (`draw_sentence`)

```js
for (var i = 0; i < this.s.length; i++)
  if (this.s[i] != " ") {
    // cria a letra i na tela
  }
```

O laço passa por todas as letras da frase **de uma vez só** e cria cada uma na tela, na mesma chamada da função, sem esperar nada, **em menos de um quadro**.
Quando a função termina, o `i` some, mas a frase já está na tela então não importa mais. É um `for` normal, com um `i` local.

### Laço 2: esperando o jogador digitar a letra

O jogador pode **demorar** a digitar as letras: 1 segundo, 5 segundos ou simplesmente desistir e deixar a bomba cair.
Ou seja, é uma ação que pode (e deve) consumir mais de 1 quadro. Só que o `update()` não pode esperar, o **Game Loop não pode esperar**.

```js
for (var i = 0; i < this.s.length; i++) {
  espere o jogador apertar a tecla da letra i;
  dispare a letra i;
}
```
Como a versão acima não é possível:

- o contador, que seria o `i` local, virou **`this.i`**;
- a cada quadro, o `update()` olha o `this.i` para saber qual letra está esperando, testa a condição da tecla apertada e soma this.i += 1 se for verdadeira;
- no quadro seguinte, começa tudo de novo do topo da `update()`, olhando o `this.i` outra vez.

O "laço" existe espalhado pelas chamadas do `update`.

> callbacks cannot use long-lasting locals and loops



