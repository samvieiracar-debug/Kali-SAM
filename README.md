# Kali SAM (skill.agent.mcp)

Projeto para distribuir skills e subagentes ao Codex com o modo de projeto nativo do Skillshare. Validado no Windows com Skillshare Desktop `0.10.3` e CLI `0.37.1`.

| Edite aqui | O Skillshare entrega em |
| --- | --- |
| `.skillshare/skills/<nome>/SKILL.md` | `.agents/skills/<nome>/SKILL.md` |
| `.skillshare/agents/<nome>.md` | `.codex/agents/<nome>.toml` |

O manifesto `.skillshare/config.yaml` define o destino Codex. O modo `copy` usa arquivos reais no Windows. Para o agente, a extensão `codex-agents` converte o Markdown no formato nativo do Codex durante a sincronização.

A seção `mcp` começa com uma lista vazia. Quando a equipe precisar de uma integração, pode cadastrá-la pelo painel **MCP** do Skillshare e sincronizá-la sob demanda. Em configurações compartilhadas, use referências a variáveis de ambiente para credenciais.

## Abrir e sincronizar

Abra esta pasta no Skillshare Desktop. Na tela **Sync**, selecione **Skills** e **Agents**, confira a prévia e aplique. A pasta inclui a skill `resumir-mudancas` e o agente `revisor-documentacao` como exemplos para conferir o fluxo.

A conversão de agentes precisa de `node` no `PATH` do aplicativo. Execute os mesmos passos no terminal a partir da raiz do projeto.

```powershell
skillshare sync --project --dry-run
skillshare sync agents --project --dry-run
skillshare sync --project
skillshare sync agents --project
skillshare status --project
```

Use `skillshare ui --project` para abrir o mesmo painel no navegador. Se o executável tiver sido instalado pelo Desktop e o terminal não encontrar `skillshare`, no Windows você pode chamá-lo pelo caminho abaixo.

```powershell
& "$env:LOCALAPPDATA\Programs\skillshare\skillshare.exe" ui --project
```

## Compartilhar com a equipe

Versione a pasta `.skillshare/` e a configuração do projeto. Cada pessoa abre o próprio checkout no Skillshare e gera os arquivos locais do Codex. O `.gitignore` exclui esses destinos gerados. As duas amostras são locais ao projeto. Se a equipe adicionar dependências remotas, versione também o arquivo `skills.lock.json` que o Skillshare gerar.

Para criar um subagente, use `name` e `description` no início do Markdown, com um valor por linha. Escreva as instruções no corpo. A extensão usa os mesmos campos e o mesmo protocolo do [conversor oficial v0.37.1](https://github.com/runkids/skillshare/tree/v0.37.1/extensions/codex-agents). A cópia local corrige o escape de barras invertidas em caminhos Windows. A licença MIT da extensão acompanha os arquivos.

[Guia oficial de compartilhamento por projeto](https://skillshare.runkids.cc/docs/how-to/sharing/project-setup/)
