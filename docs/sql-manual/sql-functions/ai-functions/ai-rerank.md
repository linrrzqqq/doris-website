---
{
    "title": "AI_RERANK",
    "language": "en",
    "description": "Rank candidate documents by relevance to a query and return their original indices and scores."
}
---

## Description

Since 4.2.1, `AI_RERANK` sends a query and its candidate documents to a reranking model. Use it to refine a shortlist from full-text or vector search.

## Syntax

```sql
AI_RERANK([<resource_name>, ]<query>, <documents>[, <option>])
```

## Parameters

| Parameter | Description |
| --- | --- |
| `<resource_name>` | Optional constant `STRING`. Names an [AI resource](./overview.md) with a general model group configured for reranking. Defaults to the session variable `default_ai_resource`. Requires `USAGE` on the resource. |
| `<query>` | A `STRING` or `JSON` query. Doris passes JSON values directly to the provider. Use the input format supported by the model. |
| `<documents>` | Candidates of type `ARRAY<STRING>` or `ARRAY<JSON>`. The query and document types can differ. |
| `<option>` | Optional [request parameters](./overview.md#option) (Since 4.2.1). Supply a constant JSON object as `JSON` or a string literal with either resource form. Nonconstant values and non-object JSON values cause an error. |

### Supported providers

Set `ai.endpoint` to the reranking endpoint and `ai.model_name` to the reranking model.

| `ai.provider_type` | Request and response |
| --- | --- |
| `VOYAGEAI` | Reads results from `data`. Use `top_k` to limit the number of results. |
| `JINA`, `ZHIPU` | Sends `query` and `documents` at the top level and reads `results`. |
| `QWEN` | The native DashScope API receives `input.query`, `input.documents` and the contents of `option` in `parameters`. Pass options such as `top_n` directly. For compatible endpoints containing `/compatible-api/` or ending in `/reranks`, Doris sends the fields at the top level. Doris reads `output.results` or `results`. |
| `LOCAL` | Only the standard format with `documents` in the request and `results` in the response is supported, for example with vLLM or llama.cpp. |

## Return Value

Returns `ARRAY<STRUCT<index:INT, relevance_score:DOUBLE>>` in the order returned by the provider. Each `index` is the **zero-based position in the original array**. For example, in `['a', NULL, 'b']`, the index of `'b'` is `2`. The model determines the scale of `relevance_score`.

- If any argument is SQL `NULL`, the result is `NULL`.
- Doris skips SQL `NULL` elements in `documents`. An empty array or an array containing only `NULL` returns `[]` without calling the model.
- A duplicate or out-of-range result index, or a missing or non-finite score, causes an error.

## Examples

Use a local reranking service with the following model and endpoint, or substitute your own settings.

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

With a QWEN multimodal reranking resource named `qwen_vl_rerank`, pass JSON objects in the model's input format.

```sql
SELECT AI_RERANK(
    'qwen_vl_rerank',
    CAST('{"text":"train"}' AS JSON),
    CAST(['{"text":"A train crossing a bridge"}', '{"text":"A boat at sea"}'] AS ARRAY<JSON>),
    '{"top_n":1}'
);
```
