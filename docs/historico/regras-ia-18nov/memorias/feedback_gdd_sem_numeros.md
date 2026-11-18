---
name: gdd-sem-numeros
description: "GDD guarda a ideia, não o balanceamento; número (peso, limite, custo) se ajusta no código sem descongelar"
metadata:
  node_type: memory
  type: feedback
  originSessionId: c5f9c19e-e10e-4940-ac8c-20a5fe8fa9ee
  modified: 2026-11-16T12:52:36.983Z
---

Autor (16/nov/2026): "GDD não sabe sobre balanceamento, somente a ideia". Pesos, limites e custos moram no código/JSON e mudam sem pedir para descongelar o GDD.

**Why:** perguntar "vai para o depois-da-v1 ou descongela?" a cada número travava o ajuste fino (caso do limite ±15 → ±5 por lei).

**How to apply:** ao calibrar, mudar o número e avisar; só pedir descongelar quando a regra/ideia muda. Linha registrada no CLAUDE.md. Relacionado: [[gdd-congelado]], [[feedback_nao_confirmar_miudezas]].
