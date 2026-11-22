# O ponto doce da lei

Pergunta: existe, no mundo real, um valor certo para uma lei? Esse valor
muda com o mundo? E o que reage quando a lei passa do ponto?

Serve a `../design/leis.md`, linha 4.5 (ponto doce e regulador), que entrou
no mínimo como o remédio para o "ponto limite" do Victoria 3
(`economia.md`, parte 2): achada a melhor combinação de leis, quase não há
motivo para mudá-la. O GDD antigo (4.5) propunha: o valor certo vem do
mundo, e um número do mundo (o regulador) o move. Aqui se confere se a
pesquisa sustenta isso.

## 1. O imposto tem pico, mas a altura é disputada

- Num modelo com pessoas de produtividade diferente, a alíquota do topo que
  dá mais receita fica em 73%, se a renda declarada dos mais ricos reagir
  pouco ao imposto (elasticidade 0,25). O número depende inteiro dessa
  reação: com mais reação, o pico cai (DIAMOND; SAEZ, 2011).
- Crítica: os 73% não são a alíquota do imposto de renda, e sim a soma de
  tudo o que cai sobre a mesma renda (renda, folha, consumo, em todos os
  níveis de governo), e costumam ser lidos errado (REYNOLDS, 2019, lido pelo
  resumo). Outro modelo, que olha o tempo longo, põe o pico mais alto.

**Para o jogo:**
- Confirma a curva com pico (a curva de Laffer) e que o pico não é uma
  constante: depende de quanto o povo esconde ou leva a renda embora. O 0,6
  do GDD antigo é só número de partida.
- **O pico conta a soma.** Se cada imposto tiver o seu pico sozinho, o
  jogador espalha a carga em muitas leis e escapa do limite: vira o caminho
  que ganha de todos (decisão 006). O pico tem que olhar tudo o que cai
  sobre o mesmo pop.
- A altura do pico é premissa disputada: vai ao registro de premissas.

## 2. O salário mínimo certo é relativo ao salário do meio

- Numa revisão encomendada pelo governo britânico, a melhor evidência diz
  que o mínimo quase não tira emprego até uns 59% do salário mediano (o do
  meio da fila); em regiões mais pobres dos Estados Unidos, até 81%. O autor
  avisa que há estudos contrários. Quando o emprego não cai, o ajuste vem por
  outro lado: preço mais alto, menos vagas abertas, menos troca de
  empregado (DUBE, 2019).

**Para o jogo:**
- O valor certo do mínimo não é um número fixo: é uma fração do salário do
  meio. Isso já é um regulador: quando a economia cresce e o salário do meio
  sobe, o mesmo mínimo passa a valer menos; numa recessão, o mesmo mínimo
  fica caro. O jogador volta à lei porque o mundo mudou, não porque a lei
  mudou.
- Passar do ponto não tem uma reação só: o desemprego é uma, o preço é
  outra.

## 3. No Brasil, o mínimo também chega ao informal

- No Brasil, muitos trabalhadores sem carteira ganham exatamente um salário
  mínimo (pelo menos 14% dos informais, segundo os dados do estudo), e o
  mínimo é usado como medida para fixar outros salários: o "efeito farol"
  (NERI; GONZAGA; CAMARGO, 2001, lido pelo resumo e pela OIT). Outra
  leitura, a dos modelos de concorrência, diz que o mínimo tira emprego com
  carteira e empurra gente para a informalidade (mesmos textos).

**Para o jogo:** a "fuga da regra" do GDD antigo (mínimo alto empurra para a
informalidade) existe como uma das leituras, não como fato. No Brasil, o
informal também segue o mínimo. As duas coisas podem acontecer juntas:
parte foge, parte é puxada. Premissa disputada.

## 4. Proibir cria mercado ilegal

- A proibição das drogas reduz o consumo, mas não muito, e cria um mercado
  ilegal em que as disputas se resolvem pela violência, porque quem já foge
  da polícia pelo tráfico tem pouco a perder com o crime violento. Nos
  Estados Unidos, os assassinatos subiram depois de 1910, quando os estados
  proibiram drogas e álcool (MIRON; ZWIEBEL, 1995).
- Cuidado: o artigo é um argumento de um lado ("o caso contra a
  proibição"), não uma revisão neutra.

**Para o jogo:** a fuga da regra também vale no eixo social: proibir ao
extremo faz surgir um mercado por fora da lei. Liga com a lei de drogas ou
armas que o eixo social pede (`../design/leis.md`, 4.17).

## 5. A regra que segue o mundo: o juro

- A regra de Taylor descreve o juro do banco central americano de 1987 a
  1992: ele sobe quando a inflação passa da meta e quando a economia
  esquenta, e desce no contrário. O próprio autor diz que é uma regra de
  exemplo, não para seguir de forma mecânica (TAYLOR, 1993).

**Para o jogo:** é o exemplo mais limpo de regulador: o juro certo de hoje
não é o de amanhã, porque a inflação muda. Mas o juro ainda não está no
mínimo: a economia marca o banco central como estudo (`../design/economia.md`,
linha 5). Fica guardado para quando ele entrar.

## 6. O Victoria 3 admitiu o problema

- Os próprios desenvolvedores escreveram que, depois de abolir a servidão,
  o jogador podia ignorar a questão da terra pelo resto da partida, e
  criaram leis novas de reforma agrária para isso (PARADOX DEVELOPMENT
  STUDIO, [2023e?]).

**Para o jogo:** confirma o "ponto limite" pela boca de quem fez o jogo, e
mostra o remédio que eles usaram: mais leis. O remédio do GDD antigo é
outro, um valor certo que anda com o mundo. Os dois não brigam, mas o
segundo serve para as leis que já existem.

Ficam fora, por não conferidos: SimCity 2000, Civilization IV e Victoria 2,
citados no GDD antigo.

## O que isso sugere (para o autor decidir)

**O autor (21/nov):** a ideia entra no andar de cima: apertar a regra até um
ponto funciona; passar do ponto faz a fuga crescer. As sugestões abaixo,
como regra, ficam para a descida.

1. **O ponto doce existe e anda com o mundo.** No mínimo, três formas tiradas
   da pesquisa (a forma, não o número): o imposto com pico por país, o
   salário mínimo medido pelo salário do meio, o juro pela inflação
   (quando o banco central entrar). Números de partida, "a ajustar no teste".
2. **O pico do imposto conta a soma** do que cai sobre o mesmo pop, não cada
   lei sozinha.
3. **O regulador é um número que já existe** no jogo (salário do meio,
   inflação, o ciclo irregular aceito em 21/nov), não um número novo. É o
   ciclo que faz o jogador voltar à lei.
4. **A fuga da regra entra no mínimo como a reação do extremo:** imposto
   alto, renda escondida e rico que sai; mínimo alto, informalidade e
   preço; proibição, mercado ilegal. Isso dá a forma ao que `leis.md` (passo
   técnico, item 2) pede: algo que reaja, para o 100% não ser dinheiro de
   graça. O tamanho da reação continua sendo descoberto jogando. A reação
   mexe em peças (pops que viram informais, renda que some), não soma ponto
   em índice (decisão 002).
5. **A altura de cada ponto é premissa disputada:** vai ao registro de
   premissas, e cada mídia conta do seu jeito.
