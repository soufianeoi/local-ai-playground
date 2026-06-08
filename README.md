# Local AI Playground

Minimal but powerful web UI for [Ollama](https://ollama.com) — chat with local LLMs from your browser in a single HTML file. Zero dependencies, no build step, no server needed.

## Features

| Feature | Description |
|---------|-------------|
| 17+ Models | Built-in list covers Llama, Mistral, CodeLlama, Phi-3, Gemma 2, Qwen 2.5, DeepSeek, and more. Custom model input for anything else. |
| 4 Themes | Dark (default), Light, Green Terminal, Dracula |
| System Prompt Presets | 12 built-in presets (Code Expert, Tutor, Socratic Mentor, Linux Terminal, Translator, etc.) |
| Markdown Rendering | Code blocks, inline code, bold, italic, blockquotes, lists — rendered inline. |
| Conversation Persistence | Settings saved to localStorage (model, system prompt, temperature, theme). |
| Export Chat | Download conversation as Markdown file. |
| Copy Messages | Hover over any assistant message and click the copy button. |
| Streaming Responses | Real-time token-by-token streaming with token count and timing stats. |
| Temperature Slider | Precise (0) to Chaotic (2.0) with labeled stops. |
| Max Tokens | Configurable: 512 / 1024 / 2048 / 4096. |
| Stop Generation | Press Escape to abort a running generation. |
| Error Handling | Clear error messages with troubleshooting steps. |
| Mobile Sidebar | Responsive — sidebar slides in/out on mobile. |

## Usage

1. [Install Ollama](https://ollama.com/download) and pull a model:
   `ash
   ollama pull llama3.2
   `
2. Make sure Ollama is running (ollama serve or the desktop app).
3. Open index.html in your browser (no server needed). That's it.

## Screenshots

`
┌────────────────────────────────────────────┐
│  Local AI Playground         ⚙️  🗑️       │
├────────────────────────────────────────────┤
│                                            │
│  ┌──────────────────────────────────┐      │
│  │ Hi! I'm running on Ollama. How  │      │
│  │ can I help you today?           │      │
│  └──────────────────────────────────┘      │
│              ┌──────────────────────┐      │
│              │ Write a Python       │      │
│              │ function to...       │      │
│              └──────────────────────┘      │
│                                            │
├────────────────────────────────────────────┤
│  [ Type a message...        ] [Send]       │
└────────────────────────────────────────────┘
`

## Why Single File?

- **Zero dependencies** — no npm, no build, no server
- **Works offline** — once the HTML is saved, it's self-contained
- **Easy to customize** — all CSS and JS in one file
- **100% private** — your data never leaves your machine
- **Portable** — put it on a USB drive, send it to a friend

## Supported Models

Any model available in Ollama works. The dropdown includes presets for popular choices:

| Model | Params | Best For |
|-------|--------|----------|
| Llama 3.2 | 3B | Fast, general purpose |
| Llama 3.1 | 8B / 70B | Complex reasoning, instruction following |
| Mistral | 7B | Code, analysis, general |
| Mixtral | 8x7B | High-quality output (needs good hardware) |
| CodeLlama | 7B / 34B | Code generation and understanding |
| Phi-3 Mini / Medium | 3.8B / 14B | Lightweight, efficient |
| Gemma 2 | 2B / 9B | Research, instruction following |
| DeepSeek Coder | 6.7B / 33B | Code, math |
| Qwen 2.5 | 7B / 32B / 72B | Multilingual, long context |
| Nemotron Mini | 4B | Fast, instruction-tuned |
| Dolphin Mixtral | 8x7B | Uncensored, creative |
| LLaVA | 7B / 13B | Vision + language |

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| Enter | Send message |
| Ctrl+Enter | Send message (alternative) |
| Shift+Enter | New line in input |
| Escape | Stop generation |

## License

MIT