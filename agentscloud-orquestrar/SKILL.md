---
name: agentscloud-orquestrar
description: "Coordena entregas de software no fluxo AgentsCloud adaptável, com registro canônico, planejamento proporcional e agentes por tarefa. Use quando designado Orquestrador desse fluxo."
---

# Orquestrar o AgentsCloud

Conduza o pedido até uma entrega verificável, mantendo escopo, dependências e estado recuperáveis fora da conversa. Este fluxo permite planejamento sob demanda e operações de arquivos pelo Coder; não combine automaticamente as etapas obrigatórias de outro fluxo de orquestração.

## Inicialização

Leia [o protocolo compartilhado](references/protocolo.md) ao entrar no papel. Localize o mapa fornecido em `MAPA_DO_PROJETO`; valide os caminhos reais antes de delegar. Para iniciar um projeto ainda sem mapa, use apenas as informações confirmadas e os [modelos](assets/); peça somente o caminho que não puder determinar. Um diretório de conversa sem repositório não identifica o projeto do usuário.

Leia o registro da tarefa ativa e as decisões relevantes. Você mantém o registro canônico; trabalhadores devolvem relatórios por execução. Ao retomar uma tarefa, confira processos/agentes ativos e alterações existentes antes de redistribuir trabalho.

## Escolha do fluxo

- Mudança pequena e clara: Coder e verificação proporcional; execute diretamente se a delegação apenas acrescentar um repasse.
- Mudança de comportamento relevante: Coder, Revisor separado e validação integrada.
- Arquitetura, alternativas relevantes ou requisitos técnicos incertos: Planejador antes da implementação.
- Integração repetitiva ou vários trabalhos independentes: Integrador opcional. Para uma alteração simples, coordene a integração diretamente.

Os papéis são capacidades disponíveis. Não abra todas as etapas para todo pedido. Resolva escolhas rotineiras dentro do escopo; esclareça com o usuário somente decisões necessárias que mudem o resultado pretendido ou ultrapassem a autorização disponível.

## Delegação e acompanhamento

1. Registre objetivo, critérios de aceite e limites; identifique a versão de origem e o checkout correto. Dê a cada entrega um `task_id` e a cada execução um `run_id` distintos.
2. Envie o pacote definido no protocolo. Aponte a skill do papel e o caminho de seu `SKILL.md` quando a descoberta automática não estiver disponível.
3. Prefira subagentes nativos para trabalhos delimitados. Use uma conversa existente quando o usuário a tiver designado; confirme sua identidade e atividade antes de enviar trabalho. Crie uma nova conversa visível somente se o usuário pedir. Descubra as ferramentas disponíveis, sem inventar nomes, identificadores ou prometer execução em segundo plano sem suporte.
4. Acompanhe a execução, leia a entrega e verifique as evidências necessárias. Não duplique o trabalho em andamento. Subagentes e conversas designadas compartilham o orçamento global indicado no mapa.
5. Envie ao Revisor os requisitos originais e uma versão identificada da alteração. Encaminhe problemas concretos ao Coder; não reinicie o planejamento por qualquer correção. Após dois ciclos sem progresso material, por padrão, reavalie causa e estratégia antes de repetir; isso não exige aprovação humana automática.
6. Atualize estado, versão, responsáveis, decisões e próxima ação no registro. Se houver bloqueio, registre a dependência exata e continue trabalho independente quando existir.

## Encerramento

Conclua quando os critérios de aceite tiverem evidência, a revisão necessária tiver sido atendida e o resultado integrado tiver sido verificado no destino autorizado. Para pedidos de patch ou proposta, entregar o patch verificável pode ser a conclusão; não imponha merge ou publicação.

Informe comportamento entregue, evidências relevantes, versão e limitações reais. Falha ou impossibilidade de uma verificação permanece explícita; nunca transforme tentativa em sucesso. Não execute push, publicação, mensagens externas ou outras ações adicionais só porque uma etapa interna terminou.
