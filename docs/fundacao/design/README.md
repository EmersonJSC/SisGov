# Design

O que o SisGov é e como cada parte funciona, para quem joga. Sem código.
Número só de partida, marcado "a ajustar no teste": o papel diz como
funciona; se está equilibrado, só jogando (autor, 20/nov).

Começa pelo jogo inteiro (o que é, para quem, o que se sente: os pilares) e
desce para uma mecânica por arquivo.

## O formato de cada arquivo de mecânica

Segue o MDA (`../estudo/mda.md`), começando pela sensação, como o próprio
modelo pede (decidido em 19/nov):

1. **Estética: o que o jogador sente.**
   - Qual sensação a mecânica quer provocar (as oito do MDA servem de
     vocabulário: desafio, descoberta, expressão, fantasia, narrativa…).
   - A qual pilar da visão ela serve.
2. **Dinâmica: o que acontece quando ela roda.**
   - O que o jogador vê e decide, turno após turno.
   - O que ela empurra nas outras mecânicas, e os laços que reforçam ou
     freiam.
   - Como a consequência aparece (decisão 005).
3. **Mecânica: as regras.**
   - De que peças sai (pop, região, grupo, verba, lei, máquina).
   - Como cada índice é calculado e de quê.
   - O custo e quem perde (decisão 006).

No fim de cada arquivo:
- de onde vem a ideia (aponta para `../estudo/`);
- que decisão a fechou (aponta para `../decisoes/`);
- premissas: onde a mecânica escolhe uma teoria entre outras (vai para o
  registro de premissas, decisão 006).

## O mínimo jogável

O que a primeira versão terá, bloco por bloco (20/nov). O que não está aqui
é "depois", guardado para organizar no futuro.

Um mínimo funcional, não super mínimo: pelo menos 50 leis e as instituições
delas (autor, 20/nov). Todo o mínimo se desenha antes do código, o que entra
e como funciona (a seção 3, Mecânica, de cada arquivo), para que na hora de
construir não seja preciso pensar mecânica. Depois: rodar, testar, evoluir.
Cada coisa no seu arquivo, sem um arquivo geral; o GDD final só aponta para
eles (autor).

Foco do mínimo (autor, 21/nov): funcionar com o mercado e as empresas
flutuando com as leis, o Senado e a população. O que não serve a isso fica
para a próxima fase (exemplo: comprar terra para dar lotes).

Grau por grau: primeiro a ideia de forma abstrata. Só se desce um grau (às
mecânicas e regras) quando a ideia abstrata de todo o grau de cima e a
ideia geral estiverem escritas e estudadas (autor, 20/nov).

- [x] Ciclo central (`ciclo-central.md`): testado no protótipo
- [x] Economia (`economia.md`): mínimo fechado
- [x] Sociedade (`sociedade.md`, estudo em `../estudo/sociedade.md`): mínimo fechado
- [x] Leis e máquina pública (`leis.md`): mínimo fechado
- [x] Política (`politica.md`, estudo em `../estudo/politica.md`): mínimo fechado
- [x] Mídia, mundo e eventos (`midia.md`, `mundo.md`, `eventos.md`, com estudos): mínimo fechado
- [x] Tela (`tela.md`): mínimo fechado; cor pela decisão 007; mapa e
  ministérios passados do código para texto (21/nov); popularidade da lei
  no mínimo
- [ ] Estudos atrasados do grau de cima: sociedade (feito, 21/nov), ciclo e
  crise da economia (feito e aceito, 21/nov), ponto doce das leis (feito,
  21/nov, `../estudo/ponto-doce.md`; a ideia aceita, as sugestões descem)
- [ ] Instituições (`instituicoes.md`): quatro moldes aceitos; o molde é da lei (21/nov); a Saúde
  primeiro, em `saude.md`
- [ ] Conferir a ideia geral (visão e esta lista) contra todos os blocos
- [ ] Descer um grau: a seção 3 (Mecânica) de cada arquivo
- [ ] Depois do design: o técnico, e o código volta

A visão está em `visao.md`. O GDD antigo (`../../jogo/gdd.md`) é acervo: só entra por
triagem.
