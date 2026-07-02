# Pipeline Architecture

The notebook (`readme_workflow_pipeline.ipynb`) implements a streaming generator-driven LangGraph workflow:

1. **`scrape`**: Fetches raw `README.md` content from GitHub for each repository URL yielded by the input generator.
2. **`call_llm`**: Selects a model from `MODEL_POOL` and prompts it to extract setup and usage workflows.
3. **`parse`**: Validates structured JSON output into a `WorkflowExtraction` Pydantic model.

Streaming with a Python generator keeps memory usage constant regardless of how many repositories are processed.
