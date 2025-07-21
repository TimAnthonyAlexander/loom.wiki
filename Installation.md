# Installation

## Prerequisites
- Go 1.21 or newer  
- Git

## 1 — Build Loom
```bash
git clone https://github.com/timanthonyalexander/loom
cd loom
go build -o loom .
```

## 2 — Initialise in Your Project
```bash
./loom init
```

## 3 — Configure an LLM
OpenAI example:
```bash
export OPENAI_API_KEY="sk-..."
./loom config set model "openai:gpt-4o"
```
Claude example:
```bash
export ANTHROPIC_API_KEY="..."
./loom config set model "claude:claude-3-5-sonnet-20241022"
```
Ollama (local):
```bash
ollama serve
ollama pull codellama
./loom config set model "ollama:codellama"
```

## 4 — Start Loom
```bash
./loom
```

> Next: [LLM Configuration](./llm.md)