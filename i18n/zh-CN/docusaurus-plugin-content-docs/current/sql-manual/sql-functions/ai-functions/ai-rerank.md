---
{
    "title": "AI_RERANK",
    "language": "zh-CN",
    "description": "按候选文档与查询的相关性重新排序，返回文档在原数组中的下标和相关性分数。"
}
---

## 描述

`AI_RERANK` 自 4.2.1 起支持。该函数将查询和候选文档一起发送给重排模型，适合对全文检索或向量检索得到的候选文档重新排序。

## 语法

```sql
AI_RERANK([<resource_name>, ]<query>, <documents>[, <option>])
```

## 参数

| 参数 | 描述 |
| --- | --- |
| `<resource_name>` | 可选，`STRING` 常量。指定在通用模型组中配置了重排模型的 [AI Resource](./overview.md)。省略时使用会话变量 `default_ai_resource` 指定的资源。调用者需要该资源的 `USAGE` 权限。 |
| `<query>` | 查询内容，类型为 `STRING` 或 `JSON`。Doris 将 JSON 值直接传给服务，请使用模型支持的输入格式。 |
| `<documents>` | 候选文档，类型为 `ARRAY<STRING>` 或 `ARRAY<JSON>`。查询和文档可以使用不同的类型。 |
| `<option>` | 可选的[请求参数](./overview.md#option)，自 4.2.1 起支持。必须是常量 JSON 对象。指定或省略资源名称时都可以传入 `JSON` 或字符串字面量。传入非常量或非对象的 JSON 值会报错。 |

### 支持的 Provider

将 `ai.endpoint` 设置为重排接口地址，`ai.model_name` 设置为重排模型名称。

| `ai.provider_type` | 请求与响应 |
| --- | --- |
| `VOYAGEAI` | 从 `data` 读取结果。使用 `top_k` 限制返回数量。 |
| `JINA`、`ZHIPU` | 在请求顶层发送 `query` 和 `documents`，从 `results` 读取结果。 |
| `QWEN` | DashScope 原生接口使用 `input.query` 和 `input.documents`，Doris 将 `option` 的内容放入 `parameters`。在 `option` 中直接填写 `top_n` 等参数。兼容接口地址包含 `/compatible-api/` 或以 `/reranks` 结尾时，Doris 将这些字段放在请求顶层。从 `output.results` 或 `results` 读取结果。 |
| `LOCAL` | 仅支持请求使用 `documents`、响应使用 `results` 的标准格式，例如 vLLM、llama.cpp。 |

## 返回值

返回 `ARRAY<STRUCT<index:INT, relevance_score:DOUBLE>>`，顺序与服务返回的顺序一致。`index` 是文档在**原数组中从 0 开始的下标**。例如，`['a', NULL, 'b']` 中 `'b'` 的下标为 `2`。`relevance_score` 的取值范围由模型决定。

- 任意参数为 SQL `NULL` 时，返回 `NULL`。
- Doris 跳过 `documents` 中的 SQL `NULL` 元素。数组为空或所有元素均为 `NULL` 时，返回 `[]`，无需调用模型。
- 服务返回的下标重复或越界时，函数会报错。每项结果都必须包含有限的数值分数。

## 示例

使用以下本地重排服务，或将接口地址和模型名称替换为实际配置。

```sql
CREATE RESOURCE "local_rerank" PROPERTIES (
    "type" = "ai",
    "ai.provider_type" = "LOCAL",
    "ai.endpoint" = "http://localhost:8000/v1/rerank",
    "ai.model_name" = "BAAI/bge-reranker-v2-m3"
);

SET default_ai_resource = 'local_rerank';
SELECT AI_RERANK('train', ['boat', 'train', 'railway']);
SELECT AI_RERANK('train', ['boat', NULL, 'railway'], '{"top_n":1}');
SELECT AI_RERANK('local_rerank', 'train', ['boat', 'railway'],
                 CAST('{"top_n":1}' AS JSON));
SELECT AI_RERANK(NULL, ['train']), AI_RERANK('train', []),
       AI_RERANK('train', [NULL, NULL]), AI_RERANK('train', ['train'], NULL);
```

使用名为 `qwen_vl_rerank` 的 QWEN 多模态重排资源时，按模型的输入格式传入 JSON 对象。

```sql
SELECT AI_RERANK(
    'qwen_vl_rerank',
    CAST('{"text":"train"}' AS JSON),
    CAST(['{"text":"A train crossing a bridge"}', '{"text":"A boat at sea"}'] AS ARRAY<JSON>),
    '{"top_n":1}'
);
```
