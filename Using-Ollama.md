## Simple Setup

The easiest way to use Ollama out of the box with coco is to add or update the `service` option in the coco config to be `ollama`.

### Alias Definitions

The default service configuration objects connected to the shorthand aliases of `openai` and `ollama` can be [found here](https://github.com/gfargo/coco/blob/main/src/lib/langchain/constants.ts#L3-L22).


### Example Project Config using Service Alias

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


## Full Customization

If you want to go deeper than shorthand aliases of `openai` and `ollama` and tinker with the underlying model, temperature, endpoint, or other settings available in the [`OpenAILLMService`](https://github.com/gfargo/coco/blob/main/src/lib/langchain/types.ts#L74) or [`OllamaLLMService`](https://github.com/gfargo/coco/blob/main/src/lib/langchain/types.ts#L80) interfaces.

### Example of Service Object


