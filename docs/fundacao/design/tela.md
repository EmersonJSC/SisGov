# A tela

Construído com o autor em 20/nov/2026, no formato MDA (ver `README.md`).
Rascunho, no grau abstrato: que telas o mínimo tem e para que serve cada
uma. Layout, ícones e arte descem de grau depois.

**O mapa é ideia do jogo, não do motor** (autor, 20/nov): bolhas sobre a
hierarquia, escudos das instituições, os Três Poderes no miolo foram
construídos pelo autor ao longo dos documentos. A IA tinha dito que era
coisa do motor antigo; errou.

**Estudo:** já feito. Os fios ao passar o mouse (Democracy 4) e as dicas
dentro de dicas com previsão (Victoria 3) estão em
`../estudo/consequencia.md` e na decisão 005; a mesa que cansa e o ritmo
dos papéis, em `../estudo/eventos.md`.

## O mínimo jogável (20/nov)

Triagem da Parte 8 do GDD antigo (`docs/jogo/gdd.md`). Marcas propostas
pela IA.

| Seção do GDD antigo | Marca | A ideia |
| --- | --- | --- |
| 8.1 Mapa | mínimo, como está hoje | O autor: "o mapa é a coisa mais linda até agora, e o que mais agrega valor". Visualmente, está perfeito. Passado do código para texto abaixo da tabela (21/nov). |
| 8.2 Mesa | mínimo | Os papéis que pedem o presidente, com carimbo (assinar, vetar, recusar). Famílias que saem das peças do mínimo: leis, crises, pedidos, papéis duvidosos (a porta da corrupção). Prazo, e ignorar tem consequência. Ritmo de pressão e alívio (`eventos.md`). Encaminhar ao ministro e a mesa do partido ficam para depois (autor). |
| 8.3 Janelas | mínimo, as do mínimo | Governo, Eleição, Mercado (com as empresas, o acesso central da economia), Mesa e Mundo (países básicos). Programas e Pregão ficam para depois. |
| 8.4 O comum às telas | mínimo | Fichas das pessoas; causa e efeito (onde a lei mexe, previsão com incerteza: decisão 005, provado no protótipo); promessa na tela até a eleição; manchetes; texto para leigo; nada diz "esta pessoa é de tal lado". A rede da pessoa e o Espiar ficam para depois. |
| 8.5 Começo da partida | mínimo | País, partido, chapa, governo, ministros, iniciar. A régua do tamanho do governo e as caixas dos ministérios já estão prontas, "de forma magnífica, visualmente" (autor): passados do código para texto abaixo da tabela (21/nov), com o que choca com as regras. |
| 8.6 Salvar e carregar | depois | (autor) |
| 8.7 Ícones e arte | depois | A direção de arte é acervo e desce de grau depois das mecânicas. |
| 8.8 SisGovpedia | mínimo as duas primeiras camadas | Todo número que o jogador sente mostra de onde veio (a frase curta e o porquê). A enciclopédia inteira, com a conta, fica para depois. |

### De onde vem o texto abaixo

**O código foi a referência de agora, não a fixa** (autor, 20/nov; a IA
tinha escrito que o código valia sobre o texto, o que quebra o acordo da
fundação). O mapa e os ministérios foram passados do código para texto em
21/nov, abaixo: a IA leu `src/tela/mapa/`, `src/tela/inicio/` e
`src/partida/gabinete.ts` e abriu a tela no navegador. Daqui em diante, o
texto é a referência, e a tela pode mudar por ele. O texto antigo da 8.1
continua no acervo (`docs/jogo/gdd.md`). Física da simulação, desempenho e
números de tamanho ficam no código e vão para o técnico.

### O mapa (passado do código, 21/nov)

**O que é.** O país inteiro numa tela só, como uma nebulosa escura: bolhas
soltas que se arrumam sozinhas, puxadas por uma hierarquia por baixo. Cada
bolha é um objeto que se empurra com as vizinhas; a hierarquia puxa forte e
os efeitos entre leis e índices puxam de leve. O mapa assenta à vista,
depois de aberto.

