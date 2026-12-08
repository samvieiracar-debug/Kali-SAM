---
name: sv-netdashboard-context
description: Preserva as restrições de monitoramento local-first ao alterar o NetDashboard.
---

# Contexto do NetDashboard

Use ao modificar o NetDashboard. Quando existirem, leia `docs/architecture.md` e `docs/monitoring-context.md` antes de alterar o comportamento.

- Preserve o modelo local-first: o servidor deve fazer bind em `127.0.0.1`.
- Preserve a allowlist de origem do Socket.IO.
- Mantenha o schema do snapshot com as seções `host`, `security` e `traffic`.
- Expresse indisponibilidade com `unavailable` e falta de configuração com `not-configured`.
- Diferencie o tráfego do host, do roteador e dos dispositivos.
- Não adicione telemetria de roteador sem inventário confirmado.
