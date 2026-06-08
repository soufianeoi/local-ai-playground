# Local AI Playground

Minimal web UI for [Ollama](https://ollama.com) — chat with local LLMs from your browser in a single HTML file.

## Usage

1. [Install Ollama](https://ollama.com/download) and pull a model:
   `ash
   ollama pull llama3.2
   `
2. Make sure Ollama is running (ollama serve or the desktop app).
3. Open index.html in your browser (no server needed).

## Features

- Model switching (Llama, Mistral, CodeLlama, Phi-3, Gemma 2)
- System prompt editor
- Temperature control (precise to chaotic)
- Streaming responses
- Dark theme

## Why Single File?

- Zero dependencies — no npm, no build, no server
- Works offline
- Easy to customize or embed
- 100% client-side, your data never leaves your machine

## Supported Models

Any model available in Ollama works. Popular choices:

| Model | Size | Best For |
|-------|------|----------|
| llama3.2 | 3B | General purpose, fast |
| llama3.1 | 8B | Complex reasoning |
| mistral | 7B | Code & analysis |
| codellama | 7B | Code generation |
| phi3 | 3.8B | Lightweight, efficient |
| gemma2 | 9B | Research tasks |

## License

MIT