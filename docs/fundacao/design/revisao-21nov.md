# Revisão da fundação (21/nov/2026)

Pedida pelo autor: ler tudo o que a fundação escreveu desde 18/nov e dizer,
com olho de dono de estúdio de jogos, se faz sentido com o que queremos e
estudamos, se o caminho está certo e se temos o suficiente. Leitura da IA,
para o autor decidir. Nada aqui é decisão.

## O veredito

A base é boa, melhor que a da maioria dos projetos pequenos: visão clara,
quatro pilares, sete decisões com fonte que não se contradizem, um protótipo
jogado que respondeu perguntas de verdade, e cada bloco com o corte entre
"mínimo" e "depois". A direção está certa.

O método saiu do trilho. O papel correu na frente do teste, o mínimo cresceu
até virar o jogo inteiro, e a parte que é o foco (a economia flutuando com
as leis) é a menos desenhada. Temos o suficiente para um segundo protótipo;
não temos o suficiente para escrever as regras de todos os blocos sem
testar, e tentar isso repete o 16-17/nov ("cada conserto abria outro
buraco"), agora no papel.

## O que está forte

1. **As decisões conversam.** 002 (a lei mexe nas peças), 003 (o ciclo do
   Victoria), 004 (máquina com tamanho e força), 005 e 007 (como mostrar),
   006 (custo, promessa, trindade). Nenhuma briga com outra.
2. **O protótipo funcionou como deve.** Mostrou que a mesa pesa enquanto há
   coisa nova e que o jogador só entende o porquê quando a lei mostra onde
   mexe. Duas perguntas respondidas jogando, não discutindo.
3. **Há disciplina de corte no papel.** Todo bloco tem a sua lista de
   "depois".
4. **As fontes.** O estudo tem grau de trabalho acadêmico (TCC).

## Os problemas, do mais grave ao menor

1. **Duas regras da fundação se contradizem.**
   - Regra 9 (19/nov, `../README.md`): nenhum documento novo abre antes de
     o anterior virar teste jogado.
   - Regra do mínimo (20/nov, `README.md`): todo o mínimo se desenha antes
     do código, para que na hora de construir não seja preciso pensar
     mecânica.
   Desde 19/nov abriram nove arquivos de design (economia, sociedade, leis,
   política, mídia, mundo, eventos, tela, instituições), e nenhum virou
   teste. Só o ciclo central foi jogado. É preciso escolher uma das duas.

2. **O mínimo não é mínimo.** Somando o que cada bloco marcou como mínimo:
   50 leis, duas casas, coalizão com termômetro e moedas, medida provisória,
   veto, quórum, impeachment, dois turnos, campanha, fichas de juízes e
   governadores, emissoras com dono, lado, audiência e credibilidade, países
   na bússola, eventos com ritmo, estados com mistura de setores, empresas
   com dono e prédios, ciclo e choque, dois eixos da bússola, grupos, o mapa
   inteiro, o começo da partida em seis passos com as caixas de ministérios,
   a mesa, duas camadas da SisGovpedia e a popularidade de cada lei para
   cada pop. Isso é um jogo completo. O protótipo tinha 3 pops e 3 leis; a
   distância entre os dois é enorme. E o foco do mínimo (autor, 21/nov:
   mercado e empresas com as leis, o Senado e a população) não pede juízes,
   governadores, emissoras com credibilidade nem caixas de ministérios.

3. **O foco é o que está menos desenhado.** A economia do mínimo tem seis
   linhas e nenhuma regra. A frase central dela, "mexe-se nas leis, as leis
   mudam as empresas, e as empresas mudam os prédios", não diz como. O
   protótipo tinha a economia só como orçamento. Enquanto isso, a tela é o
   arquivo maior da fundação (cerca de 2.500 palavras). A prioridade está
   invertida.

4. **Não sabemos quais peças existem, e é disso que tudo depende.** Pela
   decisão 002, a lei só age mexendo em peças. As peças do mínimo hoje são:
   pops (renda, satisfação, custo de vida), empresas (dono, prédios), preço
   por setor, orçamento, máquina (tamanho e força), grupos, Senado. As
   fichas das instituições (21/nov) inventaram peças que nenhum bloco tem:
   doentes, leitos, crimes, usinas, fiscais. Ou o mínimo ganha essas peças
   (e o escopo explode), ou as leis de serviço agem pelas peças que já
   existem. Essa é a pergunta de verdade por trás do "nosso método" do
   serviço, e ela não foi feita.

5. **As 50 leis estão no lugar errado do plano.** `leis.md` deixa a escolha
   das 50 para o passo técnico. Mas são as leis que dizem quais peças o
   mínimo precisa (e quais instituições acendem). Escolher as leis é design,
   e vem antes das regras.

6. **Contradição sobre a máquina.** `instituicoes.md` e `leis.md` (4.18)
   falam dos "quatro números da máquina (decisão 004)". A decisão 004 tem
   dois eixos (tamanho e força); os quatro números (verba, necessidade,
   rendimento, corrupção) são do GDD antigo, de que o autor duvidou.

7. **Pilares sem estética.** O estudo do MDA mostrou que os pilares estão
   escritos como o que o jogo faz, não como o que o jogador sente, e deixou
   três perguntas (os pilares ganham estética? quais estéticas? o desafio
   entra?). Ficaram sem resposta. O ciclo central tem a estética escrita;
   a visão não.

8. **Arquivos desatualizados.**
   - `../README.md`, "Onde estamos": o passo 3 ainda fala do protótipo como
     próximo.
   - `../estudo/README.md` diz "nenhum escrito ainda", com quinze estudos
     escritos.
   - O `RETOMAR.md` virou um parágrafo de duas mil palavras: não serve mais
     para retomar.
   - O diário para em 18/nov. Para o TCC, o caminho de 19 a 21/nov se perde.
   - "36" ou "37" instituições, conforme o arquivo.

## Estamos no caminho certo?

Na direção, sim. No método, não: saímos de "desenhar, prototipar, testar"
para "desenhar tudo no papel". Dois dias travado é o sinal disso: cada peça
nova no papel cria perguntas que só o teste responde.

## Temos o suficiente?

Para um segundo protótipo, sobra. Para escrever a regra de todos os blocos,
não, e escrever agora seria adivinhar.

## O que a IA faria no lugar do dono (para o autor decidir)

1. **Escolher entre a regra 9 e a regra do mínimo.** A IA recomenda a 9.
2. **Cortar o mínimo pelo foco.** Fica o que serve a "mercado e empresas
   flutuando com as leis, o Senado e a população". O resto vai para
   "depois", sem apagar.
3. **Escolher as leis do corte agora**, poucas, duas ou três de cada molde.
   Elas dizem quais peças precisam existir.
4. **Segundo protótipo: a economia.** Poucos setores e empresas, preço com
   ciclo e choque, alguns pops, orçamento, Senado simples, as leis do corte
   e eleição. Ele responde ao foco e ao "nosso método" do serviço: testa uma
   lei de Atende com as peças que existem.
5. **Só depois, a seção 3 (Mecânica)** do que o protótipo provou.
6. **Limpeza:** os arquivos desatualizados do problema 8, e o diário de 19
   a 21/nov na voz do autor.

## Segunda parte: o código junto (22/nov, a pedido do autor)

O autor: "já temos coisa feita... isso tudo já é o mínimo, esse é o BO".
A IA olhou o código por cima (tamanho, documentos do motor, testes), sem
ler arquivo por arquivo.

**O que existe e roda:** cerca de 40 mil linhas, 1.140 testes passando
(22/nov), um turno inteiro (Congresso, leis, economia, contas, moradia,
pops, grupos, governo, programas, eleição, mídia), o mercado com setores,
preço do país e do mundo, ciclo e choque, emprego, salário, lucro, obras e
fechamento (`src/motor/mercado/mercado.md`), a energia por capacidade contra
demanda, a rede da saúde com vagas e fila, 513 leis, o mapa e o começo da
partida. O último commit no código é de 17/nov.

**O que isso muda na revisão:**
- O foco do mínimo (mercado e empresas com as leis) está mais feito no
  código do que no papel. O papel tem seis linhas; o código tem um mercado
  com sete fatias aprovadas pelo autor em 02/nov.
- O "nosso método" do serviço não é da cabeça: a energia do código (fatia 7)
  já é capacidade contra demanda, os civis primeiro, a falta freando as
  empresas. É o roteiro que o autor descreveu em 21/nov, desenhado por ele em
  02/nov.
- **A quebra é uma só, e é o centro:** `src/motor/efeitos/efeitos.md`. A
  maior parte das leis soma pontos no índice (fraca 2, média 5, forte 10),
  o que a decisão 002 tirou. As leis de rede (fisco, energia, saúde,
  moradia, saneamento) já agem pelas peças. "Fomos emendando" são esses dois
  sistemas vivendo juntos.

**Conselho da IA:** não recomeçar e não escrever tudo no papel. O mínimo não é
"tudo o que já foi desenhado"; é o que já roda, cortado pelo foco e posto em
acordo com a 002.
1. **Inventário, código contra fundação:** para cada bloco, o que existe, o
   que está pela metade, o que falta e o que choca. Uma tabela.
2. **O corte:** entra no mínimo o que existe e serve ao foco. O resto fica no
   código, desligado, sem apagar (regra 8).
3. **A quebra:** as leis do corte passam a agir só pelas peças. A que não
   consegue sai do corte.
4. **Jogar o que roda**, e o papel se escreve a partir do que foi testado
   (regra 9).

Isso pede uma decisão do autor: o código passa a entrar pela triagem, como
o resto do acervo (regra 5), em vez de "o código atual não guia nada"
(regra 6).
