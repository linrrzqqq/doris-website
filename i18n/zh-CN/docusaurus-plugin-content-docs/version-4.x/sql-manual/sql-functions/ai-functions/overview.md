---
{
    "title": "综述",
    "language": "zh-CN",
    "description": "配置 AI Resource，在 SQL 函数中传入模型参数，完成文本分析、向量生成和文档重排。"
}
---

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

## 描述

Doris 的 AI 函数可以通过 SQL 调用外部模型。请根据文本生成、向量生成或文档重排等任务，选择支持该任务的接口和模型。

## 语法

```sql
<ai_function>([<resource_name>, ]<args...>[, <option>])
```

## 参数

| 参数 | 描述 |
| --- | --- |
| `<resource_name>` | 可选，资源名称为 `STRING` 常量。省略时使用 `default_ai_resource`。向 `EMBED` 传入 `option` 时必须指定资源。 |
| `<args...>` | 任务输入，例如提示文本、文本和标签，或查询和候选文档。 |
| `<option>` | 可选，常量 JSON 对象，仅用于本次调用，自 4.2.1 起支持。详见[参数类型与请求字段](#option)。 |

## 配置 AI 资源

创建 AI Resource 保存连接信息和重试设置。调用者需要该资源的 `USAGE` 权限。每次调用时，通过 [`option`](#option) 设置模型参数。

### 示例：创建 AI Resource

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

### 参数说明

`type`: 必填，且必须为 `ai`，作为 ai 的类型标识。

`ai.provider_type`: 通用模型配置组的必填项，外部 AI 厂商类型。目前支持 OpenAI、Anthropic、Gemini、DeepSeek、Local、MoonShot、MiniMax、Zhipu、QWen、Baichuan、VoyageAI 和 Jina。若其他厂商的 API 格式与 [OpenAI](https://platform.openai.com/docs/overview)/[Anthropic](https://docs.anthropic.com/en/api/messages-examples)/[Gemini](https://ai.google.dev/gemini-api/docs/quickstart#rest_1) 相同，可填写对应的兼容厂商类型。

VoyageAI 和 Jina 支持向量生成和文档重排。生成文本时，请选择提供文本生成接口的服务。

`ai.endpoint`: 通用模型配置组的必填项，AI API 接口地址。

`ai.model_name`: 通用模型配置组的必填项，模型名称。

`ai.api_key`: 通用模型配置组的 API 密钥，除 `ai.provider_type = local` 的情况外必填。

`ai.max_retries`: 可选，单次请求的最大重试次数。默认值为 3。

`ai.retry_delay_second` 可选，指定重试前等待的秒数。4.2.1 和 dev 默认等待 1 秒，4.1.5 默认为 0 秒。

`ai.enable_structured_output` 可选，控制支持结构化输出的批量请求是否启用该功能，默认为 `true`。

`ai.anthropic_version` 可选，指定 Anthropic API 版本，默认为 `2023-06-01`。

### Embedding 专用模型配置（4.1.5 起）

自 4.1.5 版本起，一个 AI Resource 可以分别配置通用模型、文本 Embedding 模型和多模态 Embedding 模型。至少提供一个完整配置组；一旦填写某组的任一连接属性或 API Key，就必须补齐该组的 `endpoint`、`provider_type` 和 `model_name`，且非 `LOCAL` Provider 还必须填写该组的 `api_key`。不同配置组不会互相补齐缺失字段。

| 配置组 | 连接属性 | API Key | 使用场景 |
| --- | --- | --- | --- |
| 通用模型 | `ai.endpoint`、`ai.provider_type`、`ai.model_name` | `ai.api_key` | 文本生成等 AI 函数，以及未配置 Embedding 专用组时的回退 |
| 文本 Embedding | `ai.embed.endpoint`、`ai.embed.provider_type`、`ai.embed.model_name` | `ai.embed.api_key` | `EMBED()` 的文本输入；也可作为多模态输入的回退 |
| 多模态 Embedding | `ai.embed.mm.endpoint`、`ai.embed.mm.provider_type`、`ai.embed.mm.model_name` | `ai.embed.mm.api_key` | `EMBED()` 的 JSON 多模态输入 |

文本 `EMBED()` 优先使用文本 Embedding 组，否则使用通用组；多模态 `EMBED()` 按多模态 Embedding 组、文本 Embedding 组、通用组的顺序选择。最终 Provider 和模型仍需支持实际传入的媒体类型。只配置 Embedding 组的 Resource 可用于相应的 `EMBED()` 调用，但不能用于要求通用模型的文本生成函数。

例如，仅用于文本 Embedding 的 Resource 无需同时配置通用生成模型：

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

请将连接信息替换为实际服务配置。所有配置组共用该资源的重试设置。

### 创建、修改与删除权限（4.1.5 起）

创建 AI Resource 需要全局 `ADMIN` 权限。自 4.1.5 版本起，FE 配置 [`ai_resource_allowed_user`](../../../admin-manual/config/fe-config.md#ai_resource_allowed_user) 可进一步限制创建者身份，默认 `*` 不增加身份限制。

自 4.1.5 版本起新建、且由 `root` 创建的 AI Resource，只能由 `root` 修改或删除，即使其他账号有 `ADMIN` 权限也会被拒绝。升级前已存在、未记录该标记的 Resource 不会被追溯标记。其他资源仍执行原有权限检查。

---

## 资源指定与 Session 变量

当用户调用 AI 相关函数时，可以通过以下两种方式指定资源：

- 显式指定资源：在函数调用时直接传入资源名称。
- 隐式指定资源：通过预先设置 Session 变量，函数会自动使用对应的资源。

设置 Session 变量方法如下
```sql
SET default_ai_resource='resource_name';
```

### 资源指定的优先级

Doris 优先使用显式指定的字符串常量 `resource_name`。省略时，使用会话变量 `default_ai_resource` 指定的资源。两者都未指定时，调用会报错。

示例:
```sql
SET default_ai_resource='global_default_resource';
SELECT AI_SENTIMENT('this is a test'); -- 调用名为'global_default_resource'的资源
SELECT AI_SENTIMENT('invoke_resource', 'this is a test'); --调用名为'invoke_resource'的资源
```

---

## 请求参数 `option`（自 4.2.1 起支持） {#option}

全部 12 个标量函数和聚合函数 `AI_AGG` 都支持在末尾传入可选的 `JSON` 参数。必须传入**常量 JSON 对象**，例如 `{"temperature":0.2}`。传入列引用、数组或 JSON 标量会报错。`option` 为 SQL `NULL` 时返回 `NULL`。同一个对象中重复出现的键取最后一次的值，嵌套对象也遵循此规则。

| 函数 | 指定 `resource_name` | 使用 `default_ai_resource` |
| --- | --- | --- |
| [AI_GENERATE](./ai-generate.md)、[AI_FILTER](./ai-filter.md)、[AI_FIXGRAMMAR](./ai-fixgrammar.md)、[AI_SENTIMENT](./ai-sentiment.md)、[AI_SUMMARIZE](./ai-summarize.md)、[AI_SIMILARITY](./ai-similarity.md)、[AI_TRANSLATE](./ai-translate.md)、[AI_AGG](../aggregate-functions/ai-agg.md) | `JSON` 或字符串字面量 | 必须显式传入 `JSON`，例如 `CAST('{"temperature":0.2}' AS JSON)` 或 `CAST(NULL AS JSON)`。这些函数的业务参数都是字符串，末尾传入字符串时，Doris 会将第一个参数识别为资源名称。 |
| [AI_CLASSIFY](./ai-classify.md)、[AI_EXTRACT](./ai-extract.md)、[AI_MASK](./ai-mask.md)、[AI_RERANK](./ai-rerank.md)（自 4.2.1 起支持） | `JSON` 或字符串字面量 | Doris 根据数组参数的位置区分两种调用方式，均可使用 `JSON` 或字符串字面量。 |
| [EMBED](./distance-functions/embed.md) | 使用 `EMBED(resource_name, input, option)`，支持 `JSON` 或字符串字面量。 | 使用 `option` 时必须显式指定资源。`EMBED(resource_name, json)` 中的 JSON 描述多模态文件。 |

请按服务和模型要求填写字段名称和嵌套结构，例如 `temperature`、`max_tokens`、`dimensions` 以及 Anthropic 的 `{"output_config":{"effort":"medium"}}`。调用 Anthropic 时，若省略 `max_tokens`，Doris 会设置为 `2048`。

- **仅支持非流式响应**。Doris 要求每次请求返回单个完整的 JSON 响应。请勿设置 `"stream":true`。
- **保留字段**。如果键名与请求对象中已有的字段冲突，Doris 会报错。请勿在 `option` 中覆盖 Doris 构造的字段，例如 `model`、`messages`、`input`、`prompt`、`system`、`contents`、`systemInstruction`、`query`、`documents`、`response_format`。具体字段取决于接口和函数。
- **JINA** 的多模态 `EMBED` 默认省略 `task`。需要时可通过 `option` 将它设置为 `retrieval.query`、`retrieval.passage` 或 `text-matching`。
- **LOCAL** 调用 Ollama 原生接口时默认发送 `"think":false`。
- **GEMINI** 开启 `generationConfig.thinkingConfig.includeThoughts` 时，Doris 自动跳过思考摘要块，拼接其余正文。

```sql
SET default_ai_resource = 'ai_resource_name';
SELECT AI_GENERATE('ai_resource_name', 'Describe Apache Doris.', '{"temperature":0.2}');
SELECT AI_GENERATE('Describe Apache Doris.', CAST('{"temperature":0.2}' AS JSON));
SELECT AI_CLASSIFY('My order is late.', ['shipping', 'billing'], '{"temperature":0.2}');
SELECT AI_GENERATE('Describe Apache Doris.', CAST(NULL AS JSON));
SELECT EMBED('text_embed_resource', 'travel policy', '{"dimensions":512}');
```

## 返回值

多数函数返回 `STRING`。`AI_FILTER` 返回 `BOOLEAN`，`AI_SIMILARITY` 返回 `FLOAT`，`EMBED` 返回 `ARRAY<FLOAT>`，`AI_RERANK` 返回 `ARRAY<STRUCT<index:INT, relevance_score:DOUBLE>>`。传入的 `option` 为 SQL `NULL` 时，所有函数都返回 `NULL`。

### AI 函数

各函数的返回类型和示例见[按场景选择 AI 函数](../../../ai/ai-function-overview.md)。自 4.2.1 起支持 [AI_RERANK](./ai-rerank.md)，可按相关性重新排列候选文档，返回原始下标和分数。

## 示例

1. `AI_TRANSLATE`
```sql
SELECT AI_TRANSLATE('resource_name', 'this is a test', 'Chinese');
```

2. `AI_SENTIMENT`
```sql
SET default_ai_resource = 'resource_name';
SELECT AI_SENTIMENT('Apache Doris is a great DBMS.');
```

函数功能及其用法详细请见具体函数的文档
