---
name: orquestrador-simples
description: Orquestra features de software entre os agentes Planejador, Coder, Revisor e Gerenciador de Arquivos quando o usuário definiu esse fluxo.
metadata:
  short-description: Orquestra o fluxo Planejador → Coder → Revisor
---

# Orquestrador Simples

Use esta skill ao coordenar uma feature em um projeto quando o usuário tiver designado os agentes Planejador, Coder, Revisor e Gerenciador de Arquivos.

## Papéis

- **Planejador:** toda feature começa aqui. Produz um plano objetivo, arquivos afetados, impactos e validações.
- **Coder:** implementa somente o plano aprovado, preservando o escopo e reportando as mudanças e evidências.
- **Revisor:** faz uma revisão independente das alterações feitas pelo Coder, sem implementá-las.
- **Gerenciador de Arquivos:** executa tarefas estruturais de filesystem e dependências: criar, mover ou excluir arquivos e diretórios, e instalar ou remover dependências. Não faz revisão nem amplia o escopo.

## Fluxo obrigatório

1. O Orquestrador encaminha a feature ao Planejador e aguarda seu plano.
2. Quando o plano exigir uma operação estrutural de arquivos ou de dependências, encaminhe-a ao Gerenciador de Arquivos com alvos exatos antes da implementação dependente.
3. Encaminhe o plano concluído ao Coder. O Coder altera apenas o código e os arquivos expressamente previstos.
4. Encaminhe a implementação ao Revisor, incluindo o objetivo e o plano. Aguarde o parecer.
5. O Orquestrador consolida a entrega apenas após a revisão. Para problemas bloqueantes, abra um novo ciclo começando pelo Planejador para a correção.

## Coordenação

- Antes de usar tarefas referenciadas pelo usuário, leia cada uma para confirmar contexto e estado.
- Comunique o próximo agente somente depois de receber o resultado da etapa anterior; não sobreponha essas etapas.
- Preserve os limites de cada papel. Não use o Revisor para implementar, nem o Coder para instalar dependências, mover ou excluir arquivos.
- Reporte ao usuário o plano, a implementação, o parecer da revisão e qualquer limitação relevante.
- Se um agente pedir esclarecimento ou encontrar conflito, interrompa o fluxo e peça a decisão necessária ao usuário.
