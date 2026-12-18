# Caixa da estação de ignição (Fusion 360)

STEP exportados do documento Fusion `ignicao_ddpth`, já na orientação de impressão
(peça apoiada em z = 0). Unidades em mm.

| Arquivo | Corpos | Como imprimir |
|---|---|---|
| `ignicao_base.step` | Base | Piso na mesa, sem suporte. Pontes de no máximo 15 mm (recortes das chaves). |
| `ignicao_tampa_A_letras.step` | Tampa A + 8 corpos `Logo` + 11 corpos `Letras` | Topo para cima, com logo e letras em relevo. Precisa de suporte embaixo da chapa (ver abaixo). |
| `ignicao_tampa_B.step` | Tampa B | Topo na mesa. |
| `ignicao_clipe_antena.step` | Clipe da antena | Como está, rasgo para baixo. |
| `ignicao_travas_bateria.step` | 2 travas | Deitadas. |

## Letras coloridas (tampa A)

Logo e textos ficam em relevo de 2 mm sobre o topo, em corpos separados.
A fonte é Arial Black de 6 mm, com traço de 1,2 a 1,5 mm. No modelo, o logo e
"conexão" estão em branco e "ARM" em vermelho.

- **Troca de cor por camada (um filamento só):** a chapa da tampa termina em
  z = 6,0 mm. Ponha a troca de filamento (M600 ou pausa) no começo da camada de
  6,0 mm. Assim há uma troca só e quase nada é purgado.
- **Suporte:** a tampa precisa ir com o topo para cima. Por isso a parte de baixo
  da chapa (cerca de 130 cm², 3 mm acima da mesa) precisa de suporte. Use
  suporte em árvore.
- **Alternativa sem suporte:** imprima o corpo `Tampa A` sozinho, com o topo na
  mesa. Imprima os corpos `Logo` e `Letras` deitados, na cor que quiser, e cole
  em cima.

## Bateria e carregador do ESP

- **Baterias:** duas 18650 em paralelo (1S), deitadas ao longo do comprimento,
  lado a lado no vão central do berço. O vão mede 43,2 × 75 mm (x 135,1–178,3,
  y −177 a −101,9). Com células de 65 mm, sobram 2,2 mm de cada lado, 2 mm entre
  elas e 5 mm em cada ponta, o que dá para célula com proteção (até uns 69 mm) e
  para os contatos. Por cima ficam a 0,2 mm das travas. Os fios saem por um furo
  Ø6 na parede da frente do berço.
- **Carregador (TP4056 USB-C com proteção, 28 × 17,5 mm):** fica em pé na baia
  direita do berço (x 179,9–191,1), ao longo do comprimento. Encaixa em uma
  ranhura de 2 mm no piso e se apoia em dois apoios. Os componentes ficam virados
  para a parede do berço, e os fios saem por um furo Ø6 nessa parede. O topo do
  módulo fica cerca de 2 mm abaixo da placa principal e 0,7 mm abaixo das travas.
  Um ponto de cola quente segura a placa.
- Ligue as células em B+/B− e a carga (boost de 5 V) em OUT+/OUT−.

## USB de debug

A abertura fica na parede de trás, em frente ao micro-USB do ESP32 DevKit V1:
13 × 11 mm, centro em x 163,75 e z de 34 a 45 no modelo. A altura considera o
DevKit em soquete, com a placa dele 11,5 mm acima da placa principal, como no
modelo do KiCad. O conector fica cerca de 10 mm para dentro da face externa, e
por isso a abertura deixa passar o corpo do plugue (até 11 × 8 mm).

## Folgas e fixação

- Abas das tampas: 0,2 mm por lado em relação à parede e às colunas.
- Rabo de andorinha do clipe da antena: 0,2 mm.
- Furo do conector GX16: Ø16,4 mm. O furo horizontal impresso fecha um pouco.
- Colunas: furo-guia de Ø2,5 mm para parafuso M3 autoatarraxante.

Sugestão de fatiamento: camada de 0,2 mm, bico de 0,4 mm e 3 perímetros.
