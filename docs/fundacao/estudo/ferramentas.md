# Com que ferramenta se faz o jogo: estudo de caso

Pergunta: se o SisGov começasse hoje do zero, em que motor e linguagem
deveria ser feito, e por quê? Pedido pelo autor em 22/nov/2026: "seja
crítico, pesquise, não se enviese com o que já temos".

Serve a `../tecnico/` (a escolha técnica, que se escreve depois do design).
Não decide nada.

**Correção da IA.** Na primeira resposta (22/nov), a IA recomendou a web
(TypeScript) sem pesquisar, e a recomendação batia com o código que já
existe. Isso era viés: não foi pesquisado e partiu do que já existe. Também
descartou a Unity como "pesada" sem olhar que o jogo mais parecido com o
SisGov (Suzerain) foi feito nela. Este estudo refaz a resposta com fonte.

**Grau da pesquisa.** A maior parte vem de resultados de busca e de páginas
oficiais lidas por resumo, não abertas inteiras. Onde uma fonte é fórum ou
está velha, o texto avisa.

## O que o jogo pede

Dos documentos da fundação:
- vender na Steam (`../design/visao.md`);
- jogo por turno, com muito número e texto: jornal, bilhetes, painéis,
  fichas (`../design/tela.md`);
- mapa em 2D com centenas de bolhas que se arrumam sozinhas, fios e brilho
  ao passar o mouse (`../design/tela.md`);
- simulação com semente, testes, tipos, camadas, conteúdo em dados
  (`../tecnico/README.md`);
- uma pessoa só, com a IA escrevendo boa parte.

Do autor, em 22/nov, novo:
- **console** no futuro;
- **celular** também;
- **"um JOGO mesmo"**, não uma página de números.

## Os casos

| Jogo | Parecido com o SisGov em | Feito com | Equipe | Onde chegou |
| --- | --- | --- | --- | --- |
| Democracy 4 | é o mais parecido nas leis | motor próprio, em C++ | dois programadores | PC em 2020; console em 2024 |
| Suzerain | presidente, texto, decisões políticas | Unity | estúdio pequeno | PC 2020, Switch 2021, celular 2022, Xbox e PlayStation 2025 |
| Victoria 3 | o ciclo da economia | motor próprio da Paradox | estúdio grande | só PC |
| Crusader Kings 3 | grande estratégia, muito menu | motor próprio da Paradox | estúdio grande, console por outro estúdio | PC 2020; console 2022 |
| Terra Invicta | grande estratégia, muito número | Unity | estúdio pequeno | PC |
| Balatro | jogo de número, uma pessoa | LÖVE (Lua) | uma pessoa | PC e console 2024; celular depois |
| Brotato | estúdio pequeno, todas as lojas | Godot | estúdio pequeno | Steam 2022, celular e Switch 2023, Xbox e PlayStation 2024 |
| Slay the Spire 2 | tela de cartas e números | Godot (saiu da Unity) | estúdio pequeno | PC |
| Cookie Clicker, Melvor Idle | jogo de número na Steam | web (Electron, NW.js) | pequena | PC e Steam Deck |

**Democracy 4.** Motor próprio em C++, feito por dois programadores
(DEMOCRACY, [2024?]). A versão de console saiu em 2024, feita com outro
estúdio (The Polygon Loft) e uma tela refeita para o controle (AUROCH
DIGITAL, 2024).
- **Para nós:** o gênero chega ao console. Um motor próprio, porém, pede
  anos de programador, e quem faz o jogo é uma pessoa só.

**Suzerain.** Feito em Unity (SUZERAIN, [2024?]). Saiu no PC, depois no
Switch, no celular, e em 2025 no Xbox e no PlayStation (GAMING TREND,
[2025?]).
- **Para nós:** é a prova mais forte. O jogo mais perto do SisGov no tema
  (você é o presidente, tudo é texto e decisão) chegou a todas as lojas que
  o autor quer.

**Crusader Kings 3.** No console, a tela foi refeita do zero. A ideia de usar
o controle como um mouse virtual foi descartada logo de cara, e os menus
mudaram de lugar (PARADOX INTERACTIVE, [2022?]). A crítica ficou dividida:
- os controles foram bem adaptados;
- o jogo continua cheio de menus e pesado na TV (THE SIXTH AXIS, 2022).

- **Para nós:** levar um jogo de estratégia ao console é redesenhar a tela,
  em qualquer motor. A tela do SisGov hoje depende do passar o mouse.

**Terra Invicta.** Feito em Unity. A queixa mais repetida é a tela, confusa e
desorganizada, e o estúdio refez a interface até a versão 1.0 (PC GAMER,
[2022?]; TERRA INVICTA, [2026?]).
- **Para nós:** o motor não resolve tela de muito número. Quem resolve é o
  design da tela.

**Balatro.** Feito por uma pessoa, em Lua com o LÖVE (BALATRO, [2025?]).
Saiu no PC e no console em 2024, e no celular depois (ENGADGET, [2024?]).
- **Para nós:** um jogo de números feito por uma pessoa chegou a todas as
  lojas.
- **O limite:** o LÖVE é só uma base de código, sem editor, sem cenas e sem
  ferramenta de tela.

**Brotato.** Feito em Godot por um estúdio pequeno. Saiu na Steam, no
celular, no Switch, no Xbox e no PlayStation (BROTATO, [2025?]; GEMATSU,
2024).
- **Para nós:** com Godot, um estúdio pequeno chega a todas as lojas.

**Slay the Spire 2.** O estúdio largou a Unity depois de dois anos de
trabalho, por causa da taxa que a Unity anunciou em 2023, e passou para
Godot (PC GAMER, [2026?]).

