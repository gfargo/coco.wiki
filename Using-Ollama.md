## Simple Setup

The easiest way to use Ollama out of the box with Coco is to use the `coco init` command and select "ollama" from the available options. The wizard will then display all of your installed models.


## Full Customization

If you want to go deeper than shorthand aliases of `openai` and `ollama` and tinker with the underlying model, temperature, endpoint, or other settings available in the [`OpenAILLMService`](https://github.com/gfargo/coco/blob/main/src/lib/langchain/types.ts#L74) or [`OllamaLLMService`](https://github.com/gfargo/coco/blob/main/src/lib/langchain/types.ts#L80) interfaces.

### Example of Service Object



```
{
  "defaultBranch": "main",
  "mode": "interactive",
  "service": {
    "provider": "ollama",
    "model": "qwen2.5-coder:latest",
    "endpoint": "http://localhost:11434",
    "maxConcurrent": 1,
    "tokenLimit": 2024,
    "temperature": 0.4,
    "maxParsingAttempts": 3,
    "authentication": {
      "type": "None"
    }
  }
}
```