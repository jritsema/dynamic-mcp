# Dynamic MCP Skill

This skill teaches an agent how to leverage a registry of MCP server tools without the overhead of having to pre-start servers and pre-load all tool descriptions into model context. It can also be used with MCP "code mode" where an AI agent can write programs that stitch together local MCP tool calls.

## Usage

The skill requires these two CLIs:

- [mcp-cli](https://github.com/jritsema/mcp-cli)

- [mcp tools](https://github.com/f/mcptools)

`mcp-cli` requires that you configure your MCP servers in an [mcp-cli compose.yml](https://github.com/jritsema/mcp-cli?tab=readme-ov-file#how) file.

You can put the config file in [multiple locations](https://github.com/jritsema/mcp-cli?tab=readme-ov-file#usage), however, by default it lives in `~/.config/mcp/mcp-compose.yml`.

I think there are a number of advantages of using this format:

1. The Docker Compose YAML format is easier to read and write than JSON. For example, it supports comments and descriptions.

1. You can externalize your senstive secret data (like API keys) into separate files or environment variables.

1. It supports labels for grouping/filtering your servers.

## Install

### Most Skills-Compatible Agents

You can use the https://skills.sh CLI tool to install it into a variety of agentic tools.

```sh
npx skills add jritsema/dynamic-mcp
```

### Kiro CLI

For Kiro CLI, you also need an `agent.json`.

Copy the agent file:

```sh
sed "s|\$HOME|$HOME|g" kiro-agent.json > $HOME/.kiro/agents/dynamic-mcp.json
```

Now run it:

```sh
kiro-cli chat --agent dynamic-mcp -a "list your mcp servers"
```

### Kiro IDE

Install it as a Kiro Power.

Go to the Kiro Powers tab and click install. Use the following URL:

```
https://github.com/jritsema/dynamic-mcp/tree/main/power
```

### Git

Do it the old fashioned way: clone the repo and copy the instructions wherever you want:

```sh
TEMP_DIR=$(mktemp -d)
git clone https://github.com/jritsema/dynamic-mcp.git "$TEMP_DIR"
cp "$TEMP_DIR/skill/SKILL.md" $HOME/.agents/skills/dynamic-mcp/
```