**Cookie Clicker e Melvor Idle.** São jogos feitos com a web e vendidos na
Steam (STEAMDB, [2026a?]; STEAMDB, [2026b?]). Cerca de 100 produtos da Steam
usam o Electron (STEAMDB, [2026c?]). Rodam no Steam Deck, mas às vezes é
preciso abrir o teclado da tela à mão.
- **O console:** num fórum sem data confirmada, ninguém confirma o Switch como destino
  dos motores de web. O fórum diz ainda que nenhum jogo de web saiu no
  Switch (GDEVELOP FORUM, [2021?]; fórum, a confirmar).

## As ferramentas contra o que o jogo pede

| | Web (TypeScript) | Godot | Unity | LÖVE | Motor próprio |
| --- | --- | --- | --- | --- | --- |
| Steam | sim | sim | sim | sim | sim |
| Console | praticamente fechado: seria refazer | por empresa parceira (W4 e outras), com aprovação do fabricante | oficial, mas exige a Unity Pro | Balatro chegou; caminho não estudado | refazer ou contratar |
| Celular | não estudado aqui | sim, nativo | sim, o mais forte | Balatro chegou | refazer |
| Tela de texto e tabela | a mais forte | tem dica e texto rico; tabela pede trabalho à mão | tem; Terra Invicta sofreu | à mão | à mão |
| "Um JOGO mesmo" (som, animação, controle) | tudo se constrói à parte | vem pronto | vem pronto | pouco | à mão |
| Custo | grátis | grátis, código aberto (MIT) | grátis até US$ 200 mil por ano; console só com a Pro | grátis | anos de trabalho |
| Prova no gênero | só jogos de clique | estúdios pequenos em todas as lojas; pouca grande estratégia | Suzerain, Terra Invicta | Balatro | Democracy, Paradox |

Detalhes com fonte:
- **Godot no console.** Não há saída oficial para console. Os kits dos
  fabricantes são sigilosos, e isso não combina com código aberto. Quem
  porta são empresas parceiras: a W4 para Switch, Xbox e PS5, e outras
  listadas na documentação. O caminho é registrar-se com o fabricante, ser
  aprovado e conseguir o kit (GODOT ENGINE, [2025?]).
- **Godot com C#.** No console, o C# ainda está em teste e só para Switch e
  Xbox (W4 GAMES, [2026?]). No celular é experimental, e para a web não sai
  (GODOT ENGINE, 2023). Quem quer console e celular em Godot fica no
  GDScript, a linguagem própria dele.
- **Unity no console.** Exige a assinatura Pro, ou uma chave dada pelo
  fabricante (UNITY TECHNOLOGIES, [2025?]). Em 2023, a Unity anunciou uma
  taxa por instalação. A taxa foi cancelada em setembro de 2024, e os preços
  subiram (UNITY TECHNOLOGIES, 2024).
- **Quanto cada um é usado.** Entre os jogos lançados no PC, a Unity tem cerca
  de 50%, e o Godot subiu de 0,9% (2020) para 7,1% (2025). Entre os jogos que
  faturaram mais de US$ 500 mil, o Godot cai para 4,1% e a Unity sobe para
  53,7% (GAMEDISCOVERCO, [2026?]).
- **Tabela em Godot.** Um usuário relata não conseguir mudar a largura de uma
  coluna só no contêiner de grade (GODOT FORUM, [2024?]; fórum).

## O que isso diz (leitura da IA, para o autor decidir)

1. **Com console e celular, a web sai como ferramenta do jogo.** Não há
   caminho conhecido de jogo de web no console. A primeira resposta da IA
   estava errada para o que o autor quer. A web continua boa para protótipo
   descartável, como o do ciclo central.
2. **Sobram dois: Godot e Unity.** O motor próprio e o LÖVE saem: o primeiro
   pede anos de trabalho, o segundo não tem ferramenta.
   - **Unity:** tem a prova no gênero (Suzerain, em todas as lojas). Contra
     ela: o console exige a Pro paga, ela é fechada, e o episódio da taxa
     de 2023 abalou a confiança.
   - **Godot:** é grátis e aberto, cresce rápido, e um estúdio pequeno levou
     o Brotato a todas as lojas. Contra ele: o console depende de uma
     empresa parceira; há pouca grande estratégia feita nele; tabela dá
     trabalho; e, para console e celular, a linguagem é o GDScript.
3. **A IA penderia para Godot, com GDScript.** Os motivos:
   - não custa nada até o dia do console;
   - o caminho do console existe e foi feito;
   - o código é aberto, o que combina com um trabalho acadêmico.

   O que viraria a escolha para a Unity: se o autor quiser o caminho de
   console mais provado no gênero e aceitar pagar a Pro nessa hora.
4. **Achado para o design, não para o motor:** o console pede uma segunda
   tela. A tela de hoje usa o passar o mouse como foco, e o Crusader Kings
   mostrou que o mouse virtual não serve. Fica guardado para `tela.md`, sem
   construir agora.
5. **O que isso faz com o que existe.** O código de hoje é TypeScript e não
   roda em Godot nem em Unity. O que passa é o que está escrito: os
   comportamentos esperados e os casos de teste dos documentos do motor.
   Isso só se decide no técnico, depois do design.

## Em aberto

- O que a IA não pesquisou:
  - o celular pela web;
  - como o Balatro foi ao console;
  - quanto custa a W4;
  - se o GDScript tem tipos e testes à altura do que o técnico pede.
- Testar antes de escolher: um protótipo pequeno do mapa de bolhas e de uma
  tabela, no motor escolhido.
