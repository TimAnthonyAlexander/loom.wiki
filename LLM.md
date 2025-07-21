# LLM Configuration

## Supported Models
- **OpenAI:** `openai:o3`, `openai:gpt-4o`, `openai:gpt-4.1`
- **Claude:** `claude:claude-3-5-sonnet-20241022`, `claude:claude-opus-4-20250514`
- **Ollama:** `ollama:codellama`, `ollama:llama2`, …

## Select Model
```bash
./loom config set model "openai:gpt-4o"
```

## Provide API Key
```bash
export OPENAI_API_KEY="sk-..."
```
(or `ANTHROPIC_API_KEY` for Claude)

## Local Ollama
```bash
ollama serve
ollama pull codellama
./loom config set model "ollama:codellama"
```

## Advanced Config (`.loom/config.json`)
```json
{
  "model": "openai:gpt-4o",
  "api_key": "sk-***",
  "enable_shell": false,
  "max_file_size": 512000,
  "max_context_tokens": 6000,
  "auto_save_interval": "30s"
}
```