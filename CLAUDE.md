# SisGov

SisGov é um simulador de governo em português. Quem joga assume a Presidência de um país e acompanha efeitos de leis no orçamento, indicadores e opinião da população.

## Este repositório é o acervo (22/nov/2026)

O jogo recomeçou em Godot, no repositório `sis-gov/` (decisão 008). O
trabalho e as regras estão em `sis-gov/CLAUDE.md` e `sis-gov/docs/`. Aqui
fica o que existia antes (código TypeScript, GDD, documentos antigos), para
consulta; nada daqui entra no jogo sem a triagem do autor.

## Fundação (18/nov/2026): vale acima de tudo abaixo

A construção está parada. O trabalho agora é a fundação, em `docs/fundacao/` (ler o `README.md` dela). Vale para todo chat, agente e skill.

- **Esquecer o código e o motor atuais** no estudo e no design. Nada de "o nosso jogo é assim": o jogo está sendo construído agora. A linguagem em que está feito também não guia nada.
- **Nada do que foi decidido está decidido.** Todo documento, regra, skill e memória anterior a 18/nov é acervo: pode estar errado e só entra na fundação pela triagem do autor, item por item.
- **O conhecimento é nosso, para montar o ambiente.** Época, dados reais e outros jogos servem para criarmos o ambiente em que o jogo roda; não viram resultado escrito. O carro não sabe o que é asfalto, mas sem ele não anda.
- **Estudar outros jogos é permitido**, com fonte (Victoria 3, Democracy 4…). Copiar não: nome, número, arte, texto.
- **Nada da cabeça.** Toda afirmação do estudo tem fonte em `docs/fundacao/fontes.md` (ABNT).
- As regras do código (GDD congelado, escopo da V1, testes, motor) estão congeladas em `docs/historico/regras-ia-18nov/CLAUDE-ate-18nov.md`, com as skills e memórias antigas. Voltam quando o código voltar, pela triagem do autor.

## Leitura inicial

1. `sis-gov/CLAUDE.md` e `sis-gov/docs/README.md` (o trabalho de agora)
2. `RETOMAR.md`
3. `README.md`

## Não abrir sem o autor pedir

- `docs/v1/desenho/` — desenhos e estudos (pesado)
- `docs/referencia/` — histórico
- `docs/arte/PROMPTS.md` — prompts das artes
- `docs/conteudo/rede.md` — referência da rede
- `docs/Exemplos/` — referência externa (nada copiado de outro jogo entra no projeto)

O que foi substituído está em `docs/historico/`.

## Como trabalhar

- Fluxo enxuto: proposta curta no chat, o autor aprova, implementa-se. Sem spec, plano em arquivo, ledger ou subagente revisor, a menos que o autor peça.
- Um passo por vez. Avisar e perguntar antes de abrir frente nova.
- Na terceira tentativa sem fechar uma tarefa, parar e rever com o autor.
- Commit com o assunto na frente (`docs: …`, `conserto: …`). Trabalho direto na `main`. `git push` só com a palavra do autor.
- Atualizar o `RETOMAR.md` antes de encerrar a rodada.
- Mostrar na tela antes de dizer que está pronto.
