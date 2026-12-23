---
{
    "title": "AI_CLASSIFY",
    "language": "zh-CN",
    "description": "用于将文本分类到指定的标签集合中"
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

用于将文本分类到指定的标签集合中

## 语法


```sql
AI_CLASSIFY([<resource_name>, ]<text>, <labels>[, <option>])
```

## 参数

| 参数 | 描述 |
| ---------- | -------- |
| `<resource_name>` | 可选，资源名称为 `STRING` 常量。省略时使用 `default_ai_resource`。 |
| `<text>` | 需要分类的文本，类型为 `STRING`。 |
| `<labels>` | 分类标签数组，类型为 `ARRAY<STRING>`。 |
| [`<option>`](./overview.md#option) | 可选，自 4.2.1 起支持。必须是常量 JSON 对象。指定或省略 `resource_name` 时均可传入 `JSON` 或字符串字面量。 |

## 返回值

返回类型为 `STRING`，表示与文本最匹配的单个标签。

当输入有值为 NULL 时返回 NULL

结果为大模型生成，所以返回内容并不固定

## 示例

```sql
SET default_ai_resource = 'resource_name';
SELECT AI_CLASSIFY('My order is late.', ['shipping', 'billing'], '{"temperature":0.2}');
```

```sql
SET default_ai_resource = 'resource_name';
SELECT AI_CLASSIFY('Apache Doris is a databases system.', ['usage', 'introduce']) AS Result;
```
```text
+-----------+
| Result    |
+-----------+
| introduce |
+-----------+
```

```sql
SELECT AI_CLASSIFY('resource_name', 'Apache Doris is developing rapidly.', ['science', 'sport']) AS Result;
```
```text
+---------+
| Result  |
+---------+
| science |
+---------+
```
