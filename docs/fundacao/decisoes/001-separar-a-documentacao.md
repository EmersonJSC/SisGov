# 001. Separar a documentação

Data: 18/nov/2026
Estado: aceita

## Contexto
O GDD juntava ideia, regra, número e o que está no código. Decisões mudavam
sem registro, e o mesmo assunto aparecia em vários arquivos. A construção
seguia sem base.

## Decisão
A documentação nova mora em `docs/fundacao/`, separada pela pergunta que cada
parte responde: estudo, design, técnico, decisões, diário e fontes. O que
existia fica onde está e é listado em `acervo.md` para triagem.

## Consequências
Fica mais fácil achar cada coisa e saber de onde veio. Fica mais trabalho:
cada item antigo passa pelo autor antes de entrar. Os arquivos antigos e o
congelamento do GDD seguem valendo para o código até a fundação chegar à
revisão do código.

## Fontes
Diátaxis; registro de decisão de arquitetura (ver `../fontes.md`).
