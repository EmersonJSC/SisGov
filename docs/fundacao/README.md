# Fundação do SisGov

Começada em 18/nov/2026. A construção parou por uma semana para fazer a base
que faltou: estudar a área, desenhar o jogo de novo e decidir a parte técnica,
antes de voltar ao código.

Esta documentação pode virar um possível TCC.

## As pastas

| Pasta | Pergunta que responde |
| --- | --- |
| [`estudo/`](estudo/) | O que outros pensaram e fizeram? (pesquisa de fora, com fonte) |
| [`design/`](design/) | O que o SisGov é e como cada parte funciona? |
| [`tecnico/`](tecnico/) | Como construir, sem código? |
| [`decisoes/`](decisoes/) | O que decidimos, quando e por quê? (uma ficha por decisão) |
| [`diario/`](diario/) | O que o autor fez, o que travou e o que aprendeu? |
| [`fontes.md`](fontes.md) | Todas as fontes, em ABNT |
| [`acervo.md`](acervo.md) | Tudo o que existia antes, para triar |
| [`regras-da-ia.md`](regras-da-ia.md) | As regras, skills e memórias da IA, para triar |

A ordem de ler e de fazer é essa: estudo, design, técnico. Decisões, diário e
fontes crescem junto com as três.

## Onde estamos

1. Visão (`design/visao.md`): feita.
2. Estudo, um tema por pilar da visão:
   - [x] O ciclo do Victoria 3 (pilar 2, "Tudo se move junto")
   - [x] As leis do Democracy 4 (a regra da mistura)
   - [x] Jogos que simulam a máquina pública por dentro (pilar 4)
   - [x] Como os jogos mostram a consequência ao jogador (pilar 1); aqui
     entra o caminho da lei pelas peças
   - [x] Como os jogos evitam o caminho que ganha de todos (pilar 3)
   - [x] A cor (`estudo/cor.md`, decisão 007, 21/nov)
   - [x] MDA: como ligar a sensação de um pilar à regra que a produz
   - [ ] Guardado: o jogo que ensina pelas regras (o brinde)
3. Design: uma mecânica por arquivo, no formato MDA. Primeiro o ciclo
   central de um turno (lei, máquina, pops, grupos, política, eleição e
   trindade), e logo depois um protótipo pequeno desse ciclo, jogado pelo
   autor com perfis opostos.
   Desde 20/nov, o caminho do design está na lista "O mínimo jogável" de
   `design/README.md`.
4. Técnico: depois do design.
5. Triagem do acervo: junto com o design, item por item.
6. Só então o código volta.

## Regras

1. **Um arquivo, um assunto.** A economia num arquivo, a saúde em outro.
2. **Cada coisa mora num lugar só.** Os outros arquivos apontam para ela, sem
   copiar.
3. **Não misturar os tipos.** O estudo não decide, o design não tem código, o
   técnico não repete o design.
4. **Nada vem da cabeça.** Toda afirmação do estudo tem fonte em `fontes.md`.
5. **Nada do que foi decidido antes está decidido.** Documento antigo só entra
   aqui pela triagem do autor, item por item (`acervo.md`).
6. **O código atual não guia nada.** Nem a linguagem em que está feito, nem
   o "o nosso jogo é assim": o jogo está sendo construído agora.
7. **O conhecimento é nosso, para montar o ambiente.** Época, dados reais e
   outros jogos servem para criarmos o ambiente em que o jogo roda; não viram
   resultado escrito. O carro não sabe o que é asfalto, mas sem ele não anda.
8. **Nada se apaga.** O que existia fica onde está.
9. **Nenhum documento novo abre antes de o anterior virar teste jogado**
   (19/nov). Adaptação da IA do conselho de não deixar o desenho correr na
   frente do teste (ZIMMERMAN, 2003; FULLERTON, 2019); os relatos de
   projetos mostram que os problemas mais comuns são escopo e recurso que
   entra a mais (PETRILLO et al., 2009; POLITOWSKI et al., 2021).

Fonte da separação por tipo de pergunta: Diátaxis (ver `fontes.md`).
