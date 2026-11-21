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
| 8.1 Mapa | mínimo | O país como está, num mapa orgânico organizado pela hierarquia: no miolo os Três Poderes (a trindade, os juízes, o Congresso em anel); depois os ministros, sob eles as instituições (escudos) e delas as leis; índices presos aos ministros; grupos e países mais longe. Decisão de governo é lei, nunca painel. Os fios só aparecem no foco (decisão 005). Mapa elétrico e filas de obras ficam para depois. |
| 8.2 Mesa | mínimo | Os papéis que pedem o presidente, com carimbo (assinar, vetar, recusar, encaminhar ao ministro). Famílias que saem das peças do mínimo: leis, crises, pedidos, papéis duvidosos (a porta da corrupção). Prazo, e ignorar tem consequência. Ritmo de pressão e alívio (`eventos.md`). Encaminhar ao ministro entra porque alivia a mesa, com o risco da ficha dele. A mesa do partido fica para depois. |
| 8.3 Janelas | mínimo, as do mínimo | Governo, Eleição, Mercado (com as empresas, o acesso central da economia), Mesa e Mundo (países básicos). Programas e Pregão ficam para depois. |
| 8.4 O comum às telas | mínimo | Fichas das pessoas; causa e efeito (onde a lei mexe, previsão com incerteza: decisão 005, provado no protótipo); promessa na tela até a eleição; manchetes; texto para leigo; nada diz "esta pessoa é de tal lado". A rede da pessoa e o Espiar ficam para depois. |
| 8.5 Começo da partida | mínimo, encolhido | País, partido, chapa, ministros, iniciar. Os ministérios são fixos no mínimo (`leis.md`, 4.20), então a régua de tamanho e as caixas ficam para depois. |
| 8.6 Salvar e carregar | mínimo a ideia | Salva sozinho a cada turno. O formato vai para o técnico. |
| 8.7 Ícones e arte | depois | A direção de arte é acervo e desce de grau depois das mecânicas. |
| 8.8 SisGovpedia | mínimo as duas primeiras camadas | Todo número que o jogador sente mostra de onde veio (a frase curta e o porquê). A enciclopédia inteira, com a conta, fica para depois. |

## Em aberto

1. **A cor.** O GDD antigo se contradiz: os fios são verdes quando melhora
   e vermelhos quando piora, e o escudo é verde, amarelo ou vermelho; ao
   mesmo tempo, diz que "nada é bom ou ruim" e que a cor descreve. A
   decisão 005 deixou a cor sem bom e ruim pendente, e o estudo da cor foi
   guardado para a tela. Decide-se no grau de baixo.
