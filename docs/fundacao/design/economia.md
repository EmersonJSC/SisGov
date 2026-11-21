# A economia

Construído com o autor a partir de 19/nov/2026, no formato MDA (ver
`README.md`). Rascunho. Estudo de apoio: `../estudo/economia.md`.

**Fronteira** (proposta da IA, aceita pelo autor): a economia termina
quando o dinheiro chega ao pop (salário, lucro, dividendo, demissão); o que
o pop faz com ele (padrão de vida, opinião, voto) é a parte social. A
economia sempre termina nos pops (autor).

## 1. Estética: o que o jogador sente

Nas palavras do autor, a economia vai bem quando:
- o PIB sobe: o país produz mais, mesmo que a riqueza fique concentrada
  (produzir mais não quer dizer dividir igual);
- a renda das famílias sobe;
- o país se industrializa. Importante: para quem chega tarde, como a América
  Latina, isso ficou mais difícil (RODRIK, 2016). Em 2026, industrializar é
  desafio, não coisa garantida.

**Duas camadas** (leitura da IA, aceita pelo autor): o presidente olha o PIB
e a indústria e sente o orgulho de construir; o povo sente o bolso (renda,
preço, emprego). A tensão está entre as duas: o PIB pode subir sem o povo
sentir, ou o povo sentir tarde demais para a eleição.

**A referência e o contraste:**
- No Democracy 4 a economia é simples: o difícil é manter o social e o
  gasto e a receita em dia.
- No Victoria 3, o que encanta o autor: bens que precisam de prédios
  (fábricas, fazendas) para serem produzidos; produto industrializado que
  depende de produto de base; produto caro aquece o mercado e, no privado,
  abre mais fábricas; produto barato demite e gera desemprego; empresas
  donas de um conjunto de prédios. "Toda essa mecânica de equilibrar um
  mercado me encanta muito."
- O que falta no Victoria 3: um ponto limite em que, depois de um conjunto
  de leis, o país se desenvolve sozinho. Outros jogadores sentiram o mesmo
  (`../estudo/economia.md`, parte 2).

## Triagem do GDD antigo (19/nov)

Os 16 blocos da Parte 3 do `docs/jogo/gdd.md`, marcados pelo autor.

| Bloco | Marca | Nota do autor |
| --- | --- | --- |
| 1. Base no Victoria 3 (prédios, bens, mercados, pops com emprego, salário e padrão de vida) | entra | |
| 2. Quem constrói | entra, corrigido | O jogador dá as condições com a lei; o **público e o privado** constroem e investem a partir delas. |
| 3. Nenhum dinheiro some | estudo | No máximo tentar: criar um ciclo para o dinheiro. |
| 4. Ciclo econômico e crise | entra | Necessário. |
| 5. Atualizado para hoje (serviços, informal, crédito, banco central, economia digital, capital) | estudo | Entender primeiro. |
| 6. Mercado (setores, cadeia, mercado do país e do mundo, preço) | talvez DLC | Ver a pergunta em aberto 1. |
| 7. Empresas e prédios | entra, corrigido | Ver abaixo. |
| 8. Trabalho (vagas por formação, salário, informal) | entra | Na base, sim; entender melhor. |
| 9. Lucro (caminho até o dividendo, tipos de dono, investimento) | entra | Como o sistema "deveria" funcionar. Sempre termina nos pops. |
| 10. Consumo (cesta por renda, necessidade com vários bens) | estudo | |
| 11. Dinheiro e bancos | estudo | Possível, mas gamificar ao máximo para não ficar chato. |
| 12. Bolsa | estudo | Buscar jogos que usam bolsa. |
| 13. Estatais (estatizar e privatizar por operação) | estudo de caso | Possível. |
| 14. Comércio exterior | depois | Quando houver mercado externo. |
| 15. 12 setores com regra própria | estudo | |
| 16. Finanças públicas | estudo | |

**Empresas (bloco 7, nas palavras do autor):**
- Companhia e empresa são a mesma coisa; o nome é **empresa**.
- Uma empresa é um conjunto de prédios que dá lucro de alguma maneira; cada
  fábrica não é uma empresa.
- O jogador não vê os prédios como no Victoria 3: o acesso central é a
  empresa.
- No Victoria 3 se controlam os prédios e mudam as empresas. Aqui se mexe
  nas leis, as leis mudam as empresas, e as empresas mudam os prédios.
- Exemplo: o petróleo cai, as empresas de petróleo fecham prédios, e isso
  gera desemprego.

## O mínimo jogável (fechado em 20/nov)

Proposta da IA, aprovada pelo autor: a primeira versão é o mínimo jogável;
o resto vai para "depois", sem estudo agora. Cálculo complexo não gera
decisão interessante sozinho (`../estudo/economia.md`, parte 2): cada peça
precisa dar ao jogador uma decisão ou uma pressão.

- **Empresas:** poucos setores. Cada empresa tem um dono (privado do país,
  estrangeiro ou Estado) e um número de prédios.
- **Preço:** cada setor vende a um preço que sobe e desce com o ciclo do
  mundo; às vezes vem um choque (o petróleo despenca, a comida dispara).
- **Lucro:** o que a empresa vende menos salários e impostos. Uma parte vai
  ao dono (renda dos ricos, Tesouro, ou sai do país); a outra é reinvestida
  e abre prédios. Com prejuízo, a empresa fecha prédios e demite.
- **O público também investe:** a lei põe dinheiro, e o Estado abre prédios.
- **Ciclo e crise:** entram. Único estudo que fica, curto.
- **Consumo** (lado social, pela fronteira): cada pop tem um custo de vida,
  uma cesta de comida, moradia e contas, cujo preço segue os setores. A
  renda menos o custo de vida dá o padrão de vida. Do Victoria 3 fica a
  ideia de que o preço caro aperta o pobre primeiro; saem os níveis de
  riqueza e a troca de um bem por outro.

**Depois (guardado, sem estudo agora):** cadeia entre produtos e os dois
mercados em detalhe (DLC, autor), dinheiro e bancos, bolsa, estatais por
operação, comércio exterior, os 12 setores com regra própria, finanças
públicas em cinco contas, economia de hoje (serviços, informal, digital,
capital), nenhum dinheiro some.

## Em aberto

- **Ciclo e crise:** estudo feito em 21/nov (`../estudo/ciclo-e-crise.md`).
  Sugere, para o autor decidir: ciclo do mundo irregular (subidas longas,
  quedas curtas, sem data certa); no mínimo a recessão comum e o choque de
  preço, a crise financeira e a parada súbita quando houver bancos e
  câmbio; a crise derruba a receita do Tesouro sozinha; a causa da crise
  em disputa, contada por cada mídia; e um laço novo, governo instável
  derruba o investimento. **Aceitas as cinco** (autor, 21/nov).
