# Como mostrar a consequência ao jogador

Pergunta: como fazer o jogador ver a consequência de cada ato, num jogo em
que tudo se move junto e o efeito demora?

Serve ao pilar 1 ("Cada ato tem consequência. Nada é neutro, e você vê o
efeito"), à decisão 002 (a lei mexe nas peças) e à 004 (a máquina pode não
cumprir). Aqui entra o caminho da lei pelas peças.

## Parte 1. O que os estudiosos dizem

### Pessoas erram com consequência que demora

Em experimentos de decisão com atraso entre o ato e o efeito, quase todas as
pessoas criaram oscilações grandes e caras: pediam demais, depois de menos,
depois demais de novo (STERMAN, 1989a). O motivo principal: elas não
percebiam como as próprias decisões voltavam sobre o ambiente, decidiam
olhando o agora e ajustavam devagar a partir de um ponto de partida
(STERMAN, 1989b).

**Isso questiona o pilar 1 como está escrito.** "Você vê o efeito" não
acontece sozinho quando o efeito demora: o jogador vê o número mudar, mas
liga a mudança à coisa errada. O atraso é realista, mas, se o jogo não mostra
o caminho, o jogador aprende errado.

### O que não chega à cabeça do jogador não existe

- O jogo vale pelo modelo que ele cria na cabeça do jogador, não pelo que o
  computador calcula. O que o computador simula e o jogador não percebe não
  vale nada para a experiência (SYLVESTER, 2013a; 2013b).
- Por isso, escolher a menor representação que sustenta as histórias que se
  quer contar, e não mostrar tudo (SYLVESTER, 2013b).
- O criador do SimCity dizia o mesmo: o modelo de verdade está na cabeça de
  quem joga. O primeiro modelo que o jogador faz pode estar errado, mas tem
  de ser simples o bastante para ele começar, e vai se corrigindo ao jogar.
  E o designer lê o modelo do jogador pelo que ele faz: quem constrói uma
  estrada num lugar mostra o que acha que ela vai causar (PEARCE, 2002).

### Jogo opaco pode ser bom, mas é outra coisa

Há jogos de dinâmica opaca que muita gente valoriza, onde é difícil ligar o
ato ao efeito. Quem joga começa de forma lógica e sistemática, tentando
descobrir as regras, e depois reage de jeitos diferentes
(KIRMAN; LINEHAN; FELTWELL, 2022). É uma escolha de design possível, mas
contrária ao pilar 1.

## Parte 2. O que os jogos fazem

### Victoria 3: explicar o número e prever antes de agir

- **Dicas dentro de dicas.** Passar o mouse num número mostra de onde ele
  vem; dentro dessa dica há outras, para ir mais fundo só onde se quer. A
  dica de cima fala do que importa agora; o detalhe fica embaixo
  (PARADOX DEVELOPMENT STUDIO, 2022c).
- **Previsão antes de agir.** Como as consequências se espalham por vários
  sistemas e seria preciso uma planilha para calcular, o jogo prevê o
  resultado antes da escolha (o saldo da semana ao trocar o método de
  produção, o lucro de um prédio antes de ampliá-lo), com a explicação da
  previsão também em dica (PARADOX DEVELOPMENT STUDIO, 2022c).
- **Mudança no tempo.** Mostrar como um valor mudou ao longo do tempo é
  citado pelos desenvolvedores como uma das partes mais difíceis e parte
  essencial do jogo. Usam gráficos e marcas de tendência
  (PARADOX DEVELOPMENT STUDIO, 2022c; 2022d).
- **Cor que engana.** Tiraram o verde e o vermelho do saldo do mercado,
  porque os jogadores liam vermelho como ruim e tentavam deixar tudo verde,
  quando o desequilíbrio não é ruim em si (PARADOX DEVELOPMENT STUDIO,
  2022d).
- **Críticas:** informação útil escondida duas dicas abaixo; previsões que
  às vezes erram (fórum e Reddit de jogadores, citados nos diários e
  discussões; sem fonte oficial).

### Democracy 4: os fios na tela

- **Fios ao passar o mouse.** Ao passar o mouse num ícone, acendem os fios
  dele com os outros. Verde é efeito positivo, vermelho é negativo, e quanto
  mais rápidas as setas, mais forte o efeito (GAMEPRETTY, [2020?]).
- **Cor é sinal, não julgamento.** Verde quer dizer "sobe", não "bom":
  subir o desemprego é verde e ruim. O jogo evita dizer o que é bom ou ruim
  para não tomar partido (GAMEPRETTY, [2020?]; POSITECH GAMES, [2020d?]).
- **Tela de detalhes.** Cada valor tem faixas mostrando cada coisa que entra
  nele e quanto, e gráficos de como mudou no tempo (POSITECH GAMES,
  [2020d?]; GAMEPRETTY, [2020?]).
- **Atraso e efeito escondido.** Muitos efeitos demoram várias rodadas, e
  alguns são escondidos de propósito, como situações que ainda não
  apareceram mas já estão sendo empurradas (POSITECH GAMES, [2020a?];
  GAMEPRETTY, [2020?]).

## O que isto mostra

1. **Os dois jogos resolvem de jeitos diferentes:**
   - o Democracy 4 desenha a conta na tela: o fio é o efeito;
   - o Victoria 3 explica o número e prevê antes de agir: a dica abre o
     caminho do número até a origem.
2. **Os dois tropeçaram na cor.** Verde e vermelho viram "bom" e "ruim" na
   cabeça do jogador, mesmo quando querem dizer outra coisa.
3. **O atraso é o problema central.** Os estudiosos mostram que pessoas leem
   errado a consequência que demora; os dois jogos usam gráfico no tempo, e
   o Democracy 4 ainda esconde parte do efeito.
4. **Nenhum dos dois mostra um efeito que se perde no caminho** (a lei que
   não chega como foi escrita), porque nenhum dos dois tem a máquina que não
   cumpre (ver `maquina-publica.md`).

## Perguntas para o design

Respondidas pelo autor em 18/nov; as respostas e o que mudou depois da
discussão estão na decisão `../decisoes/005-mostrar-a-consequencia.md`.

- O caminho da lei (lei, máquina, peças, índice) se mostra como fio, como
  explicação em camadas, ou dos dois jeitos?
- O jogo prevê antes de agir, ou o jogador descobre depois?
- Como mostrar o atraso para o jogador não ligar o efeito à coisa errada?
- A cor quer dizer "sobe e desce" ou "bom e ruim"? (pesquisa pendente)
- Como mostrar que a lei não chegou como foi escrita, e por quê?
