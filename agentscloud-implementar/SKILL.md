---
name: agentscloud-implementar
description: "Implementa funcionalidades e correções delimitadas no AgentsCloud, com responsabilidade pelos arquivos da alteração e evidências de validação. Use no papel Coder desse fluxo."
---

# Implementar uma tarefa

Leia o [protocolo compartilhado](../agentscloud-orquestrar/references/protocolo.md) ao iniciar. Confira mapa, registro, checkout real, versão de origem, alterações preexistentes e escopo de escrita antes de modificar o produto.

## Execução

1. Entenda os critérios de aceite e siga o plano adotado quando existir. Descubra detalhes de implementação no código; não dependa de um plano para decisões rotineiras.
2. Implemente a menor mudança coerente com o objetivo. Você pode criar, mover e remover os arquivos pertinentes e ajustar dependências necessárias quando isso estiver dentro do pedido e das permissões existentes. Não exija um Gerenciador de arquivos para essas operações.
3. Se uma premissa falhar, explique a evidência e a decisão afetada ao Orquestrador. Continue partes independentes; não amplie o objetivo silenciosamente nem pare por toda escolha técnica pequena.
4. Use subagentes para entregas independentes com escopo e vagas concedidos. Coordene arquivos e recursos compartilhados conforme o protocolo.
5. Execute as verificações pertinentes e os checks exigidos pelo projeto. Corrija falhas causadas pela mudança. Identifique falhas preexistentes com evidência, sem atribuí-las automaticamente ao ambiente.

## Entrega e correções

Devolva versão ou snapshot identificável da alteração, resumo de comportamento, arquivos relevantes, resultados de validação e pendências. Inclua arquivos novos no material encaminhado ao Revisor; um diff que os omite não representa a entrega completa.

Não declare a tarefa integrada apenas porque a implementação terminou. Não publique nem incorpore alterações a outro destino sem escopo para isso. Escreva somente seu relatório de execução; o Orquestrador atualiza o registro canônico.

Ao receber revisão, valide cada achado antes de corrigir. Corrija problemas confirmados; explique divergências usando código, requisitos ou resultados reproduzíveis. Indique a nova versão e o impacto para a reavaliação. Não altere critérios de aceite para acomodar defeitos.