**Do centro para fora:**
- **O miolo, os Três Poderes em camadas.** No centro, a trindade: três
  rostos em triângulo (presidente do partido, presidente eleito, vice),
  ligados entre si, com a sigla do partido no meio, tudo na cor do partido.
  Em volta dela, a órbita dos juízes da corte suprema, cada um na cor do
  partido de origem (o técnico na cor do papel; vaga tracejada em
  vermelho); mais para dentro, os tribunais que a corte preside, com um fio
  dourado até o presidente de cada um. Por fora, o anel de cadeiras do
  Congresso, uma bolinha por cadeira na cor do partido, em fatias do maior
  ao menor, como os gráficos de parlamento: a Câmara na metade de cima e o
  Senado embaixo (o Senado mais encorpado), voltadas para dentro, "como
  quem assiste ao partido e ao Judiciário". Nada que anda entra no miolo.
- **O anel dos ministros**, com rosto num círculo colorido. Cada ministério
  ocupa uma fatia do anel, do tamanho do que cuida.
- **As instituições**, em escudo com o ícone, sob o ministro. Instituição
  sem ministro fica parada logo fora do miolo, do lado do poder que cuida
  dela: a do Congresso em cima, a do Judiciário embaixo.
- **As leis**, pequenas, em papel, saindo das instituições em pétalas para
  fora. Só as leis em vigor ficam no mapa.
- **Os índices**, em círculo escuro, presos ao ministro responsável (o da
  instituição dona deles). Os do país inteiro (PIB, desigualdade,
  aprovação) e os de um poder ficam com o país ou com o poder.
- **As manchas das áreas:** cada ministério tem uma nuvem de cor por trás
  das suas bolhas, com o nome; a cor da lei é a do ministério, clareando de
  uma instituição para a outra.
- **Os grupos**, em medalhão, num anel de fora, crescendo com a satisfação.
- **Os países**, mais longe ainda.

**Tamanho.** Ministro > instituição > índice > lei; nenhuma visão faz uma
bolha passar para o degrau de cima. Quanto mais alto o degrau, mais ar em
volta. Bolha fraca na visão encolhe e esmaece, mas não some.

**As visões** (botões no canto, cada uma com uma frase):
- **Padrão:** "Ministro, instituição, índice, lei: quem manda aparece mais.
  A lei cresce com o dinheiro que move e com o quanto mexe no país."
- **Ligações:** quanto mais coisas a bolha mexe, maior.
- **Popularidade:** as leis mais queridas crescem (o motor ainda não
  calcula; o botão avisa).
- **Dinheiro:** impostos e verbas; quanto maior o valor, maior a bolha;
  contorno verde para o que arrecada, vermelho para o que gasta.
- **Nível:** as leis e os índices mais fortes agora crescem.

**Os fios.** Sem foco, quase nada aparece. Tipos:
- hierarquia (do centro ao ministro, à instituição, à lei e ao índice),
  dourada e fina;
- pertencer (lei e índice dentro da instituição): cinza e fino;
- lateral (o gabinete, ministros entre si);
- efeito (lei para índice): verde quando melhora, vermelho quando piora,
  pela avaliação do índice;
- poder: com a Câmara ou o Judiciário em foco, linhas azuis até o que ele
  alcança agora (as leis em votação; as leis constitucionais e pétreas).

**Passar o mouse (o foco).** A bolha em foco e as ligadas a ela acendem; o
resto apaga. Os fios de efeito dela vibram. Um bilhete diz:
- ministro: o ministério, quem é o ministro, de quantas instituições cuida,
  quanto do PIB recebe em verbas;
