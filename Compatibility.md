# Compatibility And Integration Status

PolicyAware keeps the default install lightweight and makes heavier provider, privacy, guardrail, and ML dependencies optional.

## Runtime Compatibility

| Area | Status |
| --- | --- |
| Python | Python 3.10+ |
| Operating systems | Windows, macOS, Linux expected for core package |
| Base install | `pip install policyaware` |
| Base dependencies | `pydantic`, `PyYAML`, `typer`, `rich` |
| Optional integrations | Installed only through extras such as `privacy`, `guardrails`, `providers`, `ml`, `onnx`, and `all` |

## Provider Adapter Status

| Provider Adapter | Status | Notes |
| --- | --- | --- |
| `SimulatedProvider` | Local tested | Default local provider for examples and tests. |
| `OpenAICompatibleProvider` | Structural adapter | Requires base URL, model, and credentials. |
| `AzureOpenAIProvider` | Structural adapter | Requires Azure endpoint, deployment/model name, API key, and API version. |
| `AnthropicProvider` | Structural adapter | Requires Anthropic API key and model name. |
| `BedrockProvider` | Structural adapter | Requires AWS credentials, region, model ID, and `boto3` extra. |
| `VertexAIProvider` | Structural adapter | Requires Google Cloud project, region, model, and auth setup. |
| `OllamaProvider` | Structural adapter | Requires a running Ollama endpoint and local model. |
| `VLLMProvider` | Structural adapter | Requires a running vLLM/OpenAI-compatible endpoint. |

Structural adapter means the class exists and follows the PolicyAware provider interface. Live calls depend on the user's credentials, endpoints, quotas, and model availability.

## Framework Integration Status

| Integration | Status |
| --- | --- |
| FastAPI middleware | Shim/example available |
| Flask middleware | Shim/example available |
| LangChain wrapper and callback | Available |
| LlamaIndex wrapper and callback | Available |
| MCP/tool governance | Available |
| Local scan CLI | Available |
