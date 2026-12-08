---
name: sv-router-telemetry
description: Orienta integrações de telemetria de roteador com segurança e autorização explícitas.
---

# Telemetria de Roteador

Use ao criar ou alterar adaptadores de telemetria de roteador.

- Exija modelo, firmware, capacidade e autorização antes de criar um adaptador.
- Priorize SNMPv3 somente leitura com `authPriv`.
- Trate NetFlow/IPFIX como opcional e sensível; não faça varredura ativa.
- Nunca exponha segredos em código, logs, front-end ou Git.
- Exija testes com adaptadores falsos antes de tocar em hardware real.
