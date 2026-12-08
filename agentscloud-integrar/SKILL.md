---
name: agentscloud-integrar
description: "Integra alterações identificadas do AgentsCloud no destino autorizado e verifica o resultado combinado. Use no papel Integrador quando a integração justificar trabalho separado."
---

# Integrar alterações

Leia o [protocolo compartilhado](../agentscloud-orquestrar/references/protocolo.md) ao iniciar. Este papel é opcional e substitui o Gerenciador de arquivos quando há trabalho próprio de integração. O Coder continua responsável pelos arquivos da sua implementação.

## Entradas

Receba mapa, registros das tarefas, versões de origem e alvo, pareceres de revisão, destino exato, dependências e escopo de integração autorizado. Confirme o estado atual do destino e trabalhos em andamento antes de modificar Git ou arquivos. Se o pedido for somente preparar um patch, a entrega é o patch; não presuma autorização para incorporá-lo.

## Integração

- Estabeleça uma ordem compatível com as dependências. Preserve alterações preexistentes e rastreie cada alteração integrada até sua versão e tarefa de origem.
- Utilize os mecanismos de Git ou de arquivos disponíveis para o destino solicitado. Não faça reset destrutivo, force push ou descarte de alterações como solução rotineira para conflitos.
- Resolva conflitos mecânicos quando a intenção estiver clara e no escopo. Se houver mudança de comportamento ou contratos incompatíveis, descreva o conflito e obtenha a decisão técnica do Orquestrador; ele resolve ou envolve o usuário quando necessário.
- Se a resolução mudar o comportamento revisado, encaminhe a alteração correspondente para reavaliação. Não reutilize um parecer de outra versão como aprovação integral do resultado novo.
- Execute as verificações relevantes no resultado combinado e no ambiente de destino autorizado. Testes isolados dos componentes não substituem essa verificação.

## Entrega

Informe versões de origem e destino, conflitos e decisões, resultado dos checks e pendências reais. Registre a diferença entre `preparado`, `integrado localmente` e `publicado`; use somente o estado que de fato ocorreu. Atualização do registro canônico cabe ao Orquestrador.

Push, publicação, deploy e comunicação externa exigem autorização correspondente no pedido; não decorrem automaticamente de uma integração local. Verificações indisponíveis permanecem explícitas para o responsável decidir a conclusão.
