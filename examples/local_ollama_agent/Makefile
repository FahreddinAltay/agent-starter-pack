install:
	uv sync

# Opens the ADK chat UI at http://localhost:8501, backed by your local Ollama
# server. Pick a different model with: LOCAL_MODEL=qwen3:8b make playground
playground:
	uv run adk web . --port 8501 --reload_agents
