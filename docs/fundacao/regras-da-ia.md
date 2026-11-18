# Regras da IA: triagem

As regras que a IA lê antes de trabalhar: o `CLAUDE.md`, as skills
(`.claude/skills/`) e as memórias (fora do projeto, na pasta de memória do
Claude). Tudo anterior a 18/nov/2026 é acervo, como os documentos.

**Congelado em 18/nov/2026** (autor): tudo foi guardado em
`docs/historico/regras-ia-18nov/` para buscar depois, e não carrega mais:
- `CLAUDE-ate-18nov.md`: o `CLAUDE.md` inteiro como estava;
- `skills/`: as 10 skills antigas (a `sisgov-ordem` foi removida pelo autor;
  só a `sisgov-rodada` segue ativa);
- `memorias/`: as memórias antigas e o índice como estava.

Ficaram ativas só as memórias de jeito de trabalhar (tabela abaixo). As
ideias de design antigas passam pela triagem como o acervo.

Quando uma regra for buscada, o autor marca a linha: **mantém**,
**atualiza** (diz o quê) ou **aposenta**. A coluna "Proposta" é só sugestão
da IA.

## CLAUDE.md

| Seção | O que diz | Problema | Proposta | Autor |
| --- | --- | --- | --- | --- |
| GDD congelado | GDD não muda até a V1 | Vale só para o código; o GDD virou acervo | Mantém, só para o código | pendente |
| Leitura inicial | Ler README, RETOMAR, GDD | O GDD não é mais a fonte | Atualiza: fundação primeiro (feito o item 0) | pendente |
| Não abrir | Pastas pesadas; "nada do Democracy 4 entra" | O estudo agora lê o Democracy 4 de fontes de fora | Atualiza: "nada copiado do Democracy 4" | pendente |
| "Antes de propor, ler o GDD" | Ler a parte da mecânica no GDD | Contradiz a fundação | Aposenta enquanto durar o estudo | pendente |
| Como trabalhar | Fluxo enxuto, um passo, testes, commit | Fala do código | Mantém para o código; o fluxo enxuto vale também agora | pendente |

## Skills

| Skill | Para que serve | Problema | Proposta | Autor |
| --- | --- | --- | --- | --- |
| sisgov-rodada | Atualizar o RETOMAR | Nenhum | Mantém | ativa |
| sisgov-gamedesign | 6 perguntas antes de desenhar | "Nada do Democracy 4"; "medir no código antes de opinar" | Atualiza: as 6 perguntas podem ir para o design | pendente |
| sisgov-lei-boa | Lei boa e lei ruim, com as palavras do autor | Apoia-se no GDD Parte 4 e em "ligar no motor" | Triagem dos casos: material bom para o design das leis | pendente |
| sisgov-lei | Escrever o JSON da lei | A lei soma efeito direto no índice (contradiz a decisão 002); "nada do Democracy 4" | Aposenta; refazer quando o design das leis existir | pendente |
| sisgov-instituicao | Revisar uma instituição (feita com a Saúde) | Feita sobre o código atual (pontos de lei, deriva) | Os 13 erros vão para o diário; o método se refaz depois | pendente |
| sisgov-ordem | Seguir a ordem de construir | Aponta para `requisitos.md` (17 passos), trocado pelo plano antes mesmo da fundação | Removida | removida (autor, 18/nov) |
| sisgov-passo | Abrir e fechar um passo do roteiro | Cita a "seção 18 do GDD", que não existe mais | Atualiza quando o código voltar | pendente |
| sisgov-mecanica | Mapa de onde fica cada coisa | Não tem a fundação | Atualiza o mapa quando o código voltar | pendente |
| sisgov-calculo | Cálculo econômico no motor | Fala do código | Mantém para o código | pendente |
| sisgov-pais | Pasta de país no código | Fala do código | Mantém para o código | pendente |
| sisgov-icones | Ícones | Fala da arte | Mantém | pendente |
| sisgov-lote | Trabalho braçal com agentes | Nenhum | Mantém | pendente |

## Memórias

### Jeito de trabalhar (valem agora)

