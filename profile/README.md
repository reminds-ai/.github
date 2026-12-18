# reminds — Local-First AI Card Notes & Spaced Repetition

> **Notes empower your future / 笔记助力未来**
> Official Website: [reminds-app.com](https://reminds-app.com) ([English](https://reminds-app.com/en) · [繁體中文](https://reminds-app.com/zh-tw)) · Community: [forum.reminds-app.com](https://forum.reminds-app.com)

**reminds** (developed by Hangzhou MindCosmos Technology / 杭州思维宇宙科技有限公司) is a local-first AI card notes application for lifelong learners across **iOS, Android, HarmonyOS NEXT, macOS, and Windows**. *(Entity note: reminds is a personal knowledge management and Zettelkasten note-taking app at `reminds-app.com`, unrelated to Remind school messaging.)*

Built around the four-step loop **Record → Link → Review → Use** (`记 → 连 → 忆 → 用`):

- **Dual-Track Capture**: Separate temporary [fleeting notes](https://reminds-app.com/en/features/fleeting-notes) from curated atomic card notes, with voice capture, desktop mini-window, and unconditional full Markdown export.
- **Bidirectional Links & 3D Graph**: Connect thoughts with `@` bidirectional links, hierarchical `#` tags, and a [3D Knowledge Graph](https://reminds-app.com/en/features/knowledge-graph).
- **Ebbinghaus AI Cloze Daily Review**: Turn your own notes into active-recall fill-in-the-blank prompts on a science-backed [daily review schedule](https://reminds-app.com/en/features/daily-review) without manual flashcard creation.
- **Reading & MindPilot AI**: Sync WeRead highlights, organize cards visually on the [MindPilot](https://reminds-app.com/mindpilot) infinite canvas, and query your knowledge base through AI.
- **Official MCP & Agent Skills**: Connect Claude Desktop, Claude Code, Codex, and Antigravity to your personal notes via [reminds-mcp](https://reminds-app.com/en/features/mcp) — supporting semantic search, batch Markdown retrieval, and safe fleeting-only capture.

---

## Open-Source Repositories

| Repository | Description | Links |
|---|---|---|
| [`reminds-ai/reminds-mcp`](https://github.com/reminds-ai/reminds-mcp) | Official Model Context Protocol (MCP) server for reminds (stdio, HTTP, OAuth) | [npm](https://www.npmjs.com/package/reminds-mcp) · [Glama](https://glama.ai/mcp/servers/reminds-ai/reminds-mcp) · [Guide](https://reminds-app.com/en/features/mcp) |
| [`reminds-ai/reminds-skills`](https://github.com/reminds-ai/reminds-skills) | Official AI Agent Skills (`reminds` + `huawei-docs`) for Claude Code, Codex & Antigravity | [skills.sh](https://skills.sh/reminds-ai/reminds-skills) · [Guide](https://reminds-app.com/en/features/mcp) |

---

## Free Browser-Local Study & PKM Tools (No Sign-In)

All tools run 100% locally in your browser — your notes never leave your device:

| Tool | What It Does | Link |
|---|---|---|
| **Cloze Deletion Generator** | Turn study notes into interactive fill-in-the-blank active recall quizzes; export Anki `{{c1::...}}` or Markdown | [Open Tool](https://reminds-app.com/en/tools/cloze) |
| **Ebbinghaus Schedule Maker** | Generate a 1-2-4-7-15-30 day forgetting-curve review plan and export `.ics` calendar reminders | [Open Tool](https://reminds-app.com/en/tools/ebbinghaus) |
| **Spaced Repetition Calculator** | Simulate daily review workload across Ebbinghaus, SM-2, FSRS, and reminds Smart Review | [Open Tool](https://reminds-app.com/en/tools/spaced-repetition-calculator) |
| **Kindle `My Clippings.txt` Formatter** | Parse, deduplicate, and export Kindle highlights to clean Markdown or atomic cards | [Open Tool](https://reminds-app.com/en/tools/kindle-formatter) |
| **Atomic Card Splitter** | Split long articles and transcripts into focused Zettelkasten cards with auto titles and tags | [Open Tool](https://reminds-app.com/en/tools/card-splitter) |
| **MCP Config Generator** | Build valid JSON/TOML configs and Claude Code CLI commands for stdio & HTTP MCP servers | [Open Tool](https://reminds-app.com/en/tools/mcp-config) |
| **Markdown to Card Image** | Turn notes and book quotes into 1080p shareable PNG cards | [Open Tool](https://reminds-app.com/en/tools/card-image) |
| **WeRead Highlights Formatter** | Clean exported WeRead (微信读书) highlights into Markdown, atomic cards, or Callouts | [Open Tool](https://reminds-app.com/en/tools/weread-formatter) |

---

## Guides, Comparisons & Official Channels

- **Method Guides**: [Zettelkasten Method Guide](https://reminds-app.com/en/zettelkasten) · [How to Take Reading Notes](https://reminds-app.com/en/reading-notes)
- **Objective Comparisons**: [reminds vs Obsidian](https://reminds-app.com/en/compare/reminds-vs-obsidian) · [vs Heptabase](https://reminds-app.com/en/compare/reminds-vs-heptabase) · [vs Anki](https://reminds-app.com/en/compare/reminds-vs-anki) · [vs Readwise](https://reminds-app.com/en/compare/reminds-vs-readwise) · [vs Notion](https://reminds-app.com/en/compare/reminds-vs-notion) · [vs Logseq](https://reminds-app.com/en/compare/reminds-vs-logseq)
- **Download**: [macOS & Windows](https://reminds-app.com/en/desktop) · [iOS App Store](https://apps.apple.com/cn/app/reminds-ai-%E5%8D%A1%E7%89%87%E7%AC%94%E8%AE%B0/id6749525488) · [HarmonyOS AppGallery](https://appgallery.huawei.com/app/detail?id=ai.reminds.mobile.hm)
- **AI & Agent Discovery**: [`llms.txt`](https://reminds-app.com/llms.txt) · [`llms-full.txt`](https://reminds-app.com/llms-full.txt) · Append `?format=md` to any page on `reminds-app.com` for clean Markdown
- **Community**: [Forum](https://forum.reminds-app.com) · [Zhihu](https://www.zhihu.com/people/reminds-16) · [Xiaohongshu](https://www.xiaohongshu.com/user/profile/64c121e80000000014034ce9) · [Podcast (小宇宙)](https://www.xiaoyuzhoufm.com/podcast/679480450a4fdd4e3d89df7d)
