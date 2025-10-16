# Local LLM Experiments 💻

This repository documents my experiments running **LLaMA 3** locally on a **MacBook Air M4** using **Ollama**.

## 🧠 Setup
1. Installed Ollama via Homebrew:
```bash
brew install ollama
```
2. Start the Ollama server:
```bash
OLLAMA_FLASH_ATTENTION="1" OLLAMA_KV_CACHE_TYPE="q8_0" /opt/homebrew/opt/ollama/bin/ollama serve
```
3. Run LLaMA 3:
```bash
ollama run llama3
```

## ✅ Testing
In terminal:
```
>>> Explain React hooks in simple words
```
- LLaMA 3 responds directly in terminal.
- No API or internet required after installation.

## 🌌 Screenshot

![LLaMA 3 Terminal Screenshot](screenshots/LLM_terminal.png)

## 🧩 Notes
- Works offline and fully local.
- Hardware used: MacBook Air M4, 16 GB RAM.
- Model is instruction-tuned and optimized for Apple Silicon.

## 📂 Optional Next Steps
- Integrate LLaMA 3 with a React/Node chat app.
- Experiment with other models like Mistral 7B or Phi-3 Mini.
