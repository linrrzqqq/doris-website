---
{
    "title": "AI_MASK",
    "language": "zh-CN",
    "description": "用于掩盖（mask）文本中与指定标签相关的敏感信息"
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

用于掩盖（mask）文本中与指定标签相关的敏感信息

## 语法


```sql
AI_MASK([<resource_name>, ]<text>, <labels>[, <option>])
```

## 参数

| 参数 | 描述 |
| ---------- | -------- |
| `<resource_name>` | 可选，资源名称为 `STRING` 常量。省略时使用 `default_ai_resource`。 |
| `<text>` | 可能包含敏感信息的文本，类型为 `STRING`。 |
| `<labels>` | 需要脱敏的标签数组，类型为 `ARRAY<STRING>`，例如 `ARRAY('name', 'phone', 'email')`。 |
| [`<option>`](./overview.md#option) | 可选，自 4.2.1 起支持。必须是常量 JSON 对象。指定或省略 `resource_name` 时均可传入 `JSON` 或字符串字面量。 |

## 返回值

返回类型为 `STRING`，文本中的敏感信息替换为 `[MASKED]`。

当输入有值为 NULL 时返回 NULL

结果为大模型生成，所以返回内容并不固定

## 示例

```sql
SELECT AI_MASK('resource_name', 'Contact Alice.', ['name'], CAST('{"temperature":0.2}' AS JSON));
```

```sql
SET default_ai_resource = 'resource_name';
SELECT AI_MASK('Wccccat is a 20-year-old Doris community contributor.', ['name', 'age']) AS Result;
```
```text
+-----------------------------------------------------+
| Result                                              |
+-----------------------------------------------------+
| [MASKED] is a [MASKED] Doris community contributor. |
+-----------------------------------------------------+
```

```sql
SELECT AI_MASK('resource_name', 'My email is rarity@example.com and my phone is 123-456-7890',
                ['email', 'phone_num']) AS RESULT
```

```text
+-----------------------------------------------+
| RESULT                                        |
+-----------------------------------------------+
| My email is [MASKED] and my phone is [MASKED] |
+-----------------------------------------------+
```
