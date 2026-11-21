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
| 8.1 Mapa | mínimo, como está hoje | O autor: "o mapa é a coisa mais linda até agora, e o que mais agrega valor". Visualmente, está perfeito. Passa do código para texto aqui (ver abaixo da tabela). |
| 8.2 Mesa | mínimo | Os papéis que pedem o presidente, com carimbo (assinar, vetar, recusar). Famílias que saem das peças do mínimo: leis, crises, pedidos, papéis duvidosos (a porta da corrupção). Prazo, e ignorar tem consequência. Ritmo de pressão e alívio (`eventos.md`). Encaminhar ao ministro e a mesa do partido ficam para depois (autor). |
| 8.3 Janelas | mínimo, as do mínimo | Governo, Eleição, Mercado (com as empresas, o acesso central da economia), Mesa e Mundo (países básicos). Programas e Pregão ficam para depois. |
| 8.4 O comum às telas | mínimo | Fichas das pessoas; causa e efeito (onde a lei mexe, previsão com incerteza: decisão 005, provado no protótipo); promessa na tela até a eleição; manchetes; texto para leigo; nada diz "esta pessoa é de tal lado". A rede da pessoa e o Espiar ficam para depois. |
| 8.5 Começo da partida | mínimo | País, partido, chapa, governo, ministros, iniciar. A régua do tamanho do governo e as caixas dos ministérios já estão prontas, "de forma magnífica, visualmente" (autor): passam do código para texto aqui, como o mapa, e se confere se quebram alguma regra da fundação. |
| 8.6 Salvar e carregar | depois | (autor) |
| 8.7 Ícones e arte | depois | A direção de arte é acervo e desce de grau depois das mecânicas. |
| 8.8 SisGovpedia | mínimo as duas primeiras camadas | Todo número que o jogador sente mostra de onde veio (a frase curta e o porquê). A enciclopédia inteira, com a conta, fica para depois. |

### O mapa no GDD antigo (texto da 8.1, a trocar pelo que o código faz)

**O código é a referência de agora, não a fixa** (autor, 20/nov; a IA
tinha escrito que o código era a referência e que valia sobre o texto, o
que quebra o acordo da fundação). O trabalho é passar o mapa e os
ministérios do código para texto, aqui, no design. Depois de escritos, o
texto é a referência, e a tela pode mudar por ele. O texto da 8.1 abaixo é
do GDD antigo e pode estar errado ou ambíguo; será trocado pela descrição
tirada do código (`src/tela/mapa/`), conferida contra as regras da fundação.

**O que é.** O mapa é a tela onde o jogador propõe leis e vê o país como está: bolhas soltas, puxadas por uma hierarquia por baixo. É um mapa orgânico, organizado só pela hierarquia (13/nov). As 8 áreas antigas saem (13/nov), e com elas saem o desenho em três anéis por área (30/out), as artes por área e as bolhas por área.

**O jogador**
- Lê o país no mapa: bolhas de leis e índices crescendo e encolhendo, grupos satisfeitos ou não, mídias, países, manchetes.
- Decisão de governo é uma bolha de lei no mapa, nunca um painel de gestão. Telas de leitura são aceitas; a decisão fica na lei.
- Lei assinada aparece e muda no mapa como bolha.
- Pronto quando (30/out): passando o mouse numa lei dá para seguir lei, índice e grupo sem procurar, e nenhuma bolha nem rótulo se sobrepõe.