| Memória | O que diz | Proposta | Autor |
| --- | --- | --- | --- |
| Fundação acima de tudo | Esta regra (18/nov) | Mantém | pendente |
| Estudo acadêmico | A semana de estudo, possível TCC | Mantém | pendente |
| Número real é referência | Dado real só põe no eixo | Mantém (combina com o asfalto) | pendente |
| Autor decide | A IA lista, o autor decide | Mantém | pendente |
| Foco numa frente | Fechar uma coisa antes de abrir outra | Mantém | pendente |
| Onde parei | Atualizar o RETOMAR | Mantém | pendente |
| Economizar token | Fluxo enxuto | Mantém | pendente |
| Texto para leigo | Exemplo do dia a dia, sem jargão | Mantém | pendente |
| Guardar no projeto | Relatório vai para o projeto | Mantém | pendente |
| Dados rasos | Conferir número na internet, sem ir fundo | Mantém | pendente |
| Agentes simples | Agentes em modelos menores | Mantém | pendente |
| Construir junto | Sistema novo peça por peça com o autor | Mantém | pendente |
| Nível de cima | Ver o todo antes da peça | Mantém (é o espírito da fundação) | pendente |
| Não confirmar miudezas | Acabamento dentro da tarefa: fazer e avisar | Mantém | pendente |
| O GPT saiu | Trabalho braçal volta ao Claude | Mantém | pendente |
| Sem Fable | Opinião de design na conversa | Mantém | pendente |

### Contradizem a fundação

| Memória | O que diz | Problema | Proposta | Autor |
| --- | --- | --- | --- | --- |
| GDD antes de responder | Ler o GDD antes de opinar | O GDD é acervo | Aposenta durante o estudo | pendente |
| Líder técnico | "Medir no código antes de opinar" | O código não guia o estudo | Atualiza: discordar do autor continua; medir no código só quando o código voltar | pendente |
| Planilha antes | "Não criar documentos novos" | A fundação cria documentos | Atualiza ou aposenta | pendente |
| Disputa desde o início | Sala de 4 especialistas antes do autor | Contradiz "construir junto" e "sem agentes" | Aposenta | pendente |

### Só para o código (voltam quando o código voltar)

GDD congelado, GDD sem números, Check só com a mecânica inteira, Sem teste em
mecânica instável, Sem desvio, Requisitos com agentes, Partes jogáveis, Duas
planilhas. Proposta: mantém, só para o código. Autor: pendente.

### Ideias de design antigas (passam pela triagem como o acervo)

Não são regras de trabalho: são decisões de design anteriores à fundação.
Cada uma pode entrar no design, ficar como história ou sair.

| Memória | Ideia | Nota da IA | Autor |
| --- | --- | --- | --- |
| Base em ciclo | População no centro, ligada à economia e ao governo | Combina com a decisão 003 | pendente |
| Resultado emerge | A lei não tem condição escrita; o estado do país muda o sentido | Combina com a 002 e com o asfalto | pendente |
| Três camadas | Pop, grupo e organização | Perto do Victoria 3 (pop, grupo de interesse, movimento) | pendente |
| Lados equilibrados | Contar os lados antes de listar leis | | pendente |
| Público-alvo | Jogador criativo, que gosta de números | Já está na visão | pendente |
| Simulador de governo | Medir por decisão e lei | | pendente |
| Jogo não se sente | O jogador não sente o efeito; turno de 2 meses | | pendente |
| Divertido antes de bonito | Simples e funcional primeiro | | pendente |
| Jogável não é demorado | Nenhum efeito neutro | Perto do pilar 1 | pendente |
| Lei é bolha | Toda lei é bolha no mapa | Combina com a "cara do Democracy" | pendente |
| Leis se dividem | Nenhuma lei é uma barra só com efeito grande | | pendente |
| Leis x decisões | Opções de menu são Ato ou Operação, não lei | | pendente |
| Mercado indireto | Nenhuma lei dá lucro a um produto | | pendente |
| Órgãos e verba | O jogador não escolhe a fazenda; a lei dá verba ao órgão | Perto do pilar 4 | pendente |
| Instituição e ministério | Instituição é a menor peça; ministério é a caixa | Perto do pilar 4 | pendente |
| Módulos independentes | Cada parte funciona sozinha; ligações depois | Pode contradizer "tudo se move junto" | pendente |
| Sem pontos de ação | O limite vem do mundo e só atrasa | O Democracy 4 usa capital político | pendente |
| Caminhos sem núcleo | Foco numa área, eleição pela promessa | | pendente |
| Ministros | O básico feito; o resto depois | | pendente |
| Narrativas | Entram na V1; cada mídia conta do seu jeito | | pendente |
| Países reais entram | 10 maiores economias jogáveis | | pendente |
| Avaliar índices | Ligar tudo o que o índice exige | | pendente |
| Fases grandes | Desenhar a fase toda de uma vez | Jeito de trabalhar, mas antigo | pendente |
| Reunir tudo | A planilha reúne informação e mecânica | | pendente |
| Lei ou processo | Já aposentada em 14/nov | Aposenta | pendente |
