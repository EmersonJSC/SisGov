# O ciclo central de um turno

Construído com o autor a partir de 19/nov/2026, no formato MDA (ver
`README.md`). Rascunho: muda com o protótipo.

## 1. Estética: o que o jogador sente

Nas palavras do autor:

- **O peso da lei** que está passando.
- **O contexto** em que está: entender o que acontece no país e no mundo.
- **Sentir-se como um presidente se sente**, como um político popular se
  sente. Não só agradando: sob pressão de todos os lados:
  - grupos cobrando;
  - apoiadores cobrando;
  - a economia pressionando;
  - países de fora pressionando;
  - o Senado negociando;
  - juízes tomando decisões que o afetam.

**A referência e o contraste:**
- No Victoria 3, enquanto o jogo faz as contas, mostra ao lado o que está
  acontecendo: notícias do país e do mundo, eventos ligados. Alguns
  resultados das contas viram decisões ou informações, e isso faz sentir o
  país.
- No Democracy 4 há um pequeno jornal, mas pouco detalhado; na prática se
  olham quatro índices principais e a popularidade. Há gente saindo do
  partido e algumas decisões, mas pouco.

**No vocabulário do MDA** (`../estudo/mda.md`), isso parece ser:
- fantasia: ser o presidente;
- narrativa: as notícias e os eventos que contam o que acontece;
- desafio: a pressão de vários lados ao mesmo tempo.

**Pilares a que serve:** 1 (cada ato tem consequência: o peso da lei) e 4
(o Estado por dentro: o Senado, os juízes, a máquina).

## 2. Dinâmica: o que acontece quando roda

Semente, do autor: **resultados das contas viram decisões ou informações.**
O que o sistema calcula chega ao jogador como evento para decidir ou como
notícia para entender.

### A pressão não vem toda de uma vez

Cada fonte de pressão tem a sua responsabilidade, e a sua função na
mecânica. Não chegam todas juntas.

**Limite por agentes, não por regra.** Em vez de "não pode", "não deve" ou
"não dá para subir além disso", o Senado e o STF agem como agentes que
limitam. Combina com o estudo de quem pode vetar: quanto mais atores
precisam concordar, mais difícil mudar (`../estudo/caminho-que-ganha-de-todos.md`,
parte 4).

### O turno, na ordem do jogador

A ordem é do jogador; algumas coisas são alertadas na tela.

1. **Ao passar o turno**, o jogo mostra:
   - o jornal;
   - os índices que mudaram e como mudaram;
   - o que o Senado decidiu (pode vir nas notícias).
2. **Depois**, o jogador pode ver as leis e mudá-las.
3. **E olhar a mesa**, com os papéis: pedidos, partido, Senado, Judiciário.

**A mesa não pode sobrecarregar**: tem limite de papéis.

**O papel não atendido vence, e nunca sem consequência**, por mínima que
seja. A consequência depende do papel:
- ignorar o papel de veto de uma lei: a lei passa (como no Brasil, onde o
  silêncio do presidente no prazo vale como sanção: BRASIL, 1988, art. 66,
  § 3º);
- ignorar o papel de um aliado: o aliado sente;
- ignorar algo da população: a população sente.

## 3. Mecânica: as regras

### Mínimo do protótipo (proposta da IA, 19/nov, para o autor cortar)

Aprovado pelo autor: três tipos de papel, duas pressões vivas (população e
Senado), economia só como orçamento, sem juízes nem países de fora. Os
números são para começar e se ajustam jogando.

**Peças**
- **3 pops:** trabalhadores, classe média, ricos. Cada um tem renda e
  satisfação com o governo.
- **2 grupos:** sindicato (sai dos trabalhadores) e empresários (sai dos
  ricos). A força de cada um é a conta de quantas pessoas e quanta riqueza
  (decisão 003).
- **A máquina:** força (quão bem cumpre). A lei de gasto entrega só a parte
  que a força permite; o resto se perde no caminho (decisões 004 e 005).
- **Orçamento:** receita dos impostos menos o gasto das leis. Rombo vira
  dívida e inflação, e a inflação come a renda dos pops.
