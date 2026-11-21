# Os eventos: como um jogo decide o que acontece e quando

Pergunta: como os eventos saem da situação do jogo, e como evitar que se
repitam e cansem?

Serve à triagem dos eventos (Parte 9 do GDD antigo), feita junto com o
estudo (autor, 20/nov). Motivo: no protótipo, a mesa deu peso no começo e
cansou depois, com papéis repetidos e o mundo parado depois das leis
postas (`../design/ciclo-central.md`).

## O narrador do RimWorld

- No RimWorld, um "narrador" escolhe os eventos. Antes de um evento, ele
  olha a riqueza da colônia, quantos colonos há, se alguém morreu ou se
  feriu há pouco e quanto tempo passou desde o último evento grande
  (AI STORYTELLERS, [2024?]; wiki de jogadores).
- O narrador padrão começa leve e aperta com o tempo e com a riqueza. Ele
  alterna pressão e alívio: empurra com um evento perigoso, dá um respiro,
  e volta a empurrar.
- Outro narrador só sorteia, com muito mais variação no quão bom ou ruim é
  o evento.
- Ao gerar, ele primeiro escolhe a família do evento e depois sorteia um
  evento dentro dela.

**Para o jogo:**
- O evento sai da situação, não de roteiro (regra antiga de 11/nov, agora
  com exemplo de outro jogo).
- O ritmo de pressão e alívio é uma resposta para a mesa que cansou: o
  jogo não manda papel todo turno; manda mais quando o país está tenso e
  dá respiro depois.
- A escolha em dois passos (família, depois o evento) ajuda a não repetir.
