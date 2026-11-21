# A cor: como mostrar o que mudou sem dizer se é bom ou ruim

Pergunta: como os jogos e os gráficos usam a cor para mudança e direção, e
dá para fazer isso sem dizer "bom" ou "ruim"?

Serve à Tela (`../design/tela.md`) e à decisão 005, que deixou pendente a
cor sem bom e ruim. Pedido do autor (20/nov): "vamos ver como outros jogos
resolveram isso".

## 1. O comum nos jogos: verde é bom, vermelho é ruim

- No Democracy 4, os fios que ligam leis e números são verdes quando o
  efeito é positivo e vermelhos quando é negativo; quanto mais rápidas as
  setas, mais forte o efeito (DEMOCRACY 4..., [2020?]).
- Um jogador daltônico reclamou no fórum oficial que, para ele, os fios
  finos têm todos a mesma cor (REQUEST..., [2020?]).

**Para o jogo:** a referência mais próxima do nosso mapa faz o contrário do
que queremos. O verde e o vermelho julgam o efeito, e ainda falham com quem
é daltônico.

## 2. A cor não tem sentido neutro

- **Vermelho e azul são cores de partido.** Nos Estados Unidos, vermelho
  para os republicanos e azul para os democratas virou convenção na
  eleição de 2000, quando o mapa da recontagem da Flórida ficou semanas na
  TV; antes, as cores variavam de emissora para emissora (SMITHSONIAN
  MAGAZINE, [2012?]). No Brasil, a bandeira e a estrela do PT são vermelhas
  (FUNDAÇÃO PERSEU ABRAMO, 2006).
- **O mesmo vermelho diz coisas opostas.** Na bolsa da China continental,
  vermelho é ação subindo e verde é ação caindo, o contrário dos Estados
  Unidos (MARKETPLACE, 2015).

**Para o jogo:** num jogo político, vermelho e azul podem ser lidos como
lado (esquerda ou direita), e não como "mudou". E o que parece intuitivo
depende de onde o jogador vive.

## 3. O que as regras de acessibilidade pedem

- Nenhuma informação essencial deve depender só da cor; ela vem junto com
  forma, ícone ou texto. Laranja contra azul funciona para os três tipos
  mais comuns de daltonismo, e um contraste de claro e escuro cobre mais
  casos (GAME ACCESSIBILITY GUIDELINES, [2024?]).
- Nos gráficos científicos, os mapas de cor em arco-íris e em vermelho e
  verde distorcem os dados e não são lidos por quem é daltônico; a escala
  boa vai de um tom claro a um escuro, com passos iguais (CRAMERI;
  SHEPHARD; HERON, 2020).

## O que isso sugere (para o autor decidir)

Separar três coisas que o GDD antigo misturava na cor:
1. **Para onde foi** (subiu ou desceu): pela forma, uma seta, e não pela cor.
2. **Se mudou ou não, e quanto:** pelo brilho, aceso ou apagado, do claro ao
   escuro.
3. **Se é bom ou ruim:** a tela não diz. Quem julga é o jogador, pela
   promessa e pelos grupos que ele quer agradar.

Vermelho e azul ficam fora do "mudou", porque lembram partido. Qual par de
cores usar, e onde, é do grau de baixo.
