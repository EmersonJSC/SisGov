# 002. Lei mexe nas peças, nunca no índice

Data: 18/nov/2026
Estado: aceita

## Contexto
O SisGov misturava dois jeitos de a lei agir. Na rede da Saúde, a lei mexe nas
peças (verba paga médicos e postos, mais gente é atendida) e o índice sai da
contagem. Na maior parte das outras leis, a lei soma pontos direto no índice
("+10 no Atendimento"), exista a peça ou não. Sem regra de onde valia cada um,
os consertos abriam buracos novos.

O autor quer o ciclo do Victoria 3 (economia, população e política se moldam)
e a forma das leis do Democracy 4 (bolinhas e fios).

## Decisão
Toda lei funciona contando peças: mexe nos pops, na economia, na política ou
na máquina pública, e o índice é o resultado da contagem. Nenhuma lei soma
ponto direto num índice. Do Democracy 4 vem só a forma de mostrar a lei.

## Consequências
Fica mais fácil: o efeito da lei se explica pelas peças, a mesma lei dá
resultados diferentes em países diferentes, e não há duas regras convivendo.

Fica mais difícil: todo índice precisa dizer de que peças sai. Índice sem peça
precisa ganhar uma ou sair. Dá mais trabalho de desenho e de motor.

O GDD antigo já dizia isso na 4.16 ("o índice sai da contagem; lei nenhuma
mexe nele direto"), mas o código não seguiu. Fica anotado para a triagem.

## Fontes
Visão do autor (`../design/visao.md`, "O que tem de diferente"). A comparação
dos dois jogos entra no estudo.
