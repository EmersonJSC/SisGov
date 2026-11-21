# A sociedade

Construído com o autor em 20/nov/2026, no formato MDA (ver `README.md`).
Rascunho. Começa onde a economia termina: quando o dinheiro chega ao pop
(fronteira em `economia.md`).

Para o autor, os pops são a mecânica mais estruturada até agora, e boa
parte já existe no código antigo. O código não guia o desenho (regra 6 da
fundação): o desenho vem primeiro, e o código é conferido contra ele no
passo técnico.

## O mínimo jogável (20/nov)

Triagem da Parte 2 do GDD antigo (`docs/jogo/gdd.md`). Marcas propostas
pela IA; o autor não mudou nenhuma.

| Seção do GDD antigo | Marca | Nota |
| --- | --- | --- |
| 2.1 Pops e renda | mínimo, encolhido | Poucos pops; renda por fonte (salário, lucro, transferência). Subir de estrato e estudar ficam para depois. Já existe em grande parte no código (autor). |
| 2.2 Demografia | depois | Só pesa com Previdência e Educação. Já existe no código; conferir se bate com o desenho (autor). |
| 2.3 Padrão de vida | mínimo | Renda menos custo de vida (o consumo de `economia.md`); a piora pesa mais que o nível. |
| 2.4 Opinião | mínimo, sem a rede da pessoa | Bolso mais forte; o porquê à vista (provado no protótipo). Da memória, duas regras: tirar dói mais do que dar agrada; o eleitor julga a melhora, não o nível. Rede da pessoa e botão Espiar ficam para depois. |
| 2.5 Bússola | mínimo, os dois eixos | A régua comum que localiza o lado político de cada ser (pop, grupo, partido, lei, ministro…). A IA propôs um eixo só para o mínimo; o autor manteve os dois (20/nov). |
| 2.6 Grupos de interesse | mínimo, poucos grupos | A força dos grupos é o centro da decisão 003. Radicais e lealistas ficam para depois. |
| 2.7 Organizações | depois | |
| 2.8 Saída e voz | depois | |
| 2.9 Território | mínimo, poucos estados | "Um país com poucos estados" (autor, 20/nov). Cada estado tem a sua mistura de setores e de pops (estado do petróleo, do agro, industrial), para o choque da economia bater num lugar e não no outro (proposta da IA, aceita). |

## Em aberto

1. **Para o bloco da política:** senadores saindo dos estados (como os
   três por estado no Brasil), para a crise de um estado virar voto no
   Senado. Ideia da IA; o autor achou melhor.
2. **Mais eixos na bússola?** O autor perguntou (20/nov). Cuidado da IA:
   cada eixo pede posição em toda lei, pop e grupo, e a bússola não aparece
   na tela, então mais eixos tornam o porquê mais difícil de ver. Proposta:
   dois eixos no mínimo; um eixo novo só entra quando aparecer um conflito
   real que os dois não conseguem mostrar. A decisão 004 já deixou outros
   eixos de orientação em aberto.
3. **O eixo social precisa de lei** (cuidado da IA): ele só faz efeito se
   houver no mínimo leis com posição social (drogas, armas, meio ambiente,
   costumes). Sem elas, o eixo existe e não mexe em nada. Decide-se no
   bloco das leis.
4. **Estudo da sociedade:** feito em 21/nov (`../estudo/sociedade.md`).
   Confirma o bolso mais forte, a perda que dói mais, a memória curta, os
   dois eixos, a força do grupo pequeno e o choque que bate num estado.
   Traz duas peças novas para a mecânica: o ponto de referência da piora (o
   que o pop tinha ou o que esperava) e o risco do ciclo político (apertar
   no começo e afrouxar no fim), a testar pela decisão 006.
5. **O peso da desigualdade depende do bolso** (autor, 21/nov; estudo em
   `../estudo/cor.md`, parte 6): a ideologia dá a base, e o padrão de vida
   parado ou piorando multiplica (efeito túnel, HIRSCHMAN; ROTHSCHILD,
   1973; Chile, 2019). Entra no estudo da sociedade.

