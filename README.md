# ZYP LLM Gateway

A standalone local LLM gateway with OpenAI-compatible API. Supports Ollama, vLLM, and Anthropic fallback.

## Quick Start

```bash
# Start Ollama + Gateway
docker-compose up -d

# Pull a model (first time only)
npm run docker:pull-small  # 8B model (~5GB)

# Test
curl http://localhost:3458/health
```

## Architecture

```
┌─────────────────────────────────────────────┐
│              Your Application               │
└─────────────────┬───────────────────────────┘
                  │ HTTP (OpenAI-compatible)
                  ▼
┌─────────────────────────────────────────────┐
│         LLM Gateway (Port 3458)             │
│  - Request routing & load balancing         │
│  - Optional Redis caching                   │
│  - Anthropic fallback                       │
└────────┬──────────────┬─────────────────────┘
         │              │
    ┌────▼────┐    ┌────▼────┐    ┌───────────┐
    │ Ollama  │    │  vLLM   │    │ Anthropic │
    │ :11434  │    │  :8000  │    │ (fallback)│
    └─────────┘    └─────────┘    └───────────┘
```

## Usage

### Docker Compose (Recommended)

```bash
# Basic: Ollama + Gateway
docker-compose up -d

# With vLLM (production, requires GPU)
docker-compose --profile vllm up -d

# With Redis caching
docker-compose --profile cache up -d

# Pull models
docker exec zyp-llm-ollama ollama pull llama3.3:8b-instruct
docker exec zyp-llm-ollama ollama pull llama3.3:70b-instruct
```

### API Endpoints

**Health Check**
```bash
curl http://localhost:3458/health
```

**List Models**
```bash
curl http://localhost:3458/models
```

**Chat Completion (OpenAI-compatible)**
```bash
curl -X POST http://localhost:3458/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.3:8b-instruct",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

### Node.js Client

```javascript
const { LLMClient } = require('@zyp/llm-gateway');

const llm = new LLMClient({
  gatewayUrl: 'http://localhost:3458'
});

const result = await llm.complete('Write a haiku about coding', {
  temperature: 0.7,
  format: 'text'
});
```

### Python (OpenAI SDK)

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:3458/v1",
    api_key="not-needed"
)

response = client.chat.completions.create(
    model="llama3.3:8b-instruct",
    messages=[{"role": "user", "content": "Hello!"}]
)
```

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `OLLAMA_URL` | `http://ollama:11434` | Ollama backend URL |
| `VLLM_URL` | `http://vllm:8000` | vLLM backend URL |
| `ANTHROPIC_API_KEY` | - | Optional fallback API key |
| `ENABLE_CACHING` | `false` | Enable Redis response caching |
| `REDIS_URL` | - | Redis connection URL |
| `DEFAULT_TEMPERATURE` | `0.7` | Default temperature |
| `MAX_TOKENS` | `4096` | Default max tokens |

### System Requirements

| Model | GPU VRAM | CPU RAM | Disk |
|-------|----------|---------|------|
| 8B | 16GB+ | 32GB+ | 20GB |
| 70B | 80GB+ | 140GB+ | 150GB |

## Features

- **OpenAI-compatible API** - Drop-in replacement
- **Multi-backend** - Ollama, vLLM, Anthropic fallback
- **Response caching** - Optional Redis-backed cache
- **Health checks** - Built-in monitoring
- **Rate limiting** - Concurrent request management
- **Streaming** - SSE support for long responses

## Development

```bash
# Install dependencies
npm install

# Run gateway locally
npm run dev

# Run with Docker
docker-compose up -d
```

## License

MIT
