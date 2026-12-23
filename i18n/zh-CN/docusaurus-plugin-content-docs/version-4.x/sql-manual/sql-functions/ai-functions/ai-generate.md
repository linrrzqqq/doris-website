---
{
    "title": "AI_GENERATE",
    "language": "zh-CN",
    "description": "基于输入的提示文本生成响应内容"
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

基于输入的提示文本生成响应内容

## 语法


```sql
AI_GENERATE([<resource_name>, ]<prompt>[, <option>])
```

## 参数

| 参数 | 描述 |
| ---------- | -------- |
| `<resource_name>` | 可选，资源名称为 `STRING` 常量。省略时使用 `default_ai_resource`。 |
| `<prompt>` | 指导模型生成内容的提示文本，类型为 `STRING`。 |
| [`<option>`](./overview.md#option) | 可选，自 4.2.1 起支持。必须是常量 JSON 对象。指定 `resource_name` 时支持 `JSON` 或字符串字面量，使用默认资源时必须显式传入 `JSON`。 |

## 返回值

返回类型为 `STRING`，内容为根据提示生成的文本。

当输入有值为 NULL 时返回 NULL

结果为大模型生成，所以返回内容并不固定

## 示例

```sql
SET default_ai_resource = 'resource_name';
SELECT AI_GENERATE('Describe Apache Doris.', CAST('{"temperature":0.2}' AS JSON));
SELECT AI_GENERATE('resource_name', 'Describe Apache Doris.', '{"temperature":0.2}');
SELECT AI_GENERATE('Describe Apache Doris.', CAST(NULL AS JSON));
```

```sql
SET default_ai_resource = 'resource_name';
SELECT AI_GENERATE('Describe Apache Doris in a few words') AS Result;
```
```text
+---------------------------------------------------------+
| Result                                                  |
+---------------------------------------------------------+
| "Apache Doris is a fast, real-time analytics database." |
+---------------------------------------------------------+
```

```sql
SELECT AI_GENERATE('resource_name', 'What is the fouding time of Apache Doris? Return only the date.') AS Result;
```
```text
+--------+
| Result |
+--------+
| 2017   |
+--------+
```
