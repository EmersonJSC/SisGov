# MDA: da sensação à regra

Pergunta: como ligar a sensação que um pilar promete às regras que a
produzem?

Serve à visão (os pilares) e é a ponte entre o estudo e o design.

## O que é

O MDA foi ensinado numa oficina de design da Game Developers Conference de
2001 a 2004 e publicado em 2004 (HUNICKE; LEBLANC; ZUBEK, 2004). Divide o
jogo em três camadas, ligadas por causa e efeito:

| Camada | O que é | Exemplo no artigo |
| --- | --- | --- |
| **Mecânica** | As regras e os dados: o que o jogador pode fazer e como o jogo calcula | Embaralhar, dar cartas, apostar |
| **Dinâmica** | O que acontece quando as regras rodam com o jogador, ao longo do tempo | O blefe, que nasce das apostas |
| **Estética** | A resposta emocional que se quer provocar no jogador | A tensão de não saber se o outro blefa |

**Quem desenha e quem joga veem ao contrário.** Quem desenha parte da
mecânica, que gera a dinâmica, que gera a estética. Quem joga sente primeiro
a estética, depois percebe a dinâmica e só no fim entende a mecânica. Por
isso o artigo pede começar pela estética: desenho guiado pela experiência,
não pela lista de recursos (HUNICKE; LEBLANC; ZUBEK, 2004).

**O jogo é o comportamento, não a mídia.** O conteúdo de um jogo é o que ele
faz quando roda, mais do que as imagens e os sons que saem dele
(HUNICKE; LEBLANC; ZUBEK, 2004).

## As oito estéticas

Para trocar "divertido" por palavras mais precisas, o artigo propõe uma
lista, que não pretende ser completa (HUNICKE; LEBLANC; ZUBEK, 2004):

1. **Sensação:** prazer dos sentidos.
2. **Fantasia:** faz de conta.
3. **Narrativa:** drama.
4. **Desafio:** corrida de obstáculos.
5. **Companheirismo:** jogo como espaço social.
6. **Descoberta:** território desconhecido.
7. **Expressão:** descobrir a si mesmo, deixar a sua marca.
8. **Submissão:** passatempo.

Todo jogo mistura várias, em doses diferentes. Exemplo do artigo: The Sims é
descoberta, fantasia, expressão e narrativa.

## O exemplo do Banco Imobiliário (Monopoly)

O artigo usa o Monopoly para mostrar o caminho inteiro:
- **dinâmica:** quem fica rico cobra mais dos outros, e quem está pobre fica
  mais pobre; é um laço que reforça;
- **estética perdida:** quando a distância cresce, só um jogador continua
  interessado; a tensão e a sensação de poder agir somem;
- **conserto pela mecânica:** ajudar quem está atrás, dificultar para quem
  está rico (um "imposto" ao passar pelo início), ou apressar o jogo;
- **ajuste:** testar e regular os valores até equilibrar.

E avisa: consertar assim pode estragar a imitação da realidade dos
monopólios, mas "a realidade nem sempre é divertida"
(HUNICKE; LEBLANC; ZUBEK, 2004). O artigo usa o termostato como imagem de
laço que freia, o mesmo freio do estudo do caminho que ganha de todos.

## Críticas

- O MDA é provavelmente o modelo mais aceito e usado na prática, mas foi
  criticado por várias fraquezas; outros modelos tentaram substituí-lo e
  nenhum conseguiu apoio suficiente. Uma proposta de melhoria é o DDE
  (desenho, dinâmica, experiência) (WALK; GÖRLICH; BARRETT, 2017).
- Foca demais na mecânica e deixa de lado outras partes do desenho, como a
  arte, o som e a história (WIKIPEDIA, 2026d).
- Supõe que quem desenha só influencia a sensação do jogador de forma
  indireta, pelas regras; isso é comum, mas não vale para todo jogo (GAME
  DEVELOPER, [2016?]).

## Os pilares do SisGov pela lente do MDA

Observação da IA, para o autor discutir.

**Os pilares misturam camadas.** Pelo MDA, um pilar deveria ser estética (o
que o jogador sente). Dos quatro:

| Pilar | Camada em que está escrito | Estética que parece estar por trás |
| --- | --- | --- |
| 1. Cada ato tem consequência | Dinâmica (o que o sistema faz) | Desafio? Descoberta? |
| 2. Tudo se move junto | Dinâmica | Descoberta (achar as ligações) |
| 3. Sempre há outro caminho | Dinâmica | Expressão (cada um faz o seu país) e descoberta |
| 4. O Estado por dentro | Tema (o assunto do jogo) | Fantasia (ser o Estado por dentro) |

Isso não quer dizer que os pilares estejam errados: diz que eles falam do
que o jogo faz, e menos do que o jogador sente.

**O que a lista mostra que falta, ou que não foi dito:**
- **Desafio:** a promessa de campanha e a trindade (decisão 006) dão
  desafio, mas nenhum pilar fala dele.
- **Narrativa:** a mídia e as histórias que o jogo conta não aparecem nos
  pilares.
- **Companheirismo:** o jogo é de um jogador só; a ideia de uma rede online,
  citada pelo orientador como possível TCC, seria companheirismo.

## Perguntas para o design

- Os pilares continuam como estão (o que o jogo faz) ou ganham a estética
  (o que o jogador sente)?
- Quais das oito estéticas o SisGov quer, e em que dose?
- O desafio entra como pilar?
