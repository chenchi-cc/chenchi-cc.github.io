---
layout: page
title: 关于我
description: 陈驰（DarrenChan），在上海从事游戏数据仓库开发，记录工作中的技术实践与生活。
keywords: DarrenChan, 陈驰, chenchi-cc, 新宇, 数据仓库
comments: true
menu: 关于
permalink: /about/
---

我是陈驰（DarrenChan），在鹰角网络大家叫我「新宇」。我本科就读于东北大学，硕士就读于国防科技大学，学的都是计算机。

我在上海做游戏数据仓库开发，把数据治理、离线数仓和实时计算的实践整理在了[项目笔记]({% post_url 2025-08-20-resume-projects %})里。[《写给新宇的信》]({% post_url blog/2026-12-17-letter-to-xinyu %})记录了我从北京来到上海的半年，也讲了「新宇」这个名字的来历。

喜欢刷算法题，喜欢折腾技术，仰慕「编码的艺术」。

坚信勤能补拙，坚信和而不同，信奉「技术改变世界」。

做人要有梦想，万一实现了呢？

自勉的三句话：
- 自我价值清晰认知，你的核心卖点是什么？
- 你自己取得的成绩是平台成就的，还是通过能力得来的？
- 是否有破圈心态，是否已成为复合型人才，是否有敢于换工作换行业的底气和能力？

目标：致力于成为精通大数据、后台开发和算法的全栈架构师

## 联系

{% for website in site.data.social %}
* {{ website.sitename }}：[@{{ website.name }}]({{ website.url }})
{% endfor %}
* [给我发邮件](mailto:{{ site.email }})

## 技术栈

{% for category in site.data.skills %}
### {{ category.name }}
<div class="btn-inline">
{% for keyword in category.keywords %}
<button class="btn btn-outline" type="button">{{ keyword }}</button>
{% endfor %}
</div>
{% endfor %}
