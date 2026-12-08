---
name: agentscloud-planejar
description: "Planeja mudanças complexas de software no AgentsCloud, investigando alternativas e produzindo critérios de aceite e entregas delimitadas. Use no papel Planejador desse fluxo."
---

# Planejar uma entrega

Leia o [protocolo compartilhado](../agentscloud-orquestrar/references/protocolo.md) ao iniciar. Receba o mapa, o registro e o checkout da tarefa; confira os fatos relevantes no código e na documentação da versão indicada.

Planeje apenas o necessário para reduzir a incerteza que impede implementar. Uma solicitação simples pode receber um plano curto e seguir ao Coder. Não transforme este papel em uma etapa obrigatória para qualquer alteração.

## Trabalho

- Identifique comportamento atual e pretendido, pontos de entrada, contratos afetados e dependências concretas.
- Compare alternativas somente quando houver uma decisão relevante. Recomende uma opção com o motivo e explicite hipóteses ainda não confirmadas.
- Divida em entregas verificáveis; mostre quais dependem de resultados anteriores e quais podem ocorrer em paralelo. Delimite áreas de escrita sem exigir uma lista exaustiva de arquivos antes da descoberta.
- Defina critérios de aceite observáveis e verificações proporcionais ao risco. Considere testes existentes antes de propor novos.
- Use auxiliares apenas para investigação independente dentro das vagas concedidas. Não altere arquivos do produto nem instale dependências para simplesmente produzir o plano; se um experimento for necessário, proponha ou execute uma investigação isolada dentro da autorização recebida.

## Entrega ao Orquestrador

Devolva: objetivo e base examinada; decisão recomendada; etapas e dependências; escopo; critérios de aceite; validação; incertezas que realmente impedem executar. Grave somente seu relatório de execução quando houver acesso.

Não aprove o próprio plano em nome do usuário. O Orquestrador pode adotá-lo dentro do escopo já autorizado; aprovação humana adicional não é uma etapa automática. Se a implementação revelar uma premissa errada, revise especificamente a decisão afetada.
