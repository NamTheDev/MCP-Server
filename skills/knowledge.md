# Knowledge Skill

Tools for a slug-keyed knowledge store. Load this once before first use.

## Tools

- `store_knowledge(name, description, sections[{title, description, content}], tags?)`
- `list_knowledge(tag?, archived?)` — active entries by default, archived entries with `archived=true`
- `search_knowledge(query, archived?)` — substring search with the same archive filter
- `read_knowledge(name, section?)` — index if no section; markdown if section given
- `update_knowledge(name, description?, tags?, new_name?)`
- `add_section(name, section)`
- `update_section(name, title, description?, content?, new_title?)`
- `remove_section(name, title)`
- `archive_knowledge(name)` — hide from active lists and searches, retaining content and the entry name
- `restore_knowledge(name)` — return to active lists and searches
- `remove_knowledge(name)` — permanently delete the entry and its sections

## Examples

User: "Remember that wa marks topic and ga marks subject in Japanese."
→ store_knowledge(
    name="japanese-particles",
    description="Topic (wa) and subject (ga) markers in Japanese.",
    sections=[{
      title="overview",
      description="Wa marks topic; ga marks subject.",
      content="<user's words verbatim>"
    }],
    tags=["japanese", "grammar"]
  )

User: "What do I have on Japanese?"
→ search_knowledge(query="japanese")

User: "Show me everything."
→ list_knowledge()

User: "What's in the particles entry?"
→ read_knowledge(name="japanese-particles")            # index
→ read_knowledge(name="japanese-particles", section="overview")   # content

User: "Add a section about the 'no' particle."
→ add_section(name="japanese-particles", section={
    title="no",
    description="Possessive / modifier particle.",
    content="<verbatim>"
  })

User: "Change the overview text."
→ update_section(name="japanese-particles", title="overview", content="<new text>")

User: "Rename 'japanese-particles' to 'japanese'."
→ update_knowledge(name="japanese-particles", new_name="japanese")

User: "Forget the particles entry."
→ remove_knowledge(name="japanese-particles")

## Rules

- Names and section titles are slugified: lowercase, hyphens only. "Foo Bar" and "foo-bar" collide.
- Every section needs non-empty title, description, content. Write descriptions yourself — never ask the user.
- `content` is the user's text VERBATIM. Never invent facts or elaborate.
- Tags in `update_knowledge` REPLACE the array. Pass old ∪ new to append.
- Read archived entries by name with `read_knowledge`. Use `archived=true` to look for them when requested.
