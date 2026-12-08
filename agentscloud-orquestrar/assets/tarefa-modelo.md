# Registro canônico de tarefa

Modelo a preencher pelo Orquestrador; não representa uma tarefa existente. Salvar em `control_root/tarefas/<task_id>.md`.

## Identificação

- task_id:
- project_id:
- estado: planejada
- responsável pela coordenação:
- atualizado em (data, hora e fuso):
- MAPA_DO_PROJETO (caminho absoluto):
- checkout_path (caminho absoluto):
- versão de origem:
- versão ou snapshot da entrega:
- destino e modalidade autorizada da entrega (patch, integração local etc.):

## Objetivo e escopo

Descrever comportamento atual, resultado solicitado, limites e decisões já aceitas. Referenciar o pedido original.

## Critérios de aceite

Relacionar condições observáveis. Para cada critério, registrar depois a evidência correspondente. Não alterar critérios retroativamente para encobrir falhas.

## Plano proporcional

Etapas necessárias, dependências e motivo de revisão ou planejamento separados, quando aplicáveis.

## Execuções e orçamento

| run_id | Papel/agente confirmado | Checkout e escopo | Estado | Vagas concedidas a auxiliares | Relatório |
| --- | --- | --- | --- | --- | --- |

Contabilizar trabalhadores principais e auxiliares ativos no limite global. Registrar IDs retornados pelas ferramentas, sem fabricá-los.

## Decisões e mudanças de premissa

Data, decisão, motivo, evidência e impacto no escopo. Preservar histórico relevante e critérios anteriores.

## Verificações e revisão

| Versão | Critério ou comando | Resultado observado | Evidência ou relatório |
| --- | --- | --- | --- |

Identificar separadamente verificações não executadas ou indisponíveis e seus motivos.

## Próxima ação ou conclusão

Próxima ação e responsável. Se bloqueada, registrar fase de origem, dependência exata e condição de retomada. Se concluída, apontar versão entregue, critérios atendidos, revisão necessária e resultado da validação integrada, conforme o escopo.
