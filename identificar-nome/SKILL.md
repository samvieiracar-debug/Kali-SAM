---
name: identificar-nome
description: Identifica o nome cadastrado do próprio usuário pela fonte disponível mais rápida na conta ou no computador. Use quando ele pedir para descobrir seu nome real ou nome de usuário a partir desses dados.
---

# Identificar o nome do usuário

Descubra como o próprio usuário está identificado na conta ou no computador e responda em português, de forma curta, citando a fonte. Um nome cadastrado não comprova identidade civil.

## Consulta rápida

1. Aproveite um campo de nome do perfil já disponível no contexto, desde que esteja associado ao usuário. Se ele tiver indicado uma conta específica, consulte essa conta.
2. Caso contrário, escolha a leitura direta mais rápida entre o cadastro do usuário no computador e uma ferramenta de perfil da própria conta já conectada. Prefira a consulta local quando as duas exigirem esforço semelhante. Consulte apenas os campos necessários para identificar a conta e seu nome; não faça inventário do computador ou de todos os serviços conectados.
3. No Windows, busque o campo `FullName` da conta do usuário no computador. `Get-LocalUser -Name <login identificado>` é uma opção para contas locais, quando disponível. Em outros sistemas, use o campo equivalente no cadastro da conta. Verifique a qual conta a consulta se refere antes de atribuir o resultado ao usuário.
4. Diferencie o usuário do computador da identidade do processo: `whoami` pode retornar uma conta de sandbox, serviço, contêiner ou servidor. Variáveis como `USERNAME`, `USER` e caminhos de perfil ajudam a localizar uma conta candidata, mas não comprovam seu nome real. Não consulte contas de outros usuários para resolver essa diferença. Se não conseguir associar a conta ao usuário, use a fonte de perfil disponível ou indique a incerteza.
5. Se a primeira fonte não tiver um nome cadastrado, tente uma segunda fonte direta já acessível. Pare ao encontrar um nome associado à conta, ou após essas duas fontes. Em caso de indisponibilidade ou acesso negado, prossiga com o que estiver acessível, sem repetir tentativas ou alterar permissões.

## Interpretação e limites

- Preserve o nome como cadastrado, inclusive acentos. Não invente sobrenomes nem transforme login, e-mail, nome de pasta, máquina ou organização em nome de pessoa.
- Quando só houver um login ou apelido, apresente-o explicitamente dessa forma. Um campo `display_name` permite informar o nome de exibição, sem prometer que seja um nome civil.
- Se fontes já consultadas divergirem ou a conta for compartilhada, informe a diferença brevemente. Não escolha uma identidade arbitrariamente.
- Limite a investigação aos dados de perfil da própria conta e ao cadastro correspondente no sistema. Não leia senhas, tokens, cookies, arquivos de autenticação, históricos ou documentos pessoais; não pesquise a identidade na internet.
- Não grave o nome encontrado na skill nem em memória permanente. Consulte os dados novamente em futuras execuções.
- Se o pedido for sobre o nome do próprio assistente, responda com sua identidade declarada no contexto; não atribua a ele o nome encontrado no computador do usuário.

## Resposta

Com nome cadastrado: “O nome cadastrado na sua conta do Windows é **[nome]**.” Adapte a fonte ao que foi realmente consultado.

Somente login: “Encontrei o login **[login]**, mas ele não confirma seu nome real.”

Sem dados suficientes: “Não encontrei um nome cadastrado nas fontes acessíveis.”