**Peças.** Do centro para fora:
- **Miolo, os Três Poderes em camadas.** O Executivo é a trindade do partido (presidente do partido, presidente eleito e vice, na cor do partido, sigla no meio). Os juízes ficam em volta dela, e são juízes de verdade por tribunal (14/nov). O Congresso é um anel de cadeiras por fora, Câmara em cima e Senado embaixo, voltadas para dentro.
- **Anel de ministros**, com rosto, cada um com uma fatia pelo que cuida. Sob cada um, as **instituições** (escudo). Das instituições saem as **leis**, em pétalas para fora.
- **Índices** presos ao ministro responsável; **grupos** num anel de fora; **potências** mais longe.
- **Escudo da instituição:** frase curta ("12 na fila · 2 na sua mesa") e cor do rendimento (verde rende, amarelo falta verba, vermelho sobra e vira corrupção).
- **Leis não promulgadas** ficam fora do mapa, num botão no canto, com a folha para promulgar.
- **Prioridade visual:** Ministro > Instituição > Índice > Lei. Ministros e instituições sempre com nome e destaque; a lei aparece pequena e recuada.
- **Visões** (filtros "Ligações", "Nível", "Dinheiro", "Popularidade"): pesam as bolhas dentro do degrau de cada uma, sem passar para o de cima.
- **Fios:** hierarquia em ouro; efeito verde (melhora) e vermelho (piora), que só correm com a bolha em foco. Bolha sem ligação nenhuma tem anel tracejado.
- **Alerta do índice:** a cor do anel diz o nível (crítico a bom); a seta diz se subiu ou desceu.
- **Barra do topo:** caixa, dívida, PIB, apoio, eleição e passar o turno.
- **Navegação:** busca, enquadrar, miniatura, pinça, roda, setas e teclado.
- **Painel Atrapalham / Ajudam** de ministro, instituição e índice.
- **Trocar ministro pelo mapa:** o painel do ministério clicado traz a troca e o preço dela.
- **O que a bolha escreve em cada setor** (a bolha mostra, o painel não manda): Construção civil abre as duas filas de obras; o cartão da obra diz o motivo do atraso e acende as bolhas das leis que resolvem; Cultura mostra "12 na fila · 2 na sua mesa · 9 bens em risco"; Defesa civil mostra selo verde, amarelo ou vermelho, o Preparo e os últimos 3 desastres; lei de verba mostra o cadeado do gasto travado; compra de cotas mostra ritmo, custo e se a meta será batida; a bolha da lei mostra o placar previsto do Congresso.
- **Mapa elétrico (não é mapa político):** a tela mostra a rede de energia, com os estados ligados por linhas, verde quando sobra e vermelho quando falta.
- **Tela do Congresso:** sem painel, tudo no mapa: anel de cadeiras, termômetro em arco, ponteiro da paciência, barra de carga, placar com linha do quórum, "até aqui passa" na régua.
- **Grupo que pulsa vermelho** no mapa quando a raiva sobe, e sai manchete.

**Regras**
- Mapa orgânico, hierarquia por baixo (13/nov).
- As 8 áreas antigas saem; o mapa se organiza só pela hierarquia (13/nov). A "bolinha da esfera" vira a instituição (13/nov).
- Prioridade visual e filtros (13/nov).
- Só as leis promulgadas ficam no mapa (13/nov).
- Seta de tendência (13/nov): compara com 8 meses atrás (4 turnos) e aparece a partir de 2 pontos de saúde, porque o índice anda devagar e um turno só não mostrava nada.
- Índice preso ao ministro (13/nov): ao que leva a maior parte das leis ligadas a ele.
- Visível e invisível (07/nov): o visível aparece na tela; o invisível só se sente pelo que acontece (greve, surto, notícia).
- Congresso como anel de cadeiras, uma por deputado na cor do partido (11/nov).
- Linhas só no foco (30/out): sem foco, nenhuma ligação aparece. Com o mouse numa lei acende lei, índices, grupos; num índice, as leis que o mexem e os grupos; num grupo, os índices dele. Bate com a regra de 13/nov dos fios que só correm com a bolha em foco.
- Nível de detalhe pelo zoom (30/out; só consta nesta fonte, nenhuma fonte nova diz o contrário): de longe, ponto colorido; de perto, ficha com nome.
- Mapa em tela, direção (30/out): funções de posição puras e testadas; o motor não lê posição.
- Desempenho: fios no canvas, câmera no `viewBox`, cerca de 1 ms de JS por quadro parado; a tecla F mede os quadros.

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