- **Senado:** cadeiras divididas entre o partido do jogador, aliados e
  oposição. Vota as leis.

**3 leis, cada uma com quem ganha e quem perde (decisão 006)**
- **Imposto sobre os ricos:** mais receita; os ricos perdem renda e os
  empresários se irritam.
- **Verba da saúde:** gasto que melhora a vida dos trabalhadores e da classe
  média, na medida da força da máquina.
- **Concurso público:** a força da máquina sobe devagar; os aliados perdem
  os cargos que trocavam por apoio, e o Senado fica menos favorável.

**A mesa: até 3 papéis por turno; papel não atendido vence no fim do turno**
- **Sanção ou veto:** o Senado aprovou uma lei; se o jogador ignora, ela
  passa.
- **Pedido de aliado:** um cargo ou uma verba; atender custa orçamento (ou é
  impossível com o concurso em vigor); ignorar faz o aliado votar contra.
- **Pedido da população:** um grupo pede uma lei; ignorar baixa a
  satisfação de quem pediu.

**Começo, eleição e fim**
- **Promessa:** no começo, o jogador promete um número em um índice (ex.:
  renda dos trabalhadores, rombo zerado).
- **Eleição** a cada mandato: cada pop vota pela satisfação e pela promessa
  cumprida. O termostato puxa a opinião contra a direção do governo, e o
  partido no governo sofre desgaste (decisão 006).
- **Trindade:** chapa pura ou com vice de um aliado (o aliado dá mais
  cadeiras no Senado, mas o vice não é do partido). Perde quem fica sem
  presidente e sem vice (decisão 006).

**O turno:** relatório (jornal, índices que mudaram, o que o Senado
decidiu) → leis → mesa → passar o turno.

**O que o protótipo testa**
- A mesa com limite, mais o papel que vence, dá peso ou só cansa?
- Promessas diferentes pedem leis diferentes?
- Dá para se manter no poder sem cumprir a promessa?
- O jogador entende por que o número mudou?

### O protótipo (19/nov)