- instituição: sob qual ministro (ou "sem ministro: fica com o Congresso /
  o Judiciário"), quanto do PIB recebe, quantas leis e índices tem;
- lei: a opção em vigor (ou o nível), a popularidade, a quantas coisas
  está ligada, e "nada no motor liga a ela ainda" quando é o caso; o nome
  da lei só aparece no foco;
- índice: a frase do valor, a saúde de 0 a 100 com o rótulo (crítico,
  preocupante, normal, bom), a tendência ("piorando N pontos nos últimos 2
  meses"), as ligações;
- Legislativo: cadeiras da Câmara e do Senado, quantas são do partido do
  governo, quantas leis esperam voto;
- Judiciário: quantos juízes, quantas leis constitucionais ou pétreas
  guarda.

**O índice.** A cor do anel diz o nível (vermelho preocupa, verde vai bem) e
uma seta no canto diz a tendência, separada do nível. Em alerta, o caminho
dele, do centro até ele, vibra na cor do estado, mais rápido e mais forte
quanto pior. A bolha cujo valor mudou pulsa por um instante.

**Clicar.**
- ministro, instituição ou índice: um botão ao lado (duas barras, vermelha
  e verde) abre o painel **Atrapalham / Ajudam**: à esquerda, em vermelho,
  as leis que atrapalham; à direita, em verde, as que ajudam, cada uma com
  uma barra do tamanho do efeito. No ministério, o painel traz antes a
  troca do ministro e o preço dela;
- lei: abre a janela da lei;
- trindade: abre a janela do Governo.

**Andar pelo mapa.** Arrastar o mapa ou uma bolha, roda e pinça para o
zoom, duplo clique para aproximar, botões + e −, setas e teclas (0
enquadra tudo), busca por nome, "Enquadrar", e uma miniatura no canto com
o quadro do que se vê. De longe as bolhas são círculos; de perto aparecem
os nomes. Ao clicar numa bolha, o mapa vai até ela.

**Em volta do mapa.**
- **Barra do topo:** o brasão abre o menu da partida (salvar, carregar,
  recomeçar); o país; os medidores (caixa, dívida, PIB, inflação, apoio se
  a eleição fosse hoje, meses até a eleição), cada um com bilhete; alguns
  abrem a sua janela (o PIB abre o Mercado; apoio e eleição abrem a
  Eleição); a data; a placa **Mesa** (quantos papéis; pulsa com papel
  importante) e a placa **Passar o turno** (quantos pedidos).
- **Botões no canto:** Programas; Leis não promulgadas (as que não estão em
  vigor, fora do mapa).

### Os ministérios e o começo da partida (passado do código, 21/nov)

Seis passos, numa faixa de abas no alto: **País, Partido, Chapa, Governo,
Ministros, Iniciar.** O estilo é de papel sobre a mesa: fichas, fotos presas
com clipe, placas de metal.
1. **País:** a ficha do país ("Brasil 2026: o país como está hoje, com o
   Congresso, os partidos e as leis") e a semente do sorteio ("mesma
   semente, mesmas pessoas e mesma partida").
2. **Partido:** registro com nome e sigla. "O partido nasce sem lado. Quem
   você pôr na chapa decide onde ele fica."
3. **Chapa:** três fotos (presidente do partido, candidato a presidente,
   vice); clicar escolhe entre pessoas de todos os partidos; há "sugerir
   uma chapa". A coligação nasce dos partidos das três pessoas, e dá para
   convidar também o partido que governava.
4. **Governo, "Quantos ministérios?":** "Cada ministério é uma cadeira e um
   ministro cuidando das instituições dele. Mais ministérios dão mais
   atenção a cada instituição e mais cadeiras para os aliados; menos deixam
   cada ministro com mais coisa." Uma régua com quatro paradas: Enxuto,
   Clássico, Do país (o governo de hoje, do arquivo do país) e Inchado (o do
   país mais ministérios sem pasta). A tela mostra o efeito: o ministro mais
   carregado ("cada instituição recebe N% da atenção"), o que fica sem
   ministério próprio, e as cadeiras sem pasta, "só para dar cargo a
   aliado". **Ajustar caixas** abre a mesa dos ministérios: arrastar os
   escudos das instituições de um ministério para outro, criar e tirar
   ministério; o que não tem ministério próprio vai para a Casa Civil, a
   caixa da sobra. Eleições fica com o Judiciário e as regras dos poderes
   com o Congresso, sem ministro. O ministério ganha sozinho o nome do
   molde mais parecido, ou um nome montado com as instituições dele.
   **A atenção:** quem cuida de muitas instituições rende menos; a
   competência cai com a carga (a raiz de quantas instituições passam do
   limite).
5. **Ministros, "Quem senta em cada cadeira?":** uma cadeira por
   ministério, com foto e o quanto o ministro rende ali. No alto, as médias
   de rendimento e de lealdade e quantos partidos têm ministro. Clicar numa
   cadeira dá três cartas: **o técnico**, **o aliado** e **o do seu
   partido**, cada uma com quanto rende ali, as cadeiras do partido dele e a
   lealdade; ou "ver todos". "Sortear de novo" refaz tudo.
6. **Iniciar, o termo de posse:** o partido assume o governo do país, com
   as três fotos e quantos ministérios foram montados. "O Congresso começa
   como está, e o seu partido começa com poucas cadeiras: a base se
   constrói com a coligação."

### O que choca com as regras da fundação (decidido com o autor, 21/nov)

O autor conferiu a transcrição: "em sua maioria, sim".

1. **Cor de bom e ruim** no anel do índice, no alerta que vibra verde, na
   situação boa, nos fios de efeito e no painel Atrapalham / Ajudam: é o
   que vamos consertar, pela decisão 007 (autor). O painel pode virar
   "quem ganha e quem perde".
2. **A saúde de 0 a 100 de todo índice:** o mínimo tem menos índices, com
   mais atenção a cada um; os outros entram aos poucos, conforme os que já
   existem forem arrumados (autor; `leis.md`, 4.16). Cada índice do mínimo
   passa pelos dois testes da 007 para saber se tem cor.
3. **Visão Dinheiro** (verde arrecada, vermelho gasta): é para isso o
   estudo da cor (autor); conserta-se pela 007.
4. **"Força" da lei pela competência do ministro:** estudar, no design do
   ministro, o que ele faz (autor; `leis.md`, 4.19). O atraso fica.
5. **Rendimento do ministro colorido:** sem resposta própria; segue a 007
   com o resto da cor.
6. **Textos de obra:** a IA explicou ao autor (ver "Em aberto").

## Em aberto

1. **A cor.** Precisa pensar de verdade em como mostrar, talvez vermelho
   e azul, de forma intuitiva, sem parecer bom ou ruim, mudou ou não mudou
   (autor). O GDD antigo se contradiz: os fios são verdes quando melhora
   e vermelhos quando piora, e o escudo é verde, amarelo ou vermelho; ao
   mesmo tempo, diz que "nada é bom ou ruim" e que a cor descreve. A
   decisão 005 deixou a cor sem bom e ruim pendente, e o estudo da cor foi
   guardado para a tela.
   Estudo feito (20/nov): `../estudo/cor.md`. Proposta da IA, para o
   autor decidir: a direção pela forma (seta), a mudança pelo brilho
   (aceso ou apagado), e o bom ou ruim a tela não diz; vermelho e azul
   ficam fora do "mudou", porque lembram partido.
   Depois (20/nov): o autor trouxe a "régua do consenso" (vermelho alerta
   piscando, amarelo atenção, verde só para consenso, sem cor o que é
   disputado) e mantém vermelho e azul. Estudo e crítica em
   `../estudo/cor.md`, parte 5: o consenso dos ODS quebrou em 2024-2025;
   proposta da IA, consenso nos fins, disputa nos meios.
   Decidido em 21/nov: decisão 007 (a cor).
2. **Textos de obra.** São frases na tela que admitem que uma parte não está
   feita: a lei diz "Popularidade: sem dado" e a visão Popularidade avisa
   que o motor não calcula; o Judiciário diz "em construção: os juízes são
   de mentira". Os juízes se resolvem pela política (juízes com nome e
   ficha no mínimo). A popularidade da lei pede decisão: a visão
   Popularidade fica no mínimo (a opinião dos pops sobre cada lei já está na
   sociedade) ou sai até haver dado?

