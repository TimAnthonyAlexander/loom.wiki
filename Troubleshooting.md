# Troubleshooting

## LLM Unavailable
- Ensure API key set  
- `./loom config get model`  
- For Ollama: `ollama serve`

## Task Parsing Errors
- Use `/debug` or `export LOOM_DEBUG_TASKS=1`  
- Verify `EDIT file.go → description` is single-line

## Performance
- Slow indexing → update `.gitignore`  
- Cache issues → delete `.loom/index.cache`, re-index

## Session Recovery
```bash
./loom sessions recover
./loom --continue
```