# Kali SAM (skill.agent.mcp)

Repositório principal para o modo **Global** do Skillshare com escopo Git `root`. As fontes ficam na raiz e os agentes em TOML já estão prontos para copiar. O fluxo de teste usa o próprio Skillshare.

| Fonte versionada | Onde ver no app |
| --- | --- |
| `skills/<nome>/SKILL.md` | Skills |
| `agents/<nome>.md` | Agentes |
| `extras/codex-agentes-da-biblioteca/<nome>.toml` | Extras → codex-agentes-da-biblioteca |
| `extras/teste-toml-*/<nome>.toml` | Extras → três subagentes de teste |
| `config.global.example.yaml`, seção `mcp` | MCP após carregar o modelo local |

## Primeira conexão em modo Global

Em uma instalação Global nova, conecte o remoto com a CLI que acompanha o Skillshare. O comando adota a estrutura `root` e deixa a seleção de destinos para depois.

```powershell
skillshare init --global --remote https://github.com/samvieiracar-debug/Kali-SAM.git --git-root root --no-copy --no-targets --no-skill
```

No Windows, se a CLI do Desktop estiver fora do `PATH`, use o executável em `%LOCALAPPDATA%\Programs\skillshare\skillshare.exe`.

O Skillshare mantém o `config.yaml` Global de cada máquina fora do Git. Para testar os quatro Extras e ver os dois MCPs no painel, carregue uma vez o conteúdo de [config.global.example.yaml](config.global.example.yaml) no editor do arquivo Global em **Configurações → Arquivos**. Se você já tem um repositório Global com dados próprios, preserve essa configuração antes de preparar a nova origem.

Selecione **Global** no topo do Desktop e, em **Sincronização Git**, confira o remoto `Kali-SAM`, a branch `main` e o escopo `root`. A tela **Sincronizar** mostra o que o Codex receberá. Os MCPs de documentação começam sem destino selecionado e podem ser configurados sob demanda.

## Atualizações em outras máquinas

A **Sincronização Git** mostra os commits publicados na branch que cada máquina acompanha. **Baixar** atualiza a origem e também aplica a sincronização aos destinos configurados. Para testar somente a prévia, confira a lista em **Sincronizar** antes de aplicar.

O mesmo checkout pode ser aberto em modo **Projeto** para testes isolados na pasta do repositório. O arquivo `.skillshare/config.yaml` aponta para as mesmas fontes da raiz e define destinos locais.

Ao editar um agente da biblioteca, mantenha o Markdown e o TOML correspondente alinhados. Os três subagentes `teste-toml-*` são definidos diretamente em TOML.

[Configuração oficial do Skillshare](https://skillshare.runkids.cc/docs/reference/commands/init/)
