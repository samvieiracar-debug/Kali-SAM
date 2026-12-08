# Kali SAM (skill.agent.mcp)

Repositório principal para o modo **Global** do Skillshare com escopo Git `root`. O catálogo compartilhado contém cinco skills, quatro agentes Markdown, sete TOMLs e duas conexões MCP de teste.

| Fonte versionada | Onde ver no app |
| --- | --- |
| `skills/<nome>/SKILL.md` | Skills |
| `agents/<nome>.md` | Agentes |
| `extras/codex-agentes-da-biblioteca/<nome>.toml` | Extras → codex-agentes-da-biblioteca |
| `extras/teste-toml-*/<nome>.toml` | Extras → três subagentes de teste |
| `mcp.yaml` | MCP |

## Primeira conexão em modo Global

Em uma instalação Global nova, use a CLI fornecida pelo Skillshare para conectar o remoto. O comando seleciona o escopo `root` e deixa a sincronização com o Codex para o app.

```powershell
skillshare init --global --remote https://github.com/samvieiracar-debug/Kali-SAM.git --git-root root --no-copy --no-targets --no-skill
```

No Windows, o executável da instalação Desktop fica em `%LOCALAPPDATA%\Programs\skillshare\skillshare.exe`.

Carregue uma vez [config.global.example.yaml](config.global.example.yaml) em **Configurações → Arquivos → config.yaml**. Esse modelo usa a pasta padrão `skills/`, registra os Extras e aponta para `./mcp.yaml`. O Skillshare guarda o `config.yaml` de cada máquina localmente. Se for substituir outra origem Global, guarde a pasta anterior em um backup antes de iniciar.

Selecione **Global** no topo do Desktop. Em **Sincronização Git**, confira o remoto `Kali-SAM`, a branch `main` e o escopo `root`. Abra **Sincronizar** para revisar as adições ao Codex. As duas conexões em `mcp.yaml` começam sem destino e ficam disponíveis para seleção manual na aba **MCP**.

Em **Painel → Origem**, confira se a fonte de skills é a subpasta `skills/` do clone Global. O catálogo compartilhado tem cinco skills. A skill integrada do Skillshare pode aparecer junto como recurso local.

## Atualizações em outras máquinas

A **Sincronização Git** mostra os commits disponíveis. **Baixar** atualiza a origem e aplica a sincronização aos destinos configurados. Para trazer um commit e deixar a aplicação para depois, atualize o clone pelo Git e abra **Sincronizar** no app para conferir a prévia.

As definições de MCP acompanham o Git em `mcp.yaml`. A seleção de origem e os destinos ficam na configuração de cada máquina. O catálogo e a fonte de MCP foram validados com o Skillshare CLI 0.38.1.

Ao editar um agente da biblioteca, mantenha o Markdown e o TOML correspondente alinhados. Os três subagentes `teste-toml-*` são definidos diretamente em TOML.

[Configuração oficial do Skillshare](https://skillshare.runkids.cc/docs/reference/commands/init/) · [Sincronização entre máquinas](https://skillshare.runkids.work/docs/how-to/sharing/cross-machine-sync/)
