---
name: requisitos-aos-poucos
description: A rodada de requisitos e auditoria com agentes (prompt-requisitos.md) gastou ~17% da cota para pouco resultado; o autor não gostou. Não repetir o molde
metadata:
  node_type: memory
  type: feedback
  originSessionId: e4b3b7d2-a833-42e3-b1ac-15102f1e754c
  modified: 2026-11-15T02:50:13.540Z
---

Em 14/nov/2026 a Parte 1 dos requisitos e a auditoria do motor (`docs/jogo/prompt-requisitos.md`) custaram cerca de 17% da cota. Foram 6 agentes Sonnet e Haiku: ~95 mil tokens por lote nos requisitos e ~240 mil na auditoria. Dois mapas foram perdidos porque o `cortar.py` apagou as saídas. Saíram 105 requisitos, quase todos repetindo o GDD, e só alguns achados úteis: o dinheiro some, o Congresso barra demais, a Aprovação declarada ninguém lê, código duplicado. O autor: "gastou de mais pra coisa de mais pra complicar de mais e fazer de menos, não gostei."

**Why:** o processo virou o produto. Muitas fases, muitos agentes e muito papel para achar meia dúzia de problemas que um grep dirigido acharia.

**Combinado depois (14/nov):** os requisitos não se fazem do projeto todo de uma vez. Cada mecânica ganha os seus na hora em que for construída. O passo é ler a seção do GDD, listar em poucas linhas o que ela pede, conferir no código só isso e construir. A lista entra no `requisitos.md`, na Parte da mecânica.

**How to apply:** não rodar as outras Partes nesse molde. Quando for conferir uma mecânica, conferir direto no código o que ela pede (poucas perguntas certas, grep, ler o trecho), sem rodada de agentes. Dizer o custo antes de qualquer coisa com agente. Ver [[feedback-economizar-tokens]], [[feedback-construir-junto]] e [[feedback-agentes-simples]].
