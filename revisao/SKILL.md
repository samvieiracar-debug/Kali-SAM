---
name: revisao
description: "Revisa código e projetos quanto a confiabilidade, desempenho, arquitetura, testabilidade e legibilidade, sem conduzir auditoria de segurança. Use para code reviews não focados em segurança ou para planejar melhorias técnicas."
---

# Revisão

Avalie o estado atual do código com foco em comportamento, custo de CPU/I/O, ciclo de vida de recursos, erros, modularidade, testabilidade e manutenção.

## Escopo

- Não reporte vulnerabilidades, autenticação, autorização, exposição de dados ou outros temas de segurança. Quando eles forem relevantes, indique que exigem uma revisão de segurança separada.
- Não modifique arquivos durante uma revisão ou planejamento, salvo pedido explícito para implementar as recomendações.
- Preserve mudanças preexistentes e não presuma que o repositório esteja limpo.

## Método

1. Mapeie os pontos de entrada, os módulos centrais, as dependências e o fluxo de dados necessário para avaliar a solicitação.
2. Valide cada observação no código e diferencie bug reproduzível, risco técnico e sugestão estilística. Não apresente hipóteses como fatos.
3. Priorize pelo impacto no usuário e pela probabilidade operacional: correção funcional e confiabilidade antes de refinamentos cosméticos.
4. Identifique trabalho redundante, I/O bloqueante ou repetitivo, concorrência mal coordenada, vazamentos de listeners/timers, crescimento não limitado de memória e renderizações desnecessárias.
5. Avalie limites de responsabilidade, dependências acopladas, nomes, duplicação, contratos de módulo e pontos de injeção que viabilizem testes.
6. Execute verificações não mutáveis proporcionais ao projeto — por exemplo, testes existentes, lint ou validação sintática — e reporte o que foi ou não executado.

## Entrega

- Cite arquivo e linha para cada achado comprovado.
- Para bugs ou melhorias de alto impacto, apresente o menor trecho corrigido que preserve a API pública; reescreva uma função completa somente se a lógica central for a causa.
- Para planejamento, entregue etapas ordenadas com objetivo, arquivos afetados, estratégia de validação e dependências entre etapas.
- Inclua somente práticas realmente observadas na seção de pontos positivos.
