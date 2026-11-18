# Democracy 4: como as leis se montam e se mostram

Pergunta: como o Democracy 4 monta uma lei por dentro e como a mostra ao
jogador?

Serve à regra da mistura da visão (a lei tem a cara do Democracy) e à
decisão 002.

Fontes: o guia oficial de modificação do jogo (Positech), o blog do autor do
jogo, Cliff Harris, e matérias de imprensa. O guia de modificação mostra os
arquivos do jogo por dentro, então é a fonte mais segura de como a conta é
feita. Alguns textos são do Democracy 3, o anterior; marco quando for.

## As peças

| Peça | O que é |
| --- | --- |
| **Lei (política)** | Algo que o governo liga, desliga e regula numa barra (de fraca a forte). |
| **Valor** | Um número do país entre 0 e 1: educação, tecnologia, crime, PIB… |
| **Situação** | Um problema ou uma conquista que aparece quando um valor passa de um limite: crise de habitação, alta criminalidade. |
| **Eleitor e grupo** | Eleitores simulados, cada um em vários grupos ao mesmo tempo (aposentados, motoristas, socialistas…). |
| **Ministro** | Cuida de um departamento e dá o capital político. |
| **Capital político** | A moeda para mudar leis. |

## A conta: tudo é uma rede de neurônios

1. **Tudo é simulado do mesmo jeito.** Eleitor, grupo, lei e evento são
   "objetos", ligados entre si por "efeitos". O autor chama de uma rede
   neural (POSITECH GAMES, [2020a?]; HARRIS, 2021). A ideia veio de um livro
   sobre criar um chimpanzé artificial (SOFTPEDIA, [2013?]).
2. **O efeito é uma fórmula da barra.** Cada efeito diz o alvo, a conta e o
   atraso. O exemplo do guia: "Educação, 0,04 + 0,04 × barra, 4". Com a barra
   no meio, a lei soma 0,06 na educação (POSITECH GAMES, [2020b?]).
3. **O atraso (inércia) é uma média.** O número do fim faz o efeito ser a
   média das últimas N rodadas da barra: com 4, a mudança leva até 4 rodadas
   para pegar inteira (POSITECH GAMES, [2020a?]).
4. **O valor é a soma do que chega nele.** Cada valor fica entre 0 e 1 e
   recebe os efeitos de leis, situações e de outros valores
   (POSITECH GAMES, [2020a?]).
5. **A situação liga e desliga por limite.** Tem um valor de entrada, um
   limite para começar e outro para parar, e enquanto dura empurra outros
   valores e tem custo e receita por rodada (POSITECH GAMES, [2020c?]).

Resultado: a lei soma direto no valor ("+0,06 em educação"), com atraso. É o
"jeito 2" da decisão 002: soma ponto, sem peças contadas no meio.

## Quanto custa uma lei

Cada lei tem, no arquivo (POSITECH GAMES, [2020b?]):
- **capital político** para criar, para cancelar, para subir e para baixar a
  barra;
- **custo por rodada** no mínimo e no máximo da barra, com multiplicadores do
  país e do ministro;
- **receita por rodada**, do mesmo jeito (para impostos);
- **tempo para implantar ou cancelar**, que muda com a competência do
  ministro;
- **leis opostas**, que não convivem;
- **pré-requisitos** para a lei estar disponível;
- **o departamento**, que decide em que parte da tela ela fica e qual
  ministro responde por ela.

O capital político vem dos ministros, e eles dão mais quanto mais leais
estão. A lealdade depende de como o governo trata os grupos do ministro
(WIKIPEDIA, 2026a; fórum de jogadores, sem confirmação oficial).

## O eleitor

- Cada eleitor está em vários grupos ao mesmo tempo, com pesos diferentes
  (STEAM, [2013?], sobre o Democracy 3). Ninguém é só "socialista".
- Votar ou não depende de filiação ao partido, de quanto ele sente, da
  campanha e de uma vontade própria de votar (HARRIS, 2021).
- O idoso muda pouco de opinião; o jovem muda muito (HARRIS, 2021).
- Há um cansaço natural com quem está no governo há muito tempo
  (HARRIS, 2021).

## A cara: como a lei se mostra

1. **Uma teia de ícones.** A tela inteira é uma rede de ícones de leis e de
   problemas, agrupados por setor da sociedade (PC GAMER, [2013?]).
2. **Bolhas ligadas a bolhas.** Cada ícone é uma bolha de lei ou de problema
   ligada às bolhas relacionadas, como neurônios ligando partes do cérebro
   (PC GAMER, [2013?]).
3. **Problema bom e problema ruim.** A situação boa aparece em verde e a
   ruim em vermelho (POSITECH GAMES, [2020c?]).
4. **A barra.** Cada lei se regula numa barra de intensidade
   (PC GAMER, [2013?]).
5. **A tela foi o mais difícil.** O autor disse que levou muito tempo para
   acertar, porque não conhecia outro jogo de estratégia com uma tela
   complexa e só de ícones abstratos (SOFTPEDIA, [2013?]).

A tela mostra a rede da conta: a bolha e o fio na tela são o objeto e o
efeito da conta.

## Ligação com as decisões

- A **cara** (bolha, fio, cor, barra, setores) é o que a visão quer trazer.
- A **conta** (a lei soma direto no valor) é o que a decisão 002 deixa de
  fora.
- No Democracy 4 as duas coisas nascem juntas: o fio na tela é o efeito da
  conta. Separando as duas, o fio do SisGov precisa mostrar outra coisa: o
  caminho da lei pelas peças.
