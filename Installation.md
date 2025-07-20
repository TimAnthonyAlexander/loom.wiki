Prerequisites
	•	Go (>=1.21 recommended)
	•	Git

1. Build Loom

git clone https://github.com/timanthonyalexander/loom
cd loom
go build -o loom .

2. Initialize Loom in Your Project

./loom init

3. Configure LLM API Key
	•	OpenAI:
export OPENAI_API_KEY="your-openai-key"
	•	Claude:
export ANTHROPIC_API_KEY="your-anthropic-key"
	•	Ollama:
ollama serve
(then pull a model, e.g. ollama pull codellama)

⸻

4. Start Loom

./loom
