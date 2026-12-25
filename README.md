# MCP-Server

## AI Disclaimer

This project is primarily vibecoded, generated and iterated with DeepSeek AI assistance. Review, test, and audit it before relying on it.

See [AI_DISCLAIMER.md](AI_DISCLAIMER.md) for the full disclosure.

## Introduction

An MCP server over HTTP that gives an AI assistant tools.

Run `bun start` and use [mcp_config_format.example](mcp_config_format.example) as
the MCP client configuration for LM Studio. The example connects to the combined
endpoint. Use `http://127.0.0.1:3737/mcp/knowledge` for knowledge tools only.

### Local File Reading

Start the server with `MCP_TERMINAL_ROOT=/absolute/path/to/shared-files bun start`.
Use a directory of files you intend to share and keep it writable only by
trusted users. Keep the terminal endpoint local and outside reverse proxies.

In LM Studio, open **Program > Install > Edit mcp.json** and merge the
`assistant-terminal` entry from the example into your existing `mcpServers`.
Save the config and refresh the server. The terminal endpoint reads UTF-8 files
up to 16 KiB using paths relative to the configured directory.

## Resources

- [Commit message format](commit_message_format.txt)

## License

Original project material is licensed under the [MIT License](LICENSE).

This repository is an MCP service rather than a browser interface.
