---
{
    "title": "AI_FILTER",
    "language": "zh-CN",
    "description": "根据给定条件对文本进行过滤"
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

根据给定条件对文本进行过滤

## 语法

```sql
AI_FILTER([<resource_name>, ]<text>[, <option>])
```

## 参数

| 参数 | 描述 |
| ---------- | -------- |
| `<resource_name>` | 可选，资源名称为 `STRING` 常量。省略时使用 `default_ai_resource`。 |
| `<text>` | 包含判断条件的文本，类型为 `STRING`。 |
| [`<option>`](./overview.md#option) | 可选，自 4.2.1 起支持。必须是常量 JSON 对象。指定 `resource_name` 时支持 `JSON` 或字符串字面量，使用默认资源时必须显式传入 `JSON`。 |

## 返回值

返回类型为 `BOOLEAN`，表示条件是否成立。

当输入有值为 NULL 时返回 NULL

结果为大模型生成，所以返回内容并不固定

## 示例

```sql
SELECT AI_FILTER('resource_name', 'Is Paris in France?', '{"temperature":0.2}');
```

假设我有如下表，代表某家快递公司收到的评论：
```sql
CREATE TABLE user_comments (
    id      INT,
    comment VARCHAR(500)
) DUPLICATE KEY(id)
DISTRIBUTED BY HASH(id) BUCKETS 10
PROPERTIES (
    "replication_num" = "1"
);
```

当我想查询其中的好评时可以
```sql
SELECT id, comment FROM user_comments
WHERE  AI_FILTER('resource_name', CONCAT('This is a positive comment: ', comment));
```

结果大致如下：
```text
+------+--------------------------------------------+
| id   | comment                                    |
+------+--------------------------------------------+
|    1 | Absolutely fantastic, highly recommend it. |
|    3 | This product is amazing and I love it.     |
+------+--------------------------------------------+
```
