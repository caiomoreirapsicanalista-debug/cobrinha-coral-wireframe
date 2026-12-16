# Cobrinha Coral · A primeira partida

**Caio Câmara Moreira · Studio Lobo Branco**  
Formação UI/UX Designer da DIO · Desafio Criando um Wireframe de Média Fidelidade

Uma pessoa recebe um link pelo celular. Ela quer jogar com obstáculos. Ao abrir a página, consegue descobrir o que vale um ponto, escolher o labirinto e começar sem consultar o manual?

**[Jogar o protótipo no navegador](https://caiomoreirapsicanalista-debug.github.io/cobrinha-coral-wireframe/)** · [Ver o roteiro de teste](roteiro-de-teste.md)

![A mesma tela de 390 × 844 px com Campo aberto e Labirinto selecionados. A marca de seleção, o desenho do tabuleiro e o botão mudam juntos.](images/comparacao.png)

[Ver o desenho editável no Figma](https://www.figma.com/design/h9bT5UMEih94Eepu62AnlN?node-id=1-2) · [Ampliar Campo aberto](images/campo-aberto.png) · [Ampliar Labirinto](images/labirinto.png)

## Como experimentar

Abra o protótipo pelo link acima. Para testar sem internet, baixe o projeto, extraia a pasta e abra **index.html** no navegador. O arquivo do Figma permite alternar as duas opções de uma mesma página. A versão em HTML permite jogar.

1. Compare **Campo aberto** e **Labirinto**. Observe as paredes, a marca de seleção e o texto do botão.
2. Comece a partida. Deslize no tabuleiro ou use as setas. Cada leão vale um ponto e faz a cobra crescer.
3. Atravesse as bordas livres e evite as paredes e o corpo da cobra. Para pausar, toque em **Pausar** ou use a tecla de espaço. A ajuda também pausa o jogo.

Os recordes ficam separados por tabuleiro no armazenamento local do navegador, quando disponível. Esta prova não envia dados para o portal. O placar começa em zero numa sessão sem recorde anterior.

## Do briefing ao desenho

A Cobrinha Coral é o Projeto Zero do Studio. O estudo parte de um produto real e concentra a experiência em uma decisão anterior à partida. A dificuldade de entender os controles é uma hipótese a investigar com jogadores.

| Decisão | Fundamento | O que observar |
| --- | --- | --- |
| Deixar Campo aberto marcado e as duas opções à vista | Lei de Hick | A pessoa consegue começar sem procurar outro menu? |
| Colocar a instrução de gesto logo abaixo do tabuleiro | Orientação e agrupamento de Bastien e Scapin | O primeiro gesto começa sobre a área de jogo? |
| Atualizar mapa, seleção e texto do botão juntos | Visibilidade do estado de Nielsen | A pessoa sabe qual modo vai iniciar antes de tocar em Jogar? |
| Manter o tabuleiro no mesmo lugar na partida | Consistência espacial | A pessoa reconhece onde deve interagir depois do toque? |
| Usar contorno, marca de seleção e texto | Redundância visual | É possível reconhecer a escolha sem depender de cor? |

### Tipografia e composição

A referência é uma janela de 390 × 844 px, com margens de 22 px e duas colunas de 167 px separadas por 12 px. A escala de cinza ajuda a examinar a hierarquia. Em telas baixas, os espaços diminuem e as miniaturas podem sair, preservando os rótulos e a ação principal.

A família Inter organiza a leitura. O título usa 32 px, os textos de instrução principais usam 16 px com entrelinha de 24 px e a ação usa 18 px. A Pixelify Sans fica nos números do placar como referência aos jogos de celular dos anos 2000.

A prévia amplia o leão e ilustra a cobra já crescida. Ao iniciar, a cobra ocupa sete casas em um campo de 24 × 14. A posição inicial da primeira captura é previsível para permitir a comparação entre modos. As capturas seguintes variam. O motor de colisão e pontuação foi reaproveitado do jogo do Studio.

## Verificação

Testes em Chrome com tamanhos de tela simulados, em 16/12/2026. O botão principal ficou visível em 320 × 568, 360 × 640, 375 × 667, 390 × 844, 414 × 896, 430 × 932, 768 × 1024 e 1440 × 960 px. A escolha alterou as paredes, o texto e a marca sem deslocar o tabuleiro nas oito dimensões.

Na simulação a 390 × 844 px foram testados início, gesto, setas, pontuação, pausa, ajuda, colisão, reinício, troca de modo e persistência dos recordes. Durante o teste, o primeiro toque depois de um deslize chegou a ser descartado. O tratamento do gesto foi ajustado e a sequência passou com um toque. A página funcionou sem solicitações externas.

### Próximo teste com pessoas

Ainda não há resultados de participantes. O [roteiro de observação](roteiro-de-teste.md) separa compreensão, escolha e gesto. A hipótese será revisada após o primeiro teste com alguém que nunca jogou.

## Arquivos

- [index.html](index.html) e [estilo.css](estilo.css) contêm a estrutura e a apresentação responsiva.
- [jogo.js](jogo.js) controla a interface e desenha os elementos em SVG. [motor.js](motor.js) contém as regras e [desenhos.js](desenhos.js) reúne as matrizes do jogo e os ícones.
- A pasta [images](images) reúne as prévias. A pasta [assets](assets) inclui as fontes e as licenças de [Inter](assets/inter.txt), [Pixelify Sans](assets/Pixelify-OFL.txt) e [Lucide](assets/lucide.txt).

[Enunciado do desafio na DIO](https://web.dio.me/lab/criando-um-wireframe-de-media-fidelidade/learning/9ba752d5-e4ec-48d2-8dd6-c8a50dcfa44a?back=/track/formacao-uiux-designer)
