# Inventário: o código contra a fundação (22/nov/2026)

Pedido pelo autor: olhar o que já temos (código) e o que já conversamos e
estudamos; o que não foi conversado nem estudado se apara ou se desenha fora
do código; depois se vê se o código responde como escrevemos. "O código não
guia, o código é guiado" (autor, 22/nov). Assim se corrige sem perder o que
existe.

**De onde a IA tirou isto:** os documentos do motor (`src/motor/*/*.md`,
cerca de 2 mil linhas, escritos antes do código, com o comportamento
esperado), o tamanho de cada parte, as 513 leis contadas por script, e os
testes (1.140 passando em 22/nov). Não foi lido o código linha por linha:
onde diz "conferir", é preciso abrir o código.

## O método do autor, visto com crítica

Faz sentido, e é o jeito comum de trabalhar: o papel é a especificação, o
código é conferido contra ela. Três cuidados:

1. **O papel não pode crescer de novo.** Só se desenha fora do código o que o
   foco precisa e o que falta. Senão volta o problema 2 da revisão.
2. **Para conferir, o papel precisa dizer o comportamento esperado.** O
   código já tem esse molde: cada documento do motor começa com
   "Comportamento esperado (escrito antes)" e um caso (imposto de 20% para
   30%: a renda de todos os pops cai na mesma proporção). É a ponte: o papel
   escreve o caso, o teste confere.
3. **A quebra da 002 é grande.** 390 das 513 leis somam ponto num índice, e
   332 estão com o canal "espera" (sem jeito de chegar às peças). Por isso as
   leis do mínimo precisam ser escolhidas cedo: corrigir 50 é um trabalho,
   corrigir 513 é outro jogo.

## As quatro marcas

- **Fica:** temos no código, conversamos e tem estudo. Só conferir.
- **Aparar:** temos no código, mas a fundação marcou "depois" ou nunca
  conversou. Desliga-se, sem apagar.
- **Choca:** o código faz o contrário de uma decisão.
- **Falta:** o papel pede e o código não tem. Desenha-se fora do código.

## Economia (o foco)

| Peça | Código | Papel e estudo | Marca |
| --- | --- | --- | --- |
| Setores, preço do país e do mundo | fatias 1 a 6 do mercado | mínimo; Victoria 3 | fica |
| Ciclo e choque | fatia 5a | aceito (ciclo irregular, 21/nov); `estudo/ciclo-e-crise.md` | fica; conferir se o ciclo do código é irregular |
| Emprego, salário e lucro por setor | fatias 4 e 1b | mínimo | fica |
| Lucro, reinvestir, fechar | por setor (1b) | mínimo, por empresa | fica pela metade |
| **Empresa com dono** | não existe: o código tem setor, não empresa | mínimo; "o acesso central é a empresa" (autor) | **falta, e é o centro do foco** |
| O público investe | obras pela verba | mínimo | fica |
| Custo de vida, cesta, padrão de vida | passo D | mínimo | fica |
| Energia, capacidade contra demanda | fatia 7 | conversado em 21/nov, sem estudo na fundação | fica; estudo a fazer |
| Juro e banco central | fisco | fora do mínimo (estudo) | aparar |
| O PIB sair da produção | adiado (5b) | não conversado | falta saber; hoje a verba muda quem recebe, não o PIB |

## Sociedade

| Peça | Código | Papel e estudo | Marca |
| --- | --- | --- | --- |
| Pops com renda por fonte | 25 tipos, mais crianças | mínimo com poucos pops | fica, mas aparar a quantidade |
| Bússola de dois eixos | sim | mínimo | fica |
| Satisfação pela melhora, não pelo nível | renda contra a esperada | estudo da sociedade (o eleitor julga a melhora) | fica |
| Satisfação pelos índices cobrados | 1 ponto por ponto do índice | os índices vêm das leis que somam ponto | choca (pela 002, em cadeia) |
| Tirar dói mais do que dar | não visto | estudo da sociedade | falta; conferir |
| Grupos | 16 | mínimo com poucos | fica, aparar a quantidade |
| Estados | existem, ninguém lê | mínimo (o choque bate num estado; senadores por estado) | fica pela metade |
| Demografia, saída, organizações, radicais | sim | depois | aparar |

