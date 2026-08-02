# 🧩 Hermes Plugins by 882cherry

A collection of [Hermes Agent](https://github.com/NousResearch/hermes-agent)
plugins. Each plugin lives in its own repository; this repo is the index.

## Plugins

| Plugin | Description | Install |
|---|---|---|
| [hermes-go-quota](https://github.com/882cherry/hermes-go-quota) | Append OpenCode Go quota (5h rolling / weekly / monthly) to every final reply when the active provider is opencode-go. Zero core changes. | `git clone https://github.com/882cherry/hermes-go-quota ~/.hermes/plugins/opencode-go-quota` |
| [hermes-pi-bridge](https://github.com/882cherry/hermes-pi-bridge) | Control pi-agent (pi-coding-agent) from Hermes as a sub-agent: create/resume sessions, send tasks, stream output, permission passthrough. | `git clone https://github.com/882cherry/hermes-pi-bridge ~/.hermes/plugins/pi_agent_bridge` |

## Install any plugin

```bash
# 1. Clone into Hermes' user plugin directory
git clone <repo-url> ~/.hermes/plugins/<plugin-dir-name>

# 2. Enable it
hermes plugins enable <plugin-name>

# 3. Restart the gateway (or start a new CLI session)
hermes gateway restart
```

> The plugin **directory name** inside `~/.hermes/plugins/` is the plugin key
> (e.g. `opencode-go-quota`, `pi_agent_bridge`) — keep it as shown in the table,
> even though the GitHub repo name may differ.

## Requirements

- [Hermes Agent](https://github.com/NousResearch/hermes-agent) installed
- Each plugin may have its own configuration — see the individual READMEs.

## Topics

All plugins are tagged with `hermes-plugin` on GitHub — browse them via
<https://github.com/topics/hermes-plugin>.
