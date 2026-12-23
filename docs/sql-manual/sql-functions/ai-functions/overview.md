---
{
    "title": "Overview | AI Functions",
    "language": "en",
    "description": "Configure AI resources and pass model parameters to SQL functions for text analysis, embedding and reranking.",
    "sidebar_label": "Overview"
}
---

# Overview

<!-- 
Licensed to the Apache Software Foundation (ASF) under one
or more contributor license agreements.  See the NOTICE file
distributed with this work for additional information
regarding copyright ownership.  The ASF licenses this file
to you under the Apache License, Version 2.0 (the
"License"); you may not use this file except in compliance
with the License.  You may obtain a copy of the License at

  http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an
"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
KIND, either express or implied.  See the License for the
specific language governing permissions and limitations
under the License.
-->

## Description

Doris AI functions call external models from SQL. Choose an endpoint and model that support the task, such as text generation, embedding or document reranking.

## Syntax

```sql
<ai_function>([<resource_name>, ]<args...>[, <option>])
```

## Parameters

| Parameter | Description |
| --- | --- |
| `<resource_name>` | Optional constant `STRING`. If omitted, Doris uses `default_ai_resource`. Required when passing `option` to `EMBED`. |
| `<args...>` | Task inputs such as a prompt, text and labels, or a query and documents. |
| `<option>` | Optional constant JSON object for this call (Since 4.2.1). See [argument types and request fields](#option). |

## Configure AI Resource

Create an AI resource to store the connection and retry settings. The caller needs `USAGE` on the resource. Set model parameters for each call with [`option`](#option).

### Example: Create AI Resource

```sql
CREATE RESOURCE "ai_resource_name"
PROPERTIES (
    'type' = 'ai',
    'ai.provider_type' = 'openai',
    'ai.endpoint' = 'https://api.openai.com/v1/chat/completions',
    'ai.model_name' = 'gpt-4.1',
    'ai.api_key' = 'sk-xxx',
    'ai.max_retries' = '3',
    'ai.retry_delay_second' = '1'
);
```

### Parameter Description

`type`: Required, must be `ai`, used as the type identifier for ai.

`ai.provider_type`: Required for the general model group. Specifies the external AI provider. Supported providers include OpenAI, Anthropic, Gemini, DeepSeek, Local, MoonShot, MiniMax, Zhipu, QWen, Baichuan, VoyageAI, and Jina. If another provider uses an API compatible with [OpenAI](https://platform.openai.com/docs/overview), [Anthropic](https://docs.anthropic.com/en/api/messages-examples), or [Gemini](https://ai.google.dev/gemini-api/docs/quickstart#rest_1), specify the corresponding compatible provider type.

VoyageAI and Jina support embedding and reranking. For text generation, choose a provider with a generation endpoint.

`ai.endpoint`: Required for the general model group. Specifies the AI API endpoint.

`ai.model_name`: Required for the general model group. Specifies the model name.

`ai.api_key`: API key for the general model group. Required unless `ai.provider_type = local`.

`ai.max_retries`: Optional. The maximum number of retries for a single request. The default value is 3.

`ai.retry_delay_second`: Optional. Delay in seconds before retrying. Defaults to 1 in 4.2.1 and dev, and 0 in 4.1.5.

`ai.enable_structured_output`: Optional. Enables structured output for supported batch requests. Defaults to `true`.

`ai.anthropic_version`: Optional. Anthropic API version. Defaults to `2023-06-01`.

### Dedicated Embedding Model Configuration (Since 4.1.5)

Since version 4.1.5, an AI Resource can configure a general model, a text embedding model, and a multimodal embedding model separately. At least one complete group is required. If any connection property or API key is set for a group, that group must include `endpoint`, `provider_type`, and `model_name`, plus `api_key` for non-`LOCAL` providers. Missing fields are not inherited from other groups.

| Model group | Connection properties | API key | Usage |
| --- | --- | --- | --- |
| General | `ai.endpoint`, `ai.provider_type`, `ai.model_name` | `ai.api_key` | Text generation and other AI functions; fallback when no dedicated embedding group is configured |
| Text embedding | `ai.embed.endpoint`, `ai.embed.provider_type`, `ai.embed.model_name` | `ai.embed.api_key` | Text input to `EMBED()`; fallback for multimodal input |
| Multimodal embedding | `ai.embed.mm.endpoint`, `ai.embed.mm.provider_type`, `ai.embed.mm.model_name` | `ai.embed.mm.api_key` | JSON multimodal input to `EMBED()` |

Text `EMBED()` selects the text embedding group first, then the general group. Multimodal `EMBED()` selects the multimodal embedding group, then the text embedding group, then the general group. The selected provider and model must support the actual media type. A resource with only embedding groups can serve the corresponding `EMBED()` calls, but cannot serve text generation functions that require a general model.

For example, a resource used only for text embedding does not need a general generation model:

```sql
CREATE RESOURCE "text_embed_resource"
PROPERTIES (
    "type" = "ai",
    "ai.embed.provider_type" = "openai",
    "ai.embed.endpoint" = "https://<embedding-service>/v1/embeddings",
    "ai.embed.model_name" = "<embedding-model>",
    "ai.embed.api_key" = "<api-key>"
);
```

Replace the connection values with your service configuration. All groups share the resource's retry settings.

### Create, Alter, and Drop Permissions (Since 4.1.5)

Creating an AI Resource requires global `ADMIN` privileges. Since version 4.1.5, the FE configuration [`ai_resource_allowed_user`](../../../admin-manual/config/fe-config.md#ai_resource_allowed_user) can further restrict the creator's identity. Its default value, `*`, adds no identity restriction.

An AI Resource newly created by `root` since version 4.1.5 can only be altered or dropped by `root`; other accounts are rejected even if they have `ADMIN` privileges. Resources that existed before the upgrade and lack this marker are not marked retroactively. Other resources retain the existing privilege checks.

---

## Resource Selection and Session Variables

When users call AI-related functions, resources can be specified in the following two ways:

- Explicitly specify the resource: directly pass the resource name when calling the function.
- Implicitly specify the resource: set the Session variable in advance, and the function will automatically use the corresponding resource.

Set Session variable format:
```sql
SET default_ai_resource='resource_name';
```

### Resource Selection Priority

Doris uses the explicit constant string `resource_name` first, then the session variable `default_ai_resource`. If neither is set, the call fails.

Example:

```sql
SET default_ai_resource='global_default_resource';
SELECT AI_SENTIMENT('this is a test'); -- Uses resource named 'global_default_resource'
SELECT AI_SENTIMENT('invoke_resource', 'this is a test'); --Uses resource named 'invoke_resource'
```

---

## Request parameters with `option` (Since 4.2.1) {#option}

All 12 scalar functions and the aggregate function `AI_AGG` accept an optional final `JSON` argument. Use a **constant JSON object** such as `{"temperature":0.2}`. A column reference, an array or a scalar JSON value causes an error. SQL `NULL` as the option returns `NULL`. If a key occurs more than once in the same object, the last value wins, including in nested objects.

| Functions | With `resource_name` | With `default_ai_resource` |
| --- | --- | --- |
| [AI_GENERATE](./ai-generate.md), [AI_FILTER](./ai-filter.md), [AI_FIXGRAMMAR](./ai-fixgrammar.md), [AI_SENTIMENT](./ai-sentiment.md), [AI_SUMMARIZE](./ai-summarize.md), [AI_SIMILARITY](./ai-similarity.md), [AI_TRANSLATE](./ai-translate.md), [AI_AGG](../aggregate-functions/ai-agg.md) | `JSON` or a string literal | Use explicit `JSON`, for example `CAST('{"temperature":0.2}' AS JSON)` or `CAST(NULL AS JSON)`. A trailing string selects the form with a resource name because all task arguments are strings. |
| [AI_CLASSIFY](./ai-classify.md), [AI_EXTRACT](./ai-extract.md), [AI_MASK](./ai-mask.md), [AI_RERANK](./ai-rerank.md) (Since 4.2.1) | `JSON` or a string literal | The array identifies the task arguments, so both forms accept `JSON` or a string literal. |
| [EMBED](./distance-functions/embed.md) | Use `EMBED(resource_name, input, option)` with `JSON` or a string literal. | To pass options, specify the resource explicitly. In `EMBED(resource_name, json)`, the JSON describes a multimodal file. |

Use the field names and nesting required by your provider and model. Examples include `temperature`, `max_tokens`, `dimensions` and Anthropic's `{"output_config":{"effort":"medium"}}`. Doris supplies `max_tokens: 2048` for Anthropic when omitted.

- **Non-streaming responses only.** Doris expects one complete JSON response per request. Do not set `"stream":true`.
- **Reserved fields.** A key that conflicts with a field already in the request object causes an error. Leave Doris-managed fields such as `model`, `messages`, `input`, `prompt`, `system`, `contents`, `systemInstruction`, `query`, `documents` and `response_format` out of `option`. The fields depend on the endpoint and function.
- **JINA** multimodal `EMBED` omits `task` by default. Set it in `option` when needed, for example `retrieval.query`, `retrieval.passage` or `text-matching`.
- **LOCAL** sends `"think":false` by default for the native Ollama API.
- **GEMINI** skips thought summaries and concatenates the remaining text when `generationConfig.thinkingConfig.includeThoughts` is enabled.

```sql
SET default_ai_resource = 'ai_resource_name';
SELECT AI_GENERATE('ai_resource_name', 'Describe Apache Doris.', '{"temperature":0.2}');
SELECT AI_GENERATE('Describe Apache Doris.', CAST('{"temperature":0.2}' AS JSON));
SELECT AI_CLASSIFY('My order is late.', ['shipping', 'billing'], '{"temperature":0.2}');
SELECT AI_GENERATE('Describe Apache Doris.', CAST(NULL AS JSON));
SELECT EMBED('text_embed_resource', 'travel policy', '{"dimensions":512}');
```

## Return Value

Most functions return `STRING`. `AI_FILTER` returns `BOOLEAN`, `AI_SIMILARITY` returns `FLOAT`, `EMBED` returns `ARRAY<FLOAT>`, and `AI_RERANK` returns `ARRAY<STRUCT<index:INT, relevance_score:DOUBLE>>`. All functions return `NULL` for an SQL `NULL` option.

### AI Functions

See [AI functions by task](../../../ai/ai-function-overview.md) for return types and examples. Since 4.2.1, [AI_RERANK](./ai-rerank.md) ranks candidate documents by relevance and returns the original indices and scores.

## Examples

1. `AI_TRANSLATE`
```sql
SELECT AI_TRANSLATE('resource_name', 'this is a test', 'Chinese');
```

2. `AI_SENTIMENT`
```sql
SET default_ai_resource = 'resource_name';
SELECT AI_SENTIMENT('Apache Doris is a great DBMS.');
```

For detailed function and usage, please refer to the documentation of each specific function.

