---
name: feedback-check-uma-vez-dia
description: npm run check completo só ao terminar a mecânica INTEIRA (ex.: Grupos todo), não por camada nem por subpasso
metadata:
  type: feedback
---

O `npm run check` completo roda **só quando a mecânica inteira termina** (ex.: o item Grupos do PLANO com as camadas A, B, C e o que mais ele pedir), e não ao fim de cada camada. Autor corrigiu em 30/out depois de eu oferecer o check ao fechar a camada C.

**Why:** leva ~20 min; o autor quer economizar tempo e token.
**How to apply:** durante a mecânica, só testes do que mudou e `npx tsc -b`. Não oferecer o check ao fechar camada ou subpasso. Push só depois do check, com a palavra do autor. Não mexer na máquina enquanto roda. Ver [[feedback-economizar-tokens]].
