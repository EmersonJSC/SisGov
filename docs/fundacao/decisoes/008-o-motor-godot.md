# 008. O motor: Godot, com GDScript

Data: 22/nov/2026
Estado: aceita

## Contexto
O estudo de caso das ferramentas (`../estudo/ferramentas.md`) refez a
primeira resposta da IA, que tinha recomendado a web por viés do código que
já existe. O autor quer o jogo no console e no celular, e "um JOGO mesmo".
Para console, a web não tem caminho conhecido. Sobraram Godot e Unity.

O autor também disse que não gosta do visual atual, e resumiu o problema do
código: "construímos muito a jogabilidade e esquecemos das mecânicas certas,
então o jogo tá bem feito, bonito, mas injogável".

## Decisão
1. O jogo passa a ser feito em **Godot**, com **GDScript tipado**, na pasta
   `sis-gov/` (projeto criado pelo autor).
2. Começa pela **versão mínima**. As leis entram aos poucos, mínimo por
   mínimo (autor).
3. Do visual, vem **o mapa inicial como está**: o núcleo, a física e o jeito
   como funciona (autor). Proposta da IA: o mapa mostra só as peças que já
   existem no mínimo, sem bolha de enfeite.
4. O código TypeScript fica no repositório, sem apagar, como acervo. O que
   passa para o Godot é o que está escrito: as decisões, os comportamentos
   esperados e os casos de teste dos documentos do motor.
5. **A regra contra os vícios.** Uma peça só entra no Godot se:
   - estiver na página do mínimo;
   - tiver o comportamento esperado escrito antes;
   - a peça anterior já tiver sido jogada.

   Os vícios que a regra evita (da revisão e do inventário):
   - a lei que soma ponto no índice;
   - o mínimo do tamanho do jogo inteiro;
   - a tela antes da regra;
   - emendar;
   - número sem teste.

## Consequências
Fica mais fácil:
- o console, por empresa parceira;
- o celular;
- o custo, que é zero até o console.

O teste da ferramenta (22/nov, Godot 4.6.3) mostrou três coisas:
- os testes rodam sem abrir janela, e uma falha sai como erro;
- o GDScript com tipos recusa o tipo errado antes de rodar;
- a IA consegue tirar foto da tela para mostrar ao autor.

Fica mais difícil:
- refazer a simulação inteira;
- montar as tabelas à mão;
- depender de parceiro e da aprovação do fabricante para chegar ao console.

A conferir: o projeto nasceu no renderizador Forward+, o de computador. Para
celular e console pode ser melhor o Mobile ou o de Compatibilidade, e a
placa de vídeo do autor é fraca (MX110). Para o console, a tela também vai
precisar funcionar sem o passar o mouse (`../estudo/ferramentas.md`, item 4).

## Fontes
`../estudo/ferramentas.md`; GODOT ENGINE ([2025?]); GODOT ENGINE (2023);
W4 GAMES ([2026?]); UNITY TECHNOLOGIES ([2025?]).

Nota (22/nov, mesmo dia): o projeto `sis-gov/` ganhou repositório git
próprio, separado do repositório da documentação (autor). O renderizador
passou para o de Compatibilidade, que a documentação do Godot indica para
jogo 2D e aparelho fraco (GODOT ENGINE, [2026?]); rodou na máquina do autor.