`../prototipos/ciclo-central/index.html`, descartável. Abre com o servidor
`prototipo` do `.claude/launch.json` (http://localhost:8765/ciclo-central/).
O autor achava que não devia ser feito, porque as perguntas se respondem no
jogo; pediu para fazer e ver o que sai.

O que as partidas automáticas da IA mostraram (com números inventados, não
são conclusões):
- **A mesa tem dente.** Quem ignora tudo perde feio: o corte de imposto do
  Senado passa pelo silêncio, vem o rombo, a inflação e a derrota. No
  primeiro turno jogado na tela, ignorar o aliado fez ele votar contra, e a
  verba da saúde caiu no Senado.
- **O caminho dominante aparece e depende do número.** Na primeira versão,
  dizer sim a tudo vencia as duas eleições sem cumprir promessa nenhuma. A
  causa era um número da IA (aprovação de graça por dizer sim); tirado, o
  caminho sumiu. Isso dá razão em parte ao autor: as perguntas 2 e 3
  (promessa e poder) dependem do equilíbrio, que só o jogo de verdade
  responde; o protótipo responde melhor as perguntas 1 e 4 (a mesa pesa? o
  jogador entende o porquê?).
- **Parado na terceira rodada de ajuste**, como manda a regra: o resto do
  ajuste é do autor, jogando.

### O que o autor sentiu jogando (19/nov)

"Deu peso inicialmente, cansou posteriormente." Depois de deixar as leis que
queria, sobram só as decisões da mesa, que se repetem; mas, na maioria,
tudo bem.

Leitura da IA: a pergunta 1 respondeu "a mesa pesa enquanto há coisa nova".
O cansaço vem de três coisas do protótipo, que o design precisa resolver:
- **Poucos tipos de papel, que se repetem.** O interessante uma vez pode não
  ser interessante dez vezes (MEIER, 2012).
- **O mundo para depois que as leis estão postas.** Nada empurra o jogador a
  rever as leis: falta o termostato agir sobre elas, falta crise, falta a
  economia mudar sozinha.
- **A mesa tem sempre o mesmo volume.** Com o país calmo, ela podia trazer
  menos; com o país em crise, mais e mais pesado.

O autor confirmou a primeira: papéis variados, e papéis que geram outros
papéis (uma decisão de hoje traz um problema novo amanhã).

**Pergunta 4 (o jogador entende por que o número mudou?): não.** Nas
palavras do autor: não houve indicador; nada mostra as consequências, só a
explicação depois; o jornal ficou sem assunto no terceiro turno. Mostrar que
uma coisa subiu não explica por que subiu: sem a lei dizer que o imposto
sobre os ricos traz insatisfação a tal grupo, o jogador pode não chegar a
essa conclusão. Por isso é preciso mostrar, de forma intuitiva, onde cada
lei mexe, e uma previsão do que pode acontecer ao mudá-la.

Leitura da IA: confirma o estudo da consequência (o que não chega à cabeça
do jogador não existe) e a decisão 005 (fio que mostra onde a lei mexe,
previsão com incerteza). Dois cuidados:
- o jornal secou porque a semente da dinâmica ("resultados das contas viram
  informações") não estava no protótipo: as notícias eram frases fixas, não
  saíam das contas;
- previsão exata demais mata a descoberta; pela decisão 005, mostrar onde a
  lei mexe e o tamanho provável, e deixar parte do porquê para descobrir.

### Segunda volta do protótipo (19/nov)

Pedida pelo autor depois da pergunta 4. Muda só como o jogo mostra, não as
regras (a não ser a incerteza da máquina):
- **Onde a lei mexe:** debaixo de cada lei, as peças que ela toca e a
  direção (↑ ↓, a favor, contra), sem cor de bom ou ruim (decisão 005).
- **Previsão aproximada:** o que muda se a lei passar ou for revogada,
  só no efeito direto (renda dos pops e saldo). A faixa vem da máquina: a
  entrega passou a variar até 20% para cima ou para baixo a cada turno, e a
  previsão faz a conta nos dois extremos. Junto, quantos votos a lei tem
  hoje no Senado. O que vem depois (inflação, termostato, satisfação) fica
  para descobrir.
- **Jornal saindo das contas:** cada número que mudou o bastante no turno
  vira notícia (renda, satisfação, inflação, rombo, força da máquina,
  quanto da verba chegou na ponta, lealdade dos aliados, força dos grupos,
  contagem até a eleição, andamento da promessa, pesquisa). As maiores
  mudanças vêm primeiro, até seis por turno. Diz o quê, não o porquê.

Visto pela IA numa partida automática: o jornal teve assunto nos nove
turnos. Uma coisa para o autor notar: com o concurso aprovado e cargos
dados, a previsão diz "força +3 por turno", mas a força cai, porque as
indicações tiram força. A previsão erra por só olhar o efeito direto; fica
para o autor dizer se isso é descoberta ou engano.

**O autor jogou a segunda volta (19/nov):** "agora entendi melhor o
porquê". A pergunta 4 passou de não para sim, em parte. Onde a lei mexe, a
previsão e o jornal das contas entram no design como caminho de mostrar a
consequência (decisão 005 confirmada no teste). Em aberto: a previsão que
erra por olhar só o efeito direto (o caso do concurso).

### Fim do protótipo (19/nov)

O protótipo para na segunda volta. Ele testou o básico da primeira parte do
jogo (lei → pops → política → eleição), e isso foi respondido: a mesa pesa
enquanto há coisa nova, e o jogador entende o porquê quando a lei mostra
onde mexe. O cansaço que sobrou ("o mundo para") não se resolve aqui: a
economia é outra parte do jogo, maior, com desenho próprio (palavras do
autor). Uma terceira volta foi proposta pela IA e descartada: seria fazer o
jogo dentro de um código descartável.

## Ideia, decisões e premissas

- Ideia: visão (`visao.md`), estudos do Victoria 3, do Democracy 4 e da
  consequência.
- Decisões: 002 a 006.
- Premissas: (a registrar)
