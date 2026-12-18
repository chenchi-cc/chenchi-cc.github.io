---
layout: wiki
title: 中文技术笔记排版约定
categories: Copywriting
description: 这个博客里中英文混排、代码、数据和链接的写法。
keywords: 中文排版, 技术写作, Markdown
---

写一篇数仓笔记时，正文里常常同时出现中文、SQL、表名和一串数字。下面用本站的例子说明怎样让读者看得懂，也能直接复制代码。

## 中英文与数字

- 中文和英文单词之间留一个半角空格，例如“使用 Spark SQL 统计每日活跃用户数”。
- 中文和数字之间留空格，例如“按最近 30 天的分区回溯”。
- 百分号紧跟数字，例如“耗时降低了 20%”。统一单位后再比较两个数，例如“从 50 分钟缩短到 40 分钟”。
- 专有名词沿用原本的大小写，例如 GitHub、ClickHouse、MySQL 和 Spring AI。

## 标点和代码

中文段落用全角标点，标点前后不额外加空格。命令、配置项和 SQL 用半角字符，保留原本的大小写和下划线。

行内写字段名可以用 `user_id`，连续多行的语句使用带语言标记的代码块。

```sql
SELECT event_date, COUNT(DISTINCT user_id) AS active_users
FROM login_events
GROUP BY event_date;
```

示例按天对登录用户去重。把统计粒度、过滤条件和去重字段写在代码旁边，读者才能判断这段查询是否符合自己的业务口径。

## 标题和链接

标题点出具体问题，例如“如何排查 Spark SQL 的数据倾斜”。链接文字写明目的地，例如[我的技术笔记]({% post_url 2025-06-23-technology-summary %})和[算法练习]({% post_url 2025-06-20-algorithm-summary %})。

本站文章按日期归档，站内引用可以使用 Jekyll 的 `post_url`。常用的列表、表格、图片和链接语法见 [Markdown 速查]({{ '/wiki/markdown/' | relative_url }})。
