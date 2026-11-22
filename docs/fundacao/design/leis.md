# As leis e a máquina pública

Construído com o autor em 20/nov/2026, no formato MDA (ver `README.md`).
Rascunho. A lei é o que o jogador faz; a economia (`economia.md`) e a
sociedade (`sociedade.md`) são o que ela mexe.

## Três pontos decididos (20/nov)

1. **A lei não soma ponto no índice.** O GDD antigo dava "força fraca 2,
   média 5, forte 10 pontos" (4.13 e 4.16). Isso contradiz a decisão 002: a
   lei mexe nas peças, e o índice sai da contagem. Sai. Era a mistura do
   jeito do Democracy com o do Victoria que deixou as peças sem nexo
   (autor).
2. **Os dois modelos da máquina se juntam** (proposta da IA, "perfeito"
   do autor). A verba do GDD antigo é o **tamanho** da decisão 004; a
   capacidade é a **força**; "a sobra de verba vira corrupção" é uma das
   quatro causas de a lei se perder.
3. **Quantas leis no mínimo: pelo menos 50** (autor; primeiro pediu 25 como
   meio-termo, depois subiu para um mínimo funcional, não super mínimo). A IA propôs um
   critério, não um número: cada peça do mínimo (economia, sociedade,
   máquina, os dois eixos da bússola) tem pelo menos uma lei puxando para
   cada lado, e a conta deu umas 14. O critério continua
   valendo como teste: todo número na tela tem lei que mexe nele, e toda
   lei mexe em algo na tela (senão é botão morto).
4. **As leis saem das que já existem** (autor). O acervo tem 513 leis;
   as outras ficam guardadas. As escolhidas são corrigidas, e esse é o processo:
   pôr leis, mexer nas mecânicas, jogar; deu certo, repete e evolui.
   Corrigir quer dizer refazer o efeito: as leis antigas mexem direto no
   índice ("efeitos" com índice e força), o que o ponto 1 tira. Fica o que
   elas têm: nome, texto, posição na bússola e as escadas de opções, que o
   autor levou muito tempo escolhendo. Podem estar desequilibradas: por
   isso montar, testar, equilibrar e repetir (autor).

## O mínimo jogável (20/nov)

Triagem da Parte 4 do GDD antigo (`docs/jogo/gdd.md`). Marcas propostas
pela IA.

| Seção do GDD antigo | Marca | Nota |
| --- | --- | --- |
| 4.1 O que é uma lei | mínimo | As 7 peças e o que não é lei: regras de desenho. |
| 4.2 Tipos | mínimo só a lei | Lei com prazo, ato, posição por país e operação ficam para depois. |
| 4.3 Jeitos (régua, verba, níveis) | mínimo | |
| 4.4 Canais | mínimo, sem a regra de módulo | Os canais são a decisão 002 na prática; o direito liga o eixo social. |
| 4.5 Ponto doce e regulador | mínimo | Um número do mundo muda o valor certo da lei e faz o jogador voltar a ela: o remédio para o "ponto limite" do Victoria 3. Estudo em `../estudo/ponto-doce.md` (21/nov); a ideia aceita pelo autor (21/nov), as cinco sugestões descem com a mecânica. |
| 4.6 Escassezes e testes | mínimo | Régua para escolher as leis. |
| 4.7 Nome e texto | mínimo | |
| 4.8 Programas | depois | |
| 4.9 Processos | depois | |
| 4.10 Colisão e revogar | revogar no mínimo | Com poucas leis, quase nada colide. |
| 4.11 Lei pela instituição | mínimo, junto com a decisão 004 | Ponto 2. |
| 4.12 Roteiro da lei | mínimo | A linha "Mexe em", provada no protótipo. |
| 4.13 Força e atraso | o atraso entra | Os pontos no índice saem (ponto 1). |
| 4.14 Revisão em 4 ondas | sai | Era para revisar todas as leis antigas (autor). |
| 4.15 Lei boa e lei ruim | mínimo | Os critérios do autor, com as palavras dele. |
| 4.16 Índices | mínimo, poucos e contados | Orçamento, inflação e emprego sempre à vista (decisão 005). Menos índices, com mais atenção a cada um; os outros entram aos poucos, conforme os que existem forem arrumados (autor, 21/nov). |
| 4.17 Redes de serviço e vícios | depois | O eixo social pede uma ou duas leis (armas, drogas), sem a mecânica dos vícios. |
| 4.18 Instituições | as 36 como mapa | Toda lei pertence a uma delas, pela pergunta "quem executa?". No mínimo só ficam ligadas, com os quatro números, as que têm lei; as outras acendem quando chegarem as leis delas (proposta da IA, aceita). Os moldes das instituições em `instituicoes.md` (21/nov). |
| 4.19 Ministros | mínimo, encolhido | Competência, lealdade e honestidade. Estudar, no design do ministro, o que ele faz: no código antigo a competência dá "força" ao efeito da lei, o modelo que a decisão 002 tirou (autor, 21/nov; `tela.md`). |
| 4.20 Ministérios em caixas | mínimo | Primeiro a IA propôs ministérios fixos; o autor manteve as caixas e a régua de tamanho, que já estão prontas na tela. Passam do código para texto em `tela.md` (8.5) e se confere se quebram alguma regra da fundação. |
| 4.21 Fronteira do governo | mínimo | O que o jogador controla e o que só influencia. |

## Para o passo técnico (bloco fechado em 20/nov)

1. **Quais 50.** Escolhidas do acervo com o autor, quando o código voltar:
   dependem do que os outros blocos põem no mínimo (a política pode pedir
   leis dos poderes).
2. **Até onde vai a régua.** O autor quer que toda lei vá ao extremo (o
   imposto até 100%). Descobre-se jogando, pelo processo do ponto 4: levar
   a lei ao extremo e ver se quebra. Para o extremo ser escolha, algo
   precisa reagir (o rico vai embora, a empresa fecha, o povo esconde a
   renda); senão o 100% é dinheiro de graça. A IA tinha proposto um estudo
   agora; conferiu e não era o passo.
