# LLMariner API Documentation

> **Comprehensive API Reference for LLMariner Platform**  
> Version: v1  
> Last Updated: December 4, 2025

---

## Table of Contents

1. [Overview](#overview)
2. [Authentication](#authentication)
3. [Rate Limiting](#rate-limiting)
4. [Error Handling](#error-handling)
5. [Inference Manager APIs](#inference-manager-apis)
   - [Chat Completions](#1-chat-completions)
   - [Embeddings](#2-embeddings)
   - [Audio Transcriptions](#3-audio-transcriptions)
   - [Legacy Completions](#4-legacy-completions)
6. [Model Manager APIs](#model-manager-apis)
   - [List Models](#1-list-models)
   - [Get Model](#2-get-model)
   - [Create Model](#3-create-model)
   - [Update Model](#4-update-model)
   - [Delete Model](#5-delete-model)
7. [File Manager APIs](#file-manager-apis)
   - [Upload File](#1-upload-file)
   - [List Files](#2-list-files)
   - [Get File](#3-get-file)
   - [Delete File](#4-delete-file)
   - [Download File Content](#5-download-file-content)
8. [Job Manager APIs](#job-manager-apis)
   - [Fine-tuning Jobs](#fine-tuning-jobs)
   - [Batch Jobs](#batch-jobs)
9. [User Manager APIs](#user-manager-apis)
   - [API Key Management](#api-key-management)
   - [User Management](#user-management)
10. [API Usage APIs](#api-usage-apis)
11. [Code Examples](#code-examples)

---

## Overview

LLMariner provides OpenAI-compatible RESTful APIs for managing generative AI workloads. All APIs follow the OpenAI API specification and are accessible via HTTP/REST with JSON payloads.

**Base URL Format:**
```
https://<your-domain>/v1
```

**API Specification:**
- Protocol: HTTP/1.1, HTTP/2
- Content-Type: `application/json` (except file uploads)
- Response Format: JSON
- Streaming: Server-Sent Events (SSE)

---

## Authentication

All API requests require authentication using Bearer tokens in the Authorization header.

### Authentication Header

```http
Authorization: Bearer <your-api-key>
```

### Request Example

```bash
curl -X POST https://api.yourdomain.com/v1/chat/completions \
  -H "Authorization: Bearer sk-your-api-key-here" \
  -H "Content-Type: application/json" \
  -d '{...}'
```

### Security

- ✅ All requests must use HTTPS in production
- ✅ API keys are validated using JWT token verification
- ✅ Keys can be excluded from rate limiting (privileged access)
- ✅ Multiple API keys per account supported
- ✅ API keys can be revoked at any time

---

## Rate Limiting

LLMariner implements per-API-key rate limiting to ensure fair usage.

### Rate Limit Headers

Every response includes rate limit information:

```http
X-RateLimit-Limit-Requests: 3500
X-RateLimit-Remaining-Requests: 3499
X-RateLimit-Reset-Requests: 1h23m45s
X-RateLimit-RetryAfter: 45s  # Only when rate limited
```

### Rate Limit Response (429)

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json

{
  "error": {
    "message": "Rate limit exceeded. Please retry after 45 seconds.",
    "type": "rate_limit_error",
    "code": "rate_limit_exceeded"
  }
}
```

### Configuration

- **Requests Per Minute (RPM)**: Configurable per deployment
- **Storage**: Redis or in-memory
- **Exclusion**: API keys can bypass rate limits

---

## Error Handling

All errors follow a consistent format with appropriate HTTP status codes.

### HTTP Status Codes

| Code | Description |
|------|-------------|
| `200` | Success |
| `400` | Bad Request - Invalid parameters |
| `401` | Unauthorized - Missing or invalid API key |
| `403` | Forbidden - Insufficient permissions |
| `404` | Not Found - Resource does not exist |
| `413` | Payload Too Large - Request exceeds size limits |
| `422` | Unprocessable Entity - Validation errors |
| `429` | Too Many Requests - Rate limit exceeded |
| `500` | Internal Server Error |
| `502` | Bad Gateway - Upstream service error |
| `503` | Service Unavailable |
| `504` | Gateway Timeout |

### Error Response Format

```json
{
  "error": {
    "message": "Human-readable error description",
    "type": "error_category",
    "code": "specific_error_code",
    "param": "problematic_parameter"
  }
}
```

### Error Types

- `invalid_request_error` - Bad request format/parameters
- `authentication_error` - Authentication issues
- `rate_limit_error` - Rate limits exceeded
- `api_error` - Server-side errors
- `timeout_error` - Request timeout
- `context_length_exceeded` - Prompt too long

### Example Error Responses

**Invalid Parameter:**
```json
{
  "error": {
    "message": "Invalid value for 'temperature': must be between 0 and 2",
    "type": "invalid_request_error",
    "code": "invalid_parameter_value",
    "param": "temperature"
  }
}
```

**Context Length Exceeded:**
```json
{
  "error": {
    "message": "This model's maximum context length is 4096 tokens. Your messages resulted in 5234 tokens.",
    "type": "invalid_request_error",
    "code": "context_length_exceeded",
    "param": "messages"
  }
}
```

**Model Not Found:**
```json
{
  "error": {
    "message": "The model 'invalid-model-name' does not exist",
    "type": "invalid_request_error",
    "code": "model_not_found",
    "param": "model"
  }
}
```

---

## Inference Manager APIs

### 1. Chat Completions

Create conversational AI responses using chat models.

#### Endpoint

```http
POST /v1/chat/completions
```

#### Request Headers

```http
Authorization: Bearer <api-key>
Content-Type: application/json
```

#### Request Schema

```typescript
interface ChatCompletionRequest {
  // Required
  model: string;                    // Model ID to use
  messages: ChatMessage[];          // Array of messages
  
  // Optional - Sampling Parameters
  temperature?: number;             // 0.0 to 2.0 (default: 1.0)
  top_p?: number;                  // 0.0 to 1.0 (default: 1.0)
  max_tokens?: number;             // Deprecated, use max_completion_tokens
  max_completion_tokens?: number;  // Maximum tokens to generate
  n?: number;                      // Number of completions (default: 1)
  
  // Optional - Control Parameters
  stop?: string | string[];        // Stop sequences
  stream?: boolean;                // Enable streaming (default: false)
  stream_options?: {
    include_usage: boolean;        // Include usage in stream
  };
  
  // Optional - Frequency Control
  frequency_penalty?: number;      // -2.0 to 2.0 (default: 0)
  presence_penalty?: number;       // -2.0 to 2.0 (default: 0)
  logit_bias?: { [token: string]: number };  // Token bias
  
  // Optional - Output Control
  logprobs?: boolean;              // Return log probabilities
  top_logprobs?: number;           // Number of top logprobs (0-5)
  
  // Optional - Response Format
  response_format?: {
    type: "text" | "json_object" | "json_schema";
    json_schema?: {
      name: string;
      description?: string;
      schema: object;              // JSON Schema object
      strict?: boolean;
    };
  };
  
  // Optional - Function Calling
  tools?: Tool[];
  tool_choice?: "auto" | "required" | "none" | ToolChoice;
  
  // Optional - Other
  seed?: number;                   // Random seed for determinism
  user?: string;                   // User identifier
}

interface ChatMessage {
  role: "system" | "user" | "assistant" | "tool";
  content: string | ContentPart[];
  name?: string;                   // Optional name
  tool_calls?: ToolCall[];         // For assistant messages
  tool_call_id?: string;           // For tool messages
}

interface ContentPart {
  type: "text" | "image_url" | "input_audio" | "audio_url";
  text?: string;
  image_url?: {
    url: string;
    detail?: "auto" | "low" | "high";
  };
  input_audio?: {
    data: string;                  // Base64 encoded audio
    format: string;                // Audio format
  };
  audio_url?: {
    url: string;
  };
}

interface Tool {
  type: "function";
  function: {
    name: string;
    description?: string;
    parameters: object;            // JSON Schema
  };
}

interface ToolChoice {
  type: "function";
  function: {
    name: string;
  };
}
```

#### Request Example (Non-Streaming)

```json
{
  "model": "gpt-3.5-turbo",
  "messages": [
    {
      "role": "system",
      "content": "You are a helpful assistant that answers questions about coding."
    },
    {
      "role": "user",
      "content": "How do I create a REST API in Python?"
    }
  ],
  "temperature": 0.7,
  "max_completion_tokens": 500,
  "top_p": 0.9,
  "frequency_penalty": 0.0,
  "presence_penalty": 0.0,
  "stream": false
}
```

#### Request Example (Streaming)

```json
{
  "model": "gpt-4",
  "messages": [
    {
      "role": "user",
      "content": "Write a haiku about programming"
    }
  ],
  "stream": true,
  "stream_options": {
    "include_usage": true
  }
}
```

#### Request Example (Function Calling)

```json
{
  "model": "gpt-4",
  "messages": [
    {
      "role": "user",
      "content": "What's the weather in San Francisco?"
    }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get the current weather in a location",
        "parameters": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "The city and state, e.g., San Francisco, CA"
            },
            "unit": {
              "type": "string",
              "enum": ["celsius", "fahrenheit"]
            }
          },
          "required": ["location"]
        }
      }
    }
  ],
  "tool_choice": "auto"
}
```

#### Response Schema (Non-Streaming)

```typescript
interface ChatCompletionResponse {
  id: string;                      // Unique completion ID
  object: "chat.completion";
  created: number;                 // Unix timestamp
  model: string;                   // Model used
  choices: Choice[];
  usage: {
    prompt_tokens: number;
    completion_tokens: number;
    total_tokens: number;
  };
  system_fingerprint?: string;
}

interface Choice {
  index: number;
  message: {
    role: "assistant";
    content: string | null;
    tool_calls?: ToolCall[];
  };
  finish_reason: "stop" | "length" | "content_filter" | "tool_calls" | "function_call";
  logprobs?: {
    content: LogprobContent[];
  };
}

interface ToolCall {
  id: string;
  type: "function";
  function: {
    name: string;
    arguments: string;             // JSON string
  };
}

interface LogprobContent {
  token: string;
  logprob: number;
  bytes: number[];
  top_logprobs: Array<{
    token: string;
    logprob: number;
    bytes: number[];
  }>;
}
```

#### Response Example (Non-Streaming)

```json
{
  "id": "chatcmpl-8nGg7yP3X4lZ2mKvQ5xRbC1wDpNhE",
  "object": "chat.completion",
  "created": 1701234567,
  "model": "gpt-3.5-turbo-0613",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "To create a REST API in Python, you can use Flask or FastAPI. Here's a simple example using Flask:\n\n```python\nfrom flask import Flask, jsonify\n\napp = Flask(__name__)\n\n@app.route('/api/hello', methods=['GET'])\ndef hello():\n    return jsonify({'message': 'Hello, World!'})\n\nif __name__ == '__main__':\n    app.run(debug=True)\n```\n\nThis creates a basic GET endpoint that returns JSON."
      },
      "finish_reason": "stop",
      "logprobs": null
    }
  ],
  "usage": {
    "prompt_tokens": 28,
    "completion_tokens": 95,
    "total_tokens": 123
  }
}
```

#### Response Schema (Streaming)

```typescript
interface ChatCompletionChunk {
  id: string;
  object: "chat.completion.chunk";
  created: number;
  model: string;
  choices: ChunkChoice[];
  usage?: {
    prompt_tokens: number;
    completion_tokens: number;
    total_tokens: number;
  };
}

interface ChunkChoice {
  index: number;
  delta: {
    role?: "assistant";
    content?: string;
    tool_calls?: ToolCall[];
  };
  finish_reason: "stop" | "length" | "content_filter" | "tool_calls" | null;
  logprobs?: {
    content: LogprobContent[];
  };
}
```

#### Response Example (Streaming)

```
data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1701234567,"model":"gpt-3.5-turbo","choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]}

data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1701234567,"model":"gpt-3.5-turbo","choices":[{"index":0,"delta":{"content":"To"},"finish_reason":null}]}

data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1701234567,"model":"gpt-3.5-turbo","choices":[{"index":0,"delta":{"content":" create"},"finish_reason":null}]}

data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1701234567,"model":"gpt-3.5-turbo","choices":[{"index":0,"delta":{"content":" a"},"finish_reason":null}]}

data: {"id":"chatcmpl-123","object":"chat.completion.chunk","created":1701234567,"model":"gpt-3.5-turbo","choices":[{"index":0,"delta":{},"finish_reason":"stop"}],"usage":{"prompt_tokens":28,"completion_tokens":95,"total_tokens":123}}

data: [DONE]
```

#### cURL Example

```bash
curl -X POST https://api.yourdomain.com/v1/chat/completions \
  -H "Authorization: Bearer sk-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-3.5-turbo",
    "messages": [
      {"role": "user", "content": "Hello!"}
    ],
    "temperature": 0.7,
    "max_completion_tokens": 150
  }'
```

#### Python Example

```python
import requests

url = "https://api.yourdomain.com/v1/chat/completions"
headers = {
    "Authorization": "Bearer sk-your-api-key",
    "Content-Type": "application/json"
}
payload = {
    "model": "gpt-3.5-turbo",
    "messages": [
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "What is machine learning?"}
    ],
    "temperature": 0.7,
    "max_completion_tokens": 200
}

response = requests.post(url, headers=headers, json=payload)
print(response.json())
```

#### Python Streaming Example

```python
import requests
import json

url = "https://api.yourdomain.com/v1/chat/completions"
headers = {
    "Authorization": "Bearer sk-your-api-key",
    "Content-Type": "application/json"
}
payload = {
    "model": "gpt-3.5-turbo",
    "messages": [{"role": "user", "content": "Count to 10"}],
    "stream": True,
    "stream_options": {"include_usage": True}
}

response = requests.post(url, headers=headers, json=payload, stream=True)

for line in response.iter_lines():
    if line:
        line_str = line.decode('utf-8')
        if line_str.startswith('data: '):
            data_str = line_str[6:]
            if data_str == '[DONE]':
                break
            data = json.loads(data_str)
            if data['choices'][0]['delta'].get('content'):
                print(data['choices'][0]['delta']['content'], end='', flush=True)
```

---

### 2. Embeddings

Generate vector embeddings for text inputs.

#### Endpoint

```http
POST /v1/embeddings
```

#### Request Schema

```typescript
interface EmbeddingRequest {
  // Required
  model: string;                   // Model ID
  input: string | string[] | number[] | number[][];  // Text or tokens
  
  // Optional
  encoding_format?: "float" | "base64";  // Default: "float"
  dimensions?: number;             // Output dimensions (model-specific)
  user?: string;                   // User identifier
}
```

#### Request Example

```json
{
  "model": "text-embedding-ada-002",
  "input": "The quick brown fox jumps over the lazy dog",
  "encoding_format": "float"
}
```

#### Request Example (Multiple Inputs)

```json
{
  "model": "text-embedding-ada-002",
  "input": [
    "First sentence to embed",
    "Second sentence to embed",
    "Third sentence to embed"
  ]
}
```

#### Response Schema

```typescript
interface EmbeddingResponse {
  object: "list";
  data: Embedding[];
  model: string;
  usage: {
    prompt_tokens: number;
    total_tokens: number;
  };
}

interface Embedding {
  object: "embedding";
  embedding: number[];             // Vector of floats
  index: number;                   // Position in input array
}
```

#### Response Example

```json
{
  "object": "list",
  "data": [
    {
      "object": "embedding",
      "embedding": [
        0.0023064255,
        -0.009327292,
        0.015797347,
        -0.0077629485,
        // ... (1536 dimensions total for ada-002)
      ],
      "index": 0
    }
  ],
  "model": "text-embedding-ada-002",
  "usage": {
    "prompt_tokens": 8,
    "total_tokens": 8
  }
}
```

#### cURL Example

```bash
curl -X POST https://api.yourdomain.com/v1/embeddings \
  -H "Authorization: Bearer sk-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "text-embedding-ada-002",
    "input": "Your text here"
  }'
```

#### Python Example

```python
import requests

url = "https://api.yourdomain.com/v1/embeddings"
headers = {
    "Authorization": "Bearer sk-your-api-key",
    "Content-Type": "application/json"
}
payload = {
    "model": "text-embedding-ada-002",
    "input": "The quick brown fox jumps over the lazy dog"
}

response = requests.post(url, headers=headers, json=payload)
embedding = response.json()['data'][0]['embedding']
print(f"Embedding dimension: {len(embedding)}")
```

---

### 3. Audio Transcriptions

Transcribe audio files to text.

#### Endpoint

```http
POST /v1/audio/transcriptions
```

#### Request Headers

```http
Authorization: Bearer <api-key>
Content-Type: multipart/form-data
```

#### Request Schema (Form Data)

```typescript
interface TranscriptionRequest {
  // Required
  file: File;                      // Audio file
  model: string;                   // Model ID (e.g., "whisper-1")
  
  // Optional
  language?: string;               // ISO-639-1 code (e.g., "en", "es")
  prompt?: string;                 // Guide text for model
  response_format?: "json" | "text" | "srt" | "verbose_json" | "vtt";
  temperature?: number;            // 0.0 to 1.0
}
```

#### Supported Audio Formats

- mp3
- mp4
- mpeg
- mpga
- m4a
- wav
- webm

#### Request Example (cURL)

```bash
curl -X POST https://api.yourdomain.com/v1/audio/transcriptions \
  -H "Authorization: Bearer sk-your-api-key" \
  -F file=@audio.mp3 \
  -F model=whisper-1 \
  -F language=en \
  -F response_format=json
```

#### Response Schema

```typescript
// For response_format="json" (default)
interface TranscriptionResponse {
  text: string;
}

// For response_format="verbose_json"
interface VerboseTranscriptionResponse {
  task: "transcribe";
  language: string;
  duration: number;
  text: string;
  segments: Segment[];
}

interface Segment {
  id: number;
  seek: number;
  start: number;
  end: number;
  text: string;
  tokens: number[];
  temperature: number;
  avg_logprob: number;
  compression_ratio: number;
  no_speech_prob: number;
}
```

#### Response Example (JSON)

```json
{
  "text": "Hello, this is a test audio transcription."
}
```

#### Response Example (Verbose JSON)

```json
{
  "task": "transcribe",
  "language": "english",
  "duration": 8.5,
  "text": "Hello, this is a test audio transcription.",
  "segments": [
    {
      "id": 0,
      "seek": 0,
      "start": 0.0,
      "end": 4.0,
      "text": " Hello, this is a test",
      "tokens": [50364, 2425, 11, 341, 307, 257, 1500],
      "temperature": 0.0,
      "avg_logprob": -0.3,
      "compression_ratio": 1.2,
      "no_speech_prob": 0.01
    }
  ]
}
```

#### Python Example

```python
import requests

url = "https://api.yourdomain.com/v1/audio/transcriptions"
headers = {
    "Authorization": "Bearer sk-your-api-key"
}

with open("audio.mp3", "rb") as audio_file:
    files = {
        "file": audio_file,
        "model": (None, "whisper-1"),
        "language": (None, "en"),
        "response_format": (None, "json")
    }
    response = requests.post(url, headers=headers, files=files)
    print(response.json())
```

---

### 4. Legacy Completions

Legacy text completion endpoint (deprecated in favor of chat completions).

#### Endpoint

```http
POST /v1/completions
```

#### Request Schema

```typescript
interface CompletionRequest {
  // Required
  model: string;
  prompt: string | string[];
  
  // Optional
  best_of?: number;
  echo?: boolean;
  frequency_penalty?: number;
  logit_bias?: { [token: string]: number };
  logprobs?: number;
  max_tokens?: number;
  n?: number;
  presence_penalty?: number;
  seed?: number;
  stop?: string | string[];
  stream?: boolean;
  stream_options?: {
    include_usage: boolean;
  };
  suffix?: string;
  temperature?: number;
  top_p?: number;
  user?: string;
}
```

#### Request Example

```json
{
  "model": "gpt-3.5-turbo-instruct",
  "prompt": "Say this is a test",
  "max_tokens": 7,
  "temperature": 0
}
```

#### Response Schema

```typescript
interface CompletionResponse {
  id: string;
  object: "text_completion";
  created: number;
  model: string;
  choices: CompletionChoice[];
  usage: {
    prompt_tokens: number;
    completion_tokens: number;
    total_tokens: number;
  };
}

interface CompletionChoice {
  text: string;
  index: number;
  logprobs: {
    text_offset: number[];
    token_logprobs: number[];
    tokens: string[];
    top_logprobs: object[];
  } | null;
  finish_reason: "stop" | "length";
}
```

#### Response Example

```json
{
  "id": "cmpl-uqkvlQyYK7bGYrRHQ0eXlWi7",
  "object": "text_completion",
  "created": 1701234567,
  "model": "gpt-3.5-turbo-instruct",
  "choices": [
    {
      "text": "\n\nThis is indeed a test",
      "index": 0,
      "logprobs": null,
      "finish_reason": "length"
    }
  ],
  "usage": {
    "prompt_tokens": 5,
    "completion_tokens": 7,
    "total_tokens": 12
  }
}
```

---

## Model Manager APIs

### 1. List Models

Retrieve a list of available models.

#### Endpoint

```http
GET /v1/models
```

#### Request Parameters

None

#### Response Schema

```typescript
interface ListModelsResponse {
  object: "list";
  data: Model[];
}

interface Model {
  id: string;                      // Model identifier
  object: "model";
  created: number;                 // Unix timestamp
  owned_by: string;                // Organization name
}
```

#### Response Example

```json
{
  "object": "list",
  "data": [
    {
      "id": "gpt-4",
      "object": "model",
      "created": 1687882411,
      "owned_by": "openai"
    },
    {
      "id": "gpt-3.5-turbo",
      "object": "model",
      "created": 1677610602,
      "owned_by": "openai"
    },
    {
      "id": "text-embedding-ada-002",
      "object": "model",
      "created": 1671217299,
      "owned_by": "openai-internal"
    }
  ]
}
```

#### cURL Example

```bash
curl -X GET https://api.yourdomain.com/v1/models \
  -H "Authorization: Bearer sk-your-api-key"
```

---

### 2. Get Model

Retrieve information about a specific model.

#### Endpoint

```http
GET /v1/models/{model_id}
```

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `model_id` | string | The model identifier |

#### Response Schema

```typescript
interface Model {
  id: string;
  object: "model";
  created: number;
  owned_by: string;
}
```

#### Response Example

```json
{
  "id": "gpt-3.5-turbo",
  "object": "model",
  "created": 1677610602,
  "owned_by": "openai"
}
```

#### cURL Example

```bash
curl -X GET https://api.yourdomain.com/v1/models/gpt-3.5-turbo \
  -H "Authorization: Bearer sk-your-api-key"
```

---

### 3. Create Model

Register a new model in the system.

#### Endpoint

```http
POST /v1/models
```

#### Request Schema

```typescript
interface CreateModelRequest {
  id: string;                      // Unique model identifier
  base_model?: string;             // Base model for fine-tuning
  format: "GGUF" | "HUGGING_FACE" | "NVIDIA_TRITON" | "OLLAMA";
  source_repository: "OBJECT_STORE" | "HUGGING_FACE" | "OLLAMA" | "FINE_TUNING";
  
  // Model configuration
  model_config?: {
    runtime_config?: {
      resources?: {
        gpu: number;
      };
      replicas?: number;
      extra_args?: string[];
    };
    cluster_allocation_policy?: {
      allowed_cluster_ids?: string[];
      enable_on_demand_allocation?: boolean;
    };
  };
}
```

#### Request Example

```json
{
  "id": "my-custom-model",
  "format": "HUGGING_FACE",
  "source_repository": "HUGGING_FACE",
  "model_config": {
    "runtime_config": {
      "resources": {
        "gpu": 1
      },
      "replicas": 2
    }
  }
}
```

---

### 4. Update Model

Update an existing model's configuration.

#### Endpoint

```http
PATCH /v1/models/{model_id}
```

#### Request Schema

```typescript
interface UpdateModelRequest {
  model_config?: ModelConfig;
  activation_status?: "ACTIVE" | "INACTIVE";
}
```

---

### 5. Delete Model

Delete a model from the system.

#### Endpoint

```http
DELETE /v1/models/{model_id}
```

#### Response Schema

```typescript
interface DeleteModelResponse {
  id: string;
  object: "model";
  deleted: boolean;
}
```

#### Response Example

```json
{
  "id": "my-custom-model",
  "object": "model",
  "deleted": true
}
```

---

## File Manager APIs

### 1. Upload File

Upload a file for fine-tuning, assistants, or other purposes.

#### Endpoint

```http
POST /v1/files
```

#### Request Headers

```http
Authorization: Bearer <api-key>
Content-Type: multipart/form-data
```

#### Request Schema (Form Data)

```typescript
interface UploadFileRequest {
  file: File;                      // File to upload
  purpose: "fine-tune" | "assistants" | "batch";  // File purpose
}
```

#### Request Example (cURL)

```bash
curl -X POST https://api.yourdomain.com/v1/files \
  -H "Authorization: Bearer sk-your-api-key" \
  -F file=@training_data.jsonl \
  -F purpose=fine-tune
```

#### Response Schema

```typescript
interface FileObject {
  id: string;                      // File identifier
  object: "file";
  bytes: number;                   // File size in bytes
  created_at: number;              // Unix timestamp
  filename: string;                // Original filename
  purpose: string;                 // File purpose
  object_store_path?: string;      // Path in object storage
}
```

#### Response Example

```json
{
  "id": "file-abc123xyz",
  "object": "file",
  "bytes": 140000,
  "created_at": 1701234567,
  "filename": "training_data.jsonl",
  "purpose": "fine-tune",
  "object_store_path": "s3://bucket/files/file-abc123xyz"
}
```

#### Python Example

```python
import requests

url = "https://api.yourdomain.com/v1/files"
headers = {
    "Authorization": "Bearer sk-your-api-key"
}

with open("training_data.jsonl", "rb") as file:
    files = {
        "file": file,
        "purpose": (None, "fine-tune")
    }
    response = requests.post(url, headers=headers, files=files)
    print(response.json())
```

---

### 2. List Files

Retrieve a list of uploaded files.

#### Endpoint

```http
GET /v1/files
```

#### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `purpose` | string | Filter by purpose (optional) |
| `after` | string | Pagination cursor (optional) |
| `limit` | number | Results per page (default: 20) |
| `order` | string | Sort order: "asc" or "desc" |

#### Request Example

```bash
curl -X GET "https://api.yourdomain.com/v1/files?purpose=fine-tune&limit=10" \
  -H "Authorization: Bearer sk-your-api-key"
```

#### Response Schema

```typescript
interface ListFilesResponse {
  object: "list";
  data: FileObject[];
  has_more: boolean;
  total_items: number;
}
```

#### Response Example

```json
{
  "object": "list",
  "data": [
    {
      "id": "file-abc123",
      "object": "file",
      "bytes": 140000,
      "created_at": 1701234567,
      "filename": "training_data.jsonl",
      "purpose": "fine-tune"
    },
    {
      "id": "file-def456",
      "object": "file",
      "bytes": 85000,
      "created_at": 1701234500,
      "filename": "validation_data.jsonl",
      "purpose": "fine-tune"
    }
  ],
  "has_more": false,
  "total_items": 2
}
```

---

### 3. Get File

Retrieve information about a specific file.

#### Endpoint

```http
GET /v1/files/{file_id}
```

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `file_id` | string | The file identifier |

#### Response Schema

Same as `FileObject` in Upload File response.

#### Response Example

```json
{
  "id": "file-abc123",
  "object": "file",
  "bytes": 140000,
  "created_at": 1701234567,
  "filename": "training_data.jsonl",
  "purpose": "fine-tune"
}
```

---

### 4. Delete File

Delete a file from the system.

#### Endpoint

```http
DELETE /v1/files/{file_id}
```

#### Response Schema

```typescript
interface DeleteFileResponse {
  id: string;
  object: "file";
  deleted: boolean;
}
```

#### Response Example

```json
{
  "id": "file-abc123",
  "object": "file",
  "deleted": true
}
```

#### cURL Example

```bash
curl -X DELETE https://api.yourdomain.com/v1/files/file-abc123 \
  -H "Authorization: Bearer sk-your-api-key"
```

---

### 5. Download File Content

Retrieve the contents of a file.

#### Endpoint

```http
GET /v1/files/{file_id}/content
```

#### Response

Raw file content with appropriate Content-Type header.

#### cURL Example

```bash
curl -X GET https://api.yourdomain.com/v1/files/file-abc123/content \
  -H "Authorization: Bearer sk-your-api-key" \
  -o downloaded_file.jsonl
```

---

## Job Manager APIs

### Fine-tuning Jobs

#### 1. Create Fine-tuning Job

Create a new fine-tuning job.

##### Endpoint

```http
POST /v1/fine_tuning/jobs
```

##### Request Schema

```typescript
interface CreateFineTuningJobRequest {
  // Required
  model: string;                   // Base model to fine-tune
  training_file: string;           // File ID for training data
  
  // Optional
  validation_file?: string;        // File ID for validation
  hyperparameters?: {
    batch_size?: number;
    learning_rate_multiplier?: number;
    n_epochs?: number;
  };
  method?: {
    type: string;
    hyperparameters?: object;
  };
  suffix?: string;                 // Model name suffix (max 18 chars)
  integrations?: Integration[];
  seed?: number;
  resources?: {
    gpu_count?: number;
  };
}

interface Integration {
  type: "wandb";
  wandb?: {
    project: string;
    name?: string;
    entity?: string;
    tags?: string[];
  };
}
```

##### Request Example

```json
{
  "model": "gpt-3.5-turbo",
  "training_file": "file-abc123",
  "validation_file": "file-def456",
  "hyperparameters": {
    "n_epochs": 3,
    "batch_size": 4,
    "learning_rate_multiplier": 0.1
  },
  "suffix": "my-custom-model",
  "resources": {
    "gpu_count": 1
  }
}
```

##### Response Schema

```typescript
interface FineTuningJob {
  id: string;
  object: "fine_tuning.job";
  created_at: number;
  finished_at: number | null;
  model: string;
  fine_tuned_model: string | null;
  status: "validating_files" | "queued" | "running" | "succeeded" | "failed" | "cancelled";
  training_file: string;
  validation_file: string | null;
  hyperparameters: {
    n_epochs: number;
    batch_size: number;
    learning_rate_multiplier: number;
  };
  method: {
    type: string;
    hyperparameters: object;
  };
  trained_tokens: number | null;
  error: {
    code: string;
    message: string;
    param: string | null;
  } | null;
  integrations: Integration[];
  seed: number;
  
  // LLMariner-specific fields
  project_id: string;
  cluster_id: string;
  resources: {
    gpu_count: number;
  };
}
```

##### Response Example

```json
{
  "id": "ftjob-abc123",
  "object": "fine_tuning.job",
  "created_at": 1701234567,
  "finished_at": null,
  "model": "gpt-3.5-turbo",
  "fine_tuned_model": null,
  "status": "queued",
  "training_file": "file-abc123",
  "validation_file": "file-def456",
  "hyperparameters": {
    "n_epochs": 3,
    "batch_size": 4,
    "learning_rate_multiplier": 0.1
  },
  "trained_tokens": null,
  "error": null,
  "integrations": [],
  "seed": 42,
  "project_id": "proj-xyz",
  "cluster_id": "cluster-001",
  "resources": {
    "gpu_count": 1
  }
}
```

##### cURL Example

```bash
curl -X POST https://api.yourdomain.com/v1/fine_tuning/jobs \
  -H "Authorization: Bearer sk-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-3.5-turbo",
    "training_file": "file-abc123",
    "hyperparameters": {
      "n_epochs": 3
    }
  }'
```

---

#### 2. List Fine-tuning Jobs

Retrieve a list of fine-tuning jobs.

##### Endpoint

```http
GET /v1/fine_tuning/jobs
```

##### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `after` | string | Pagination cursor (optional) |
| `limit` | number | Results per page (default: 20) |

##### Response Schema

```typescript
interface ListFineTuningJobsResponse {
  object: "list";
  data: FineTuningJob[];
  has_more: boolean;
  total_items: number;
}
```

##### Response Example

```json
{
  "object": "list",
  "data": [
    {
      "id": "ftjob-abc123",
      "object": "fine_tuning.job",
      "created_at": 1701234567,
      "finished_at": 1701238167,
      "model": "gpt-3.5-turbo",
      "fine_tuned_model": "ft:gpt-3.5-turbo:my-org:custom-model:7p4lURel",
      "status": "succeeded",
      "training_file": "file-abc123",
      "validation_file": null,
      "hyperparameters": {
        "n_epochs": 3,
        "batch_size": 4,
        "learning_rate_multiplier": 0.1
      },
      "trained_tokens": 50000,
      "error": null
    }
  ],
  "has_more": false,
  "total_items": 1
}
```

---

#### 3. Get Fine-tuning Job

Retrieve details of a specific fine-tuning job.

##### Endpoint

```http
GET /v1/fine_tuning/jobs/{job_id}
```

##### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `job_id` | string | The job identifier |

##### Response Schema

Same as `FineTuningJob` in Create Fine-tuning Job response.

---

#### 4. Cancel Fine-tuning Job

Cancel a fine-tuning job.

##### Endpoint

```http
POST /v1/fine_tuning/jobs/{job_id}/cancel
```

##### Response Schema

Same as `FineTuningJob` with `status` set to `"cancelled"`.

##### Response Example

```json
{
  "id": "ftjob-abc123",
  "object": "fine_tuning.job",
  "status": "cancelled",
  "model": "gpt-3.5-turbo",
  "created_at": 1701234567,
  "finished_at": 1701235000
}
```

---

### Batch Jobs

#### 1. Create Batch

Create a new batch processing job.

##### Endpoint

```http
POST /v1/batches
```

##### Request Schema

```typescript
interface CreateBatchRequest {
  input_file_id: string;           // File ID with batch requests
  endpoint: "/v1/chat/completions" | "/v1/embeddings";
  completion_window: "24h";        // Processing window
  metadata?: { [key: string]: string };
}
```

##### Request Example

```json
{
  "input_file_id": "file-abc123",
  "endpoint": "/v1/chat/completions",
  "completion_window": "24h",
  "metadata": {
    "description": "Monthly batch processing"
  }
}
```

---

## User Manager APIs

### API Key Management

#### 1. Create API Key

Create a new API key for authentication.

##### Endpoint

```http
POST /v1/api_keys
```

##### Request Schema

```typescript
interface CreateAPIKeyRequest {
  name: string;                    // Human-readable name
  excluded_from_rate_limiting?: boolean;  // Bypass rate limits
}
```

##### Request Example

```json
{
  "name": "Production API Key",
  "excluded_from_rate_limiting": false
}
```

##### Response Schema

```typescript
interface APIKey {
  id: string;                      // Key identifier
  name: string;
  created_at: number;              // Unix timestamp
  secret: string;                  // API key (shown only once)
  excluded_from_rate_limiting: boolean;
}
```

##### Response Example

```json
{
  "id": "key_abc123",
  "name": "Production API Key",
  "created_at": 1701234567,
  "secret": "sk-abcdefghijklmnopqrstuvwxyz123456",
  "excluded_from_rate_limiting": false
}
```

> **⚠️ Important:** The `secret` field is only shown in the response when creating a new key. Store it securely.

---

#### 2. List API Keys

Retrieve a list of API keys.

##### Endpoint

```http
GET /v1/api_keys
```

##### Response Schema

```typescript
interface ListAPIKeysResponse {
  object: "list";
  data: APIKeyInfo[];
}

interface APIKeyInfo {
  id: string;
  name: string;
  created_at: number;
  excluded_from_rate_limiting: boolean;
  // Note: secret is never returned in list
}
```

##### Response Example

```json
{
  "object": "list",
  "data": [
    {
      "id": "key_abc123",
      "name": "Production API Key",
      "created_at": 1701234567,
      "excluded_from_rate_limiting": false
    },
    {
      "id": "key_def456",
      "name": "Development API Key",
      "created_at": 1701230000,
      "excluded_from_rate_limiting": true
    }
  ]
}
```

---

#### 3. Delete API Key

Delete an API key.

##### Endpoint

```http
DELETE /v1/api_keys/{key_id}
```

##### Response Schema

```typescript
interface DeleteAPIKeyResponse {
  id: string;
  deleted: boolean;
}
```

##### Response Example

```json
{
  "id": "key_abc123",
  "deleted": true
}
```

---

## API Usage APIs

### 1. Get Aggregated Summary

Get aggregated usage statistics.

#### Endpoint

```http
GET /v1/usage/aggregated_summary
```

#### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `start_time` | number | Unix timestamp (optional, default: 31 days ago) |
| `end_time` | number | Unix timestamp (optional, default: now) |

#### Response Schema

```typescript
interface AggregatedSummary {
  summary: Summary;
  method_summaries: Summary[];
}

interface Summary {
  method: string;
  total_requests: number;
  success_requests: number;
  failure_requests: number;
  average_latency: number;
}
```

#### Response Example

```json
{
  "summary": {
    "method": "all",
    "total_requests": 10000,
    "success_requests": 9850,
    "failure_requests": 150,
    "average_latency": 245.5
  },
  "method_summaries": [
    {
      "method": "CreateChatCompletion",
      "total_requests": 7500,
      "success_requests": 7400,
      "failure_requests": 100,
      "average_latency": 280.3
    },
    {
      "method": "CreateEmbedding",
      "total_requests": 2500,
      "success_requests": 2450,
      "failure_requests": 50,
      "average_latency": 150.7
    }
  ]
}
```

---

### 2. List Usage Data

Retrieve detailed usage data.

#### Endpoint

```http
GET /v1/api_usages
```

#### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `start_time` | number | Unix timestamp (optional, default: 24 hours ago) |
| `end_time` | number | Unix timestamp (optional, default: now) |

#### Response Schema

```typescript
interface ListUsageDataResponse {
  usages: UsageDataByGroup[];
}

interface UsageDataByGroup {
  user_id: string;
  api_key_id: string;
  api_key_name: string;
  model_id: string;
  total_requests: number;
  avg_latency_ms: number;
  avg_time_to_first_token_ms: number;
  total_prompt_tokens: number;
  total_completion_tokens: number;
}
```

#### Response Example

```json
{
  "usages": [
    {
      "user_id": "user-123",
      "api_key_id": "key_abc123",
      "api_key_name": "Production API Key",
      "model_id": "gpt-3.5-turbo",
      "total_requests": 1500,
      "avg_latency_ms": 280.5,
      "avg_time_to_first_token_ms": 45.2,
      "total_prompt_tokens": 50000,
      "total_completion_tokens": 75000
    },
    {
      "user_id": "user-123",
      "api_key_id": "key_abc123",
      "api_key_name": "Production API Key",
      "model_id": "gpt-4",
      "total_requests": 500,
      "avg_latency_ms": 450.8,
      "avg_time_to_first_token_ms": 80.5,
      "total_prompt_tokens": 30000,
      "total_completion_tokens": 40000
    }
  ]
}
```

---

### 3. List Model Usage Summaries

Get time-series usage data by model.

#### Endpoint

```http
GET /v1/api-usage/model-usage-summaries
```

#### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `start_timestamp` | number | Unix timestamp (required) |
| `end_timestamp` | number | Unix timestamp (required) |
| `interval_sec` | number | Aggregation interval (default: 3600) |

#### Response Schema

```typescript
interface ListModelUsageSummariesResponse {
  datapoints: Datapoint[];
}

interface Datapoint {
  timestamp: number;               // Unix timestamp
  values: ModelUsageValue[];
}

interface ModelUsageValue {
  model_id: string;
  total_requests: number;
  total_prompt_tokens: number;
  total_completion_tokens: number;
}
```

#### Response Example

```json
{
  "datapoints": [
    {
      "timestamp": 1701234000,
      "values": [
        {
          "model_id": "gpt-3.5-turbo",
          "total_requests": 150,
          "total_prompt_tokens": 5000,
          "total_completion_tokens": 7500
        },
        {
          "model_id": "gpt-4",
          "total_requests": 50,
          "total_prompt_tokens": 3000,
          "total_completion_tokens": 4000
        }
      ]
    },
    {
      "timestamp": 1701237600,
      "values": [
        {
          "model_id": "gpt-3.5-turbo",
          "total_requests": 180,
          "total_prompt_tokens": 6000,
          "total_completion_tokens": 9000
        }
      ]
    }
  ]
}
```

---

## Code Examples

### Python SDK Example

```python
import requests
import json

class LLMarinerClient:
    def __init__(self, base_url, api_key):
        self.base_url = base_url
        self.headers = {
            "Authorization": f"Bearer {api_key}",
            "Content-Type": "application/json"
        }
    
    def chat_completion(self, model, messages, **kwargs):
        url = f"{self.base_url}/v1/chat/completions"
        payload = {
            "model": model,
            "messages": messages,
            **kwargs
        }
        response = requests.post(url, headers=self.headers, json=payload)
        response.raise_for_status()
        return response.json()
    
    def chat_completion_stream(self, model, messages, **kwargs):
        url = f"{self.base_url}/v1/chat/completions"
        payload = {
            "model": model,
            "messages": messages,
            "stream": True,
            **kwargs
        }
        response = requests.post(url, headers=self.headers, json=payload, stream=True)
        
        for line in response.iter_lines():
            if line:
                line_str = line.decode('utf-8')
                if line_str.startswith('data: '):
                    data_str = line_str[6:]
                    if data_str == '[DONE]':
                        break
                    yield json.loads(data_str)
    
    def create_embedding(self, model, input_text):
        url = f"{self.base_url}/v1/embeddings"
        payload = {
            "model": model,
            "input": input_text
        }
        response = requests.post(url, headers=self.headers, json=payload)
        response.raise_for_status()
        return response.json()

# Usage
client = LLMarinerClient(
    base_url="https://api.yourdomain.com",
    api_key="sk-your-api-key"
)

# Chat completion
result = client.chat_completion(
    model="gpt-3.5-turbo",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "What is AI?"}
    ],
    temperature=0.7,
    max_completion_tokens=200
)
print(result['choices'][0]['message']['content'])

# Streaming
for chunk in client.chat_completion_stream(
    model="gpt-3.5-turbo",
    messages=[{"role": "user", "content": "Count to 5"}]
):
    if chunk['choices'][0]['delta'].get('content'):
        print(chunk['choices'][0]['delta']['content'], end='', flush=True)

# Embeddings
embedding_result = client.create_embedding(
    model="text-embedding-ada-002",
    input_text="This is a test sentence"
)
print(f"Embedding dimensions: {len(embedding_result['data'][0]['embedding'])}")
```

---

### Node.js Example

```javascript
const axios = require('axios');

class LLMarinerClient {
  constructor(baseUrl, apiKey) {
    this.baseUrl = baseUrl;
    this.headers = {
      'Authorization': `Bearer ${apiKey}`,
      'Content-Type': 'application/json'
    };
  }

  async chatCompletion(model, messages, options = {}) {
    const url = `${this.baseUrl}/v1/chat/completions`;
    const payload = {
      model,
      messages,
      ...options
    };
    
    const response = await axios.post(url, payload, { headers: this.headers });
    return response.data;
  }

  async createEmbedding(model, input) {
    const url = `${this.baseUrl}/v1/embeddings`;
    const payload = { model, input };
    
    const response = await axios.post(url, payload, { headers: this.headers });
    return response.data;
  }

  async listModels() {
    const url = `${this.baseUrl}/v1/models`;
    const response = await axios.get(url, { headers: this.headers });
    return response.data;
  }
}

// Usage
const client = new LLMarinerClient(
  'https://api.yourdomain.com',
  'sk-your-api-key'
);

(async () => {
  // Chat completion
  const result = await client.chatCompletion(
    'gpt-3.5-turbo',
    [
      { role: 'system', content: 'You are a helpful assistant.' },
      { role: 'user', content: 'What is machine learning?' }
    ],
    { temperature: 0.7, max_completion_tokens: 200 }
  );
  console.log(result.choices[0].message.content);

  // List models
  const models = await client.listModels();
  console.log('Available models:', models.data.map(m => m.id));
})();
```

---

### cURL Examples

**Chat Completion:**
```bash
curl -X POST https://api.yourdomain.com/v1/chat/completions \
  -H "Authorization: Bearer sk-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-3.5-turbo",
    "messages": [
      {"role": "user", "content": "Hello!"}
    ]
  }'
```

**Streaming Chat Completion:**
```bash
curl -X POST https://api.yourdomain.com/v1/chat/completions \
  -H "Authorization: Bearer sk-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-3.5-turbo",
    "messages": [{"role": "user", "content": "Count to 10"}],
    "stream": true
  }'
```

**Create Embedding:**
```bash
curl -X POST https://api.yourdomain.com/v1/embeddings \
  -H "Authorization: Bearer sk-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "text-embedding-ada-002",
    "input": "Sample text to embed"
  }'
```

**Upload File:**
```bash
curl -X POST https://api.yourdomain.com/v1/files \
  -H "Authorization: Bearer sk-your-api-key" \
  -F file=@training_data.jsonl \
  -F purpose=fine-tune
```

**Create Fine-tuning Job:**
```bash
curl -X POST https://api.yourdomain.com/v1/fine_tuning/jobs \
  -H "Authorization: Bearer sk-your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-3.5-turbo",
    "training_file": "file-abc123",
    "hyperparameters": {
      "n_epochs": 3
    }
  }'
```

---

## Additional Resources

- **Official Documentation**: https://llmariner.ai/docs/
- **GitHub Repository**: https://github.com/llmariner/llmariner
- **Community Slack**: https://llmariner.slack.com/
- **OpenAI API Reference**: https://platform.openai.com/docs/api-reference

---

## Support

For issues, questions, or contributions:
- Open an issue on GitHub
- Join our Community Slack
- Check the documentation at https://llmariner.ai/

---

**Last Updated**: December 4, 2025  
**API Version**: v1  
**License**: See [LICENSE](LICENSE) file
