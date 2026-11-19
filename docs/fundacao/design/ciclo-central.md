# O ciclo central de um turno

Construído com o autor a partir de 19/nov/2026, no formato MDA (ver
`README.md`). Rascunho: muda com o protótipo.

## 1. Estética: o que o jogador sente

Nas palavras do autor:

- **O peso da lei** que está passando.
- **O contexto** em que está: entender o que acontece no país e no mundo.
- **Sentir-se como um presidente se sente**, como um político popular se
  sente. Não só agradando: sob pressão de todos os lados:
  - grupos cobrando;
  - apoiadores cobrando;
  - a economia pressionando;
  - países de fora pressionando;
  - o Senado negociando;
  - juízes tomando decisões que o afetam.

**A referência e o contraste:**
- No Victoria 3, enquanto o jogo faz as contas, mostra ao lado o que está
  acontecendo: notícias do país e do mundo, eventos ligados. Alguns
  resultados das contas viram decisões ou informações, e isso faz sentir o
  país.
- No Democracy 4 há um pequeno jornal, mas pouco detalhado; na prática se
  olham quatro índices principais e a popularidade. Há gente saindo do
  partido e algumas decisões, mas pouco.

**No vocabulário do MDA** (`../estudo/mda.md`), isso parece ser:
- fantasia: ser o presidente;
- narrativa: as notícias e os eventos que contam o que acontece;
- desafio: a pressão de vários lados ao mesmo tempo.

**Pilares a que serve:** 1 (cada ato tem consequência: o peso da lei) e 4
(o Estado por dentro: o Senado, os juízes, a máquina).

## 2. Dinâmica: o que acontece quando roda

Semente, do autor: **resultados das contas viram decisões ou informações.**
O que o sistema calcula chega ao jogador como evento para decidir ou como
notícia para entender.

### A pressão não vem toda de uma vez

Cada fonte de pressão tem a sua responsabilidade, e a sua função na
mecânica. Não chegam todas juntas.

**Limite por agentes, não por regra.** Em vez de "não pode", "não deve" ou
"não dá para subir além disso", o Senado e o STF agem como agentes que
limitam. Combina com o estudo de quem pode vetar: quanto mais atores
precisam concordar, mais difícil mudar (`../estudo/caminho-que-ganha-de-todos.md`,
parte 4).

### O turno, na ordem do jogador

A ordem é do jogador; algumas coisas são alertadas na tela.

1. **Ao passar o turno**, o jogo mostra:
   - o jornal;
   - os índices que mudaram e como mudaram;
   - o que o Senado decidiu (pode vir nas notícias).
2. **Depois**, o jogador pode ver as leis e mudá-las.
3. **E olhar a mesa**, com os papéis: pedidos, partido, Senado, Judiciário.

**A mesa não pode sobrecarregar**: tem limite de papéis.

**O papel não atendido vence, e nunca sem consequência**, por mínima que
seja. A consequência depende do papel:
- ignorar o papel de veto de uma lei: a lei passa (como no Brasil, onde o
  silêncio do presidente no prazo vale como sanção: BRASIL, 1988, art. 66,
  § 3º);
- ignorar o papel de um aliado: o aliado sente;
- ignorar algo da população: a população sente.

## 3. Mecânica: as regras

(a construir)

## Ideia, decisões e premissas

- Ideia: visão (`visao.md`), estudos do Victoria 3, do Democracy 4 e da
  consequência.
- Decisões: 002 a 006.
- Premissas: (a registrar)
