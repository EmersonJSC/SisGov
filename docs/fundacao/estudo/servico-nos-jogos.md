# Como os jogos fazem o serviço do Estado

Pergunta: como outros jogos fazem a instituição que atende (hospital,
escola, polícia), e como quem faz jogo pensa isso?

Serve a `../design/instituicoes.md`, molde Atende. O autor duvidou da regra
geral proposta (os quatro números do GDD antigo, 4.18): "fizemos tirando da
cabeça" (21/nov). Aqui entra o que outros já fizeram.

## 1. O nível que dá bônus (Victoria 3, Democracy 4)

- **Victoria 3:** a instituição (saúde, polícia, escola) tem níveis. Cada
  nível de saúde baixa a mortalidade, mais ou menos conforme a lei de saúde
  em vigor. Cada nível custa burocracia, e o custo por nível cresce com a
  população do país (PARADOX DEVELOPMENT STUDIO, [2021g?]).
- Nos comentários do mesmo diário, jogadores dizem que escola e hospital
  caberiam melhor como prédios do que como uma instituição do país inteiro
  (mesma fonte; opinião de jogador, não dado).
- **Democracy 4:** a lei é um controle de 0 a 1. O efeito é uma conta no
  índice (no exemplo do guia oficial, educação sobe 0,04 + 0,04 × o
  controle) e leva até 4 turnos para chegar inteiro. O custo fica entre um
  mínimo e um máximo, multiplicado pelo país e ajustado pela competência do
  ministro (POSITECH GAMES, [2020b?]).

**Para o jogo:** é o modelo do "ponto no índice", que a decisão 002 tirou.
Uma peça se aproveita: no Victoria 3, o custo cresce com a população. É a
fonte para "a necessidade vem do país".

## 2. O prédio com vaga e trabalhador (SimCity 4, Tropico)

- **SimCity 4:** hospital e escola atendem uma área limitada, e o prédio
  envelhece mais rápido quando está cheio e com pouca verba (WIKIPEDIA,
  [2026e]). Jogadores contam que escola e hospital fazem greve quando a
  verba não basta, e que verba e vagas são coisas separadas: mais verba
  não abre vaga (CIVFANATICS, [2011?]; opinião de jogador).
- **Tropico:** cada prédio tem a sua verba, que muda quanto ele rende; cada
  vaga de trabalho pede uma escolaridade mínima (GAMEPRESSURE, [2019?]). No
  Tropico 4, clínica sem médico é como não ter construído (PRIMA GAMES,
  [2011b?]).

**Para o jogo:** é o molde Atende: vaga, profissional, verba e fila. O
código antigo da Saúde já seguia esse caminho (vaga sem profissional não
atende).

## 3. O que pensa quem fez: poucas peças, regras em dados

- O motor do SimCity de 2013 (GlassBox) faz toda a cidade com quatro tipos
  de peça (recursos, unidades, mapas e valores gerais) ligados por regras
  escritas como dados. O próprio projetista brincou que era simples demais
  para acreditar. O objetivo era fugir das tabelas de números soltos: o que
  a simulação faz é o que o jogador vê (GAME DEVELOPER, 2012; WILLMOTT,
  [2012?]).

**Para o jogo:** confirma uma regra geral com os números de cada
instituição em dados: um motor de serviço para todas, e cada instituição só
com os seus números.

## O que isso sugere (para o autor decidir)

1. **No Atende, seguir o prédio (SimCity, Tropico), não o nível (Victoria,
   Democracy).** A verba paga vagas e profissionais; a fila é quem sobra.
2. **Os quatro números do GDD antigo deixam de ser uma regra à parte.** A
   necessidade sai da procura do país (como o custo do Victoria cresce com a
   população). O rendimento é o que se vê: atendidos contra quem precisa. A
   corrupção fica, pela máquina (decisão 004).
3. **Verba que falta:** o serviço piora aos poucos e pode parar (a greve do
   SimCity). **Verba que sobra:** vira desperdício ou corrupção.
4. **O profissional precisa existir no país** (a escolaridade do Tropico;
   a vaga sem médico do código antigo). Isso liga a Saúde à Educação.
5. **Um motor só para todos os serviços,** cada instituição com os seus
   números (GlassBox).

**O autor (21/nov):** nenhum dos dois. O nível é simples demais, o prédio é
complexo demais. O SisGov precisa do seu próprio método, a desenvolver.

Os moldes Regula e Paga ficam para outro estudo, um de cada vez.