## Leis e máquina

| Peça | Código | Papel e estudo | Marca |
| --- | --- | --- | --- |
| Lei soma ponto no índice | `motor/efeitos`: 390 leis | decisão 002 | **choca: a quebra central** |
| Lei que age pelas peças | imposto, verba, transferência, preço, direito (cerca de 100 leis) | decisão 002 | fica |
| Ponto doce do imposto | "até o pico do país" | ideia aceita (21/nov); o pico pela soma | fica; conferir a soma |
| Máquina | órgão com verba, necessidade, rendimento e corrupção | 004: tamanho e força | choca em parte: os quatro números não são a 004 |
| Força da máquina construída por lei (concurso) | não visto | 004; provado no protótipo | falta |
| Ministro dá "força" ao efeito | força = 0,6 + 0,008 × competência | multiplica o ponto da 002 | choca |
| Lei que se perde por quatro causas | só a corrupção | 005 | fica pela metade |
| Programas | sim | tela: depois | aparar |

## Política

| Peça | Código | Papel e estudo | Marca |
| --- | --- | --- | --- |
| Duas casas, coligação, termômetro, moedas, decreto, veto, quórum | sim | mínimo; Abranches, Figueiredo e Limongi | fica |
| Senadores por estado | Senado por partido | mínimo | falta |
| Eleição em dois turnos, promessa, desgaste | sim (desgaste 2,25 por mandato) | mínimo; Nannestad e Paldam | fica |
| Termostato da opinião | não visto | 006 | falta; conferir |
| Trindade (perde sem presidente e sem vice) | a partida acaba ao perder a eleição | 006 | falta |
| Impeachment | fora do passo | mínimo | falta |
| Juízes com nome e ficha | sim | mínimo só ver | fica |

## Mídia, mundo, eventos, tela

| Peça | Código | Papel e estudo | Marca |
| --- | --- | --- | --- |
| Jornal que sai das contas | 3 notícias dos fatos do turno | mínimo; provado no protótipo | fica |
| Mídia que aumenta ou reduz o assunto | emissoras existem, ninguém lê | mínimo | falta |
| Potências na bússola, opinião pela distância | sim | mínimo; Bailey e outros | fica |
| Mesa | só a sanção | mínimo com famílias e ritmo de pressão | fica pela metade |
| Mapa e começo da partida | sim, grandes | mínimo, passados para texto | fica |
| Cor de bom e ruim | sim | 007 | choca |

## Instituições de serviço

| Peça | Código | Papel e estudo | Marca |
| --- | --- | --- | --- |
| Saúde com vagas, profissionais e fila | sim | rascunho de 21/nov; jogos estudados | fica; soma ponto no desvio (choca em parte) |
| Moradia, estoque de casas | sim | rascunho | fica; as outras leis da moradia somam ponto |
| Saneamento | sim | rascunho | conferir |
| Índices de jogabilidade (135) | base mais as contribuições das leis | 4.16: poucos, contados | choca |

## O que o inventário mostra

1. **Muito fica.** Mercado, pops, bússola, Congresso, eleição, mundo, jornal,
   mapa: estão no código, foram conversados e têm estudo.
2. **Há o que aparar:** juro, demografia, saída, organizações, radicais,
   programas e a quantidade de pops e grupos.
3. **O que choca tem uma raiz só:** a lei que soma ponto (390 leis, os 135
   índices, a força do ministro, a satisfação pelos índices). Consertada a
   raiz nas leis do mínimo, o resto acompanha.
4. **O que falta e pesa:** a empresa com dono (o centro do foco), a força da
   máquina pela lei, a trindade, o impeachment, o termostato, a mídia como
   lente, a mesa com famílias.

## O próximo passo, pela ordem do autor

1. O autor marca este inventário (fica, aparar, choca, falta), linha por
   linha ou só onde discorda.
2. Escolher as leis do mínimo: elas dizem quais índices e peças ficam.
3. Desenhar fora do código só o que falta, começando pela empresa, cada peça
   com o comportamento esperado.
4. Conferir o código contra o papel e corrigir.
