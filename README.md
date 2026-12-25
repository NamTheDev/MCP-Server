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

### Local Files and Folders

Start the server with `bun start`. Terminal tools accept absolute paths, `~`
for the server user's home, and paths relative to the server's working
directory. They can access any location the server's OS account can access.
Keep this endpoint on loopback and outside reverse proxies.

In LM Studio, open **Program > Install > Edit mcp.json** and merge the
`assistant-terminal` entry from the example into your existing `mcpServers`.
Save the config and refresh the server. Use `fetch_local_tree` to browse,
`find_local_paths` to search by name, and `read_local_file` to view up to four
UTF-8 files of 16 KiB each. The remaining tools create directories, create or
replace text files, move or rename paths, and permanently delete paths.

Use `search_local_file_contents_for_keyword` to search for literal text across
files and `read_local_file_line_range` to verify nearby lines. Keyword search
requires ripgrep (`rg`) on the server's `PATH` and respects its ignore and
hidden-file defaults when walking a directory.

## Resources

- [Commit message format](commit_message_format.txt)

## License

Original project material is licensed under the [MIT License](LICENSE).

This repository is an MCP service rather than a browser interface.
