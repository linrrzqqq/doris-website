---
{
    "title": "AI_AGG",
    "language": "zh-CN",
    "description": "根据用户提供的指令，通过大语言模型对特定列进行聚合操作"
}
---

## 描述

根据用户提供的指令，通过大语言模型对特定列进行聚合操作

## 语法

```sql
AI_AGG([<resource_name>, ]<expr>, <instruction>[, <option>])
```

## 参数

<a id="参数说明"></a>

| 参数 | 描述 |
| --- | --- |
| `<resource_name>` | 可选，资源名称为 `STRING` 常量。省略时使用 `default_ai_resource`。 |
| `<expr>` | 要聚合的文本表达式，类型为 `STRING`。 |
| `<instruction>` | 描述每组聚合任务的 `STRING` 常量。 |
| [`<option>`](../ai-functions/overview.md#option) | 可选，自 4.2.1 起支持。必须是常量 JSON 对象，用于每次模型请求。指定 `resource_name` 时支持 `JSON` 或字符串字面量，使用默认资源时必须显式传入 `JSON`。 |

## 返回值

自 4.1.5 起，`AI_AGG` 将模型生成的完整文本作为一个结果返回，包括内容为 JSON 数组的文本。使用 OpenAI Responses 格式时，Doris 跳过 reasoning、tool 等非文本输出，拼接 message 中的 `output_text`。如果响应包含状态，状态必须为 `completed`。响应缺少文本或尚未完成时会报错。

返回类型为 `STRING`，内容为聚合结果。

聚合时跳过 `expr` 中的 `NULL`。所有输入值均为 `NULL`，或传入的 `option` 为 SQL `NULL` 时，返回 `NULL`。

结果为大模型生成，所以返回内容并不固定。

## 示例

<a id="举例"></a>

示例 1：
如下表模拟某个客服工单:
```sql
CREATE TABLE support_tickets (
    ticket_id      BIGINT,
    customer_name  VARCHAR(100),
    subject        VARCHAR(200),
    details        TEXT
)
DUPLICATE KEY(ticket_id)
DISTRIBUTED BY HASH(ticket_id) BUCKETS 5
PROPERTIES (
    "replication_num" = "1"
);

INSERT INTO support_tickets VALUES
(1, 'Alice', 'Login Failure', 'Cannot log in after password reset. Tried clearing cache and different browsers.'),
(2, 'Bob', 'Login Failure', 'Same problem as Alice. Also seeing 502 errors on the SSO page.'),
(3, 'Carol', 'Payment Declined', 'Credit card charged twice but order still shows pending.'),
(4, 'Dave', 'Slow Dashboard', 'Dashboard takes >30 seconds to load since the last release.'),
(5, 'Eve', 'Login Failure', 'Getting redirected back to login after entering 2FA code.');
```

```sql
SET default_ai_resource = 'ai_resource_name';
SELECT AI_AGG(details, 'Summarize the issues.', CAST('{"temperature":0.2}' AS JSON))
FROM support_tickets;
SELECT AI_AGG('ai_resource_name', details, 'Summarize the issues.', '{"temperature":0.2}')
FROM support_tickets;
```

可以通过 `AI_AGG` 总结不同问题类型下客户遇到的问题
```sql
SELECT
    subject,
    AI_AGG(
        'ai_resource_name',
        details,
        'Summarize every ticket detail into one short paragraph of 40 words or less.'
    ) AS ai_summary
FROM support_tickets
GROUP BY subject;
```

```text
+------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| subject          | ai_summary                                                                                                                                                                                                |
+------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Slow Dashboard   | The dashboard loading time has significantly increased to over 30 seconds following the latest release, indicating a potential issue with the recent update.                                              |
| Login Failure    | User experiences login issues, including redirection post-2FA, inability to log in after password reset despite using different browsers and clearing cache, and encountering 502 errors on the SSO page. |
| Payment Declined | The customer's credit card was charged twice, but the order status remains pending, indicating a potential issue with the transaction processing or system update.                                        |
+------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
```

示例 2：
下表模拟了电商平台的用户评价表
```sql
CREATE TABLE product_reviews (
    review_id   BIGINT,
    product_id  BIGINT,
    rating      TINYINT,
    comment     STRING
)
DUPLICATE KEY(review_id)
DISTRIBUTED BY HASH(product_id) BUCKETS 10
PROPERTIES (
    "replication_num" = "1"
);

INSERT INTO product_reviews VALUES
(1, 1001, 5, '鞋子尺码刚好，穿着舒服，颜色也好看，物流很快！'),
(2, 1001, 4, '质量不错，就是鞋底有点硬，需要磨合几天。'),
(3, 1001, 3, '外观和图片一样，但收到时有轻微胶味。'),
(4, 1002, 5, '杯子小巧，出汁快，清洗也方便，上班带着刚好。'),
(5, 1002, 3, '声音有点大，不过能接受，充满电只能榨 5 杯。'),
(6, 1002, 2, '用了两周就充不进电，售后换货流程太慢。'),
(7, 1003, 5, '面料透气不闷热，袖口设计很贴心，UPF50+ 确实晒不黑。'),
(8, 1003, 4, '颜色好看，但拉链有点卡顿，需要用力。'),
(9, 1004, 5, '降噪给力，地铁里也能安静听歌，续航一周充一次。');
```

使用 AI_AGG 总结聚合评价：
```sql
SET default_ai_resource = 'ai_resource_name';
SELECT
    product_id,
    AI_AGG(
        comment,
        '请把多条用户评价总结成一句话，突出买家最关心的优点和缺点，控制在50字以内。'
    ) AS 评价摘要
FROM product_reviews
GROUP BY product_id;
```

```text
+------------+--------------------------------------------------------------------------------------------------------------+
| product_id | 评价摘要                                                                                                     |
+------------+--------------------------------------------------------------------------------------------------------------+
|       1003 | 该产品面料透气、防晒效果好且颜色美观，但拉链使用不顺畅。                                                     |
|       1004 | 用户评价该产品降噪效果好，续航能力强，一周充一次电。                                                         |
|       1001 | 买家普遍认为鞋子穿着舒适、外观好看且物流快，但鞋底偏硬且有轻微胶味。                                         |
|       1002 | 买家认为该榨汁杯小巧便携、出汁快且易清洗，但电池续航短且售后换货流程慢。                                     |
+------------+--------------------------------------------------------------------------------------------------------------+
```
