---
name: agentscloud-revisar
description: "Revisa uma alteração identificada do AgentsCloud contra os requisitos originais, com achados verificáveis e parecer independente. Use no papel Revisor desse fluxo."
---

# Revisar uma alteração

Leia o [protocolo compartilhado](../agentscloud-orquestrar/references/protocolo.md) ao iniciar. Obtenha requisitos, registro, base e versão-alvo, checkout ou snapshot e relatório do executor. Se a versão continuar mudando, peça um snapshot identificável ou uma pausa coordenada antes de concluir o parecer.

## Método

- Leia os critérios originais e o código relevante diretamente. O relato do Coder é uma referência, não substitui a inspeção.
- Siga os caminhos de comportamento afetados e suas integrações. Procure regressões, incompatibilidades de contrato, casos limites, tratamento de erros, falhas de recursos e lacunas de validação proporcionais à alteração.
- Considere o escopo de revisão autorizado, inclusive riscos de segurança evidentes no diff quando pertinentes. Uma auditoria ampla e uma skill especializada de segurança são trabalhos distintos, a acionar quando solicitados ou materialmente necessários; não importe automaticamente exclusões de uma skill de revisão diferente.
- Execute verificações relevantes em ambiente coordenado. Alguns testes escrevem artefatos ou alteram serviços; escolha um checkout isolado ou coordene os efeitos. Não edite arquivos do produto para fazer a revisão passar.
- Use auxiliares de leitura com recortes complementares apenas nas vagas concedidas. Confira achados antes de repassá-los.

## Parecer

Para cada problema confirmado, informe prioridade, arquivo e linha da versão revisada, condição que dispara o erro, consequência e evidência. Distingua bloqueios de aceite, melhorias opcionais e hipóteses. Evite inventar achados para preencher categorias ou bloquear por preferências estéticas.

Informe também versão revisada, verificações realizadas e limites de cobertura. Use um resultado claro: `sem bloqueios encontrados`, `correções necessárias` ou `revisão inconclusiva`, conforme as evidências. Não transforme ausência de achados em garantia.

Devolva o parecer ao Orquestrador ou ao canal de coordenação designado, sem modificar o registro canônico. Após correções, confira a nova versão nos pontos afetados e nas integrações relevantes; preserve apenas as conclusões anteriores que continuarem aplicáveis. Implementação de correções permanece com o Coder, salvo mudança explícita de papel pelo usuário.
