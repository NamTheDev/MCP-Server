# MCP-Server

## AI Disclaimer

This project is primarily vibecoded, generated and iterated with DeepSeek AI assistance. Review, test, and audit it before relying on it.

See [AI_DISCLAIMER.md](AI_DISCLAIMER.md) for the full disclosure.

## Introduction

An MCP server over HTTP that gives an AI assistant tools.

Run `bun start` and use [mcp_config_format.example](mcp_config_format.example) as
the MCP client configuration for LM Studio. In **Program > Install > Edit
mcp.json**, copy the entries you want into `mcpServers`. Agent, reminders,
knowledge, Discord, and terminal each have their own entry. Enable
`assistant-agent` for `list_skills` and `get_skill`. If you switch an existing
setup to these entries, remove its combined `assistant` entry to avoid duplicate
tools. The combined `/mcp` URL remains available for existing clients.

### Local File Reading

Start the server with `MCP_TERMINAL_ROOT=/absolute/path/to/shared-files bun start`.
Use a directory of files you intend to share and keep it writable only by
trusted users. Keep the terminal endpoint local and outside reverse proxies.

In LM Studio, open **Program > Install > Edit mcp.json** and merge the
`assistant-terminal` entry from the example into your existing `mcpServers`.
Save the config and refresh the server. Use `fetch_local_tree` to browse by
relative path, and `read_local_file` with `path` for one UTF-8 file or `paths`
for up to four files of 16 KiB each.

## Resources

- [Commit message format](commit_message_format.txt)

## License

Original project material is licensed under the [MIT License](LICENSE).

This repository is an MCP service rather than a browser interface.
