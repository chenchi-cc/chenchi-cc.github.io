---
layout: post
title: 一份简明的 Markdown 笔记与教程
categories: Markdown
description: 一份简明的 Markdown 笔记与教程
keywords: Markdown, VSCode
---

这篇笔记用博客文章、GitHub 项目和数据开发中的例子，演示 Markdown 的常用写法。每个例子都可以在源文件里对照查看。

[查看这篇文章的 Markdown 源文件](https://github.com/chenchi-cc/chenchi-cc.github.io/blob/master/_posts/2025-01-01-markdown-intro.md) · [常用语法速查]({{ '/wiki/markdown/' | relative_url }})

**目录**

* TOC
{:toc}

## 背景

### 优点

1. 专注于文字内容；

2. 纯文本，易读易写，可以方便地纳入版本控制；

3. 语法简单，没有什么学习成本，能轻松在码字的同时做出美观大方的排版。

### 使用场景

* 各类代码托管平台

    主流的代码托管平台，如 GitHub、GitLab、BitBucket、Coding、Gitee 等等，都支持 Markdown 语法，很多开源项目的 README、开发文档、帮助文档、Wiki 等都用 Markdown 写作。

* 技术社区和写作平台

    StackOverflow、CSDN、掘金、简书、GitBook、有道云笔记

* 论坛

    V2EX、光谷社区

各平台使用的 Markdown 解析器和扩展语法有所不同。写好表格、公式或流程图后，可以在发布平台上预览一次。

### 编辑工具

理论上任何一款文本编辑器都能用于编辑 Markdown 文档，它们分别提供了不同程度的语法高亮、预览等功能，以下只是列举其中一部分，选择自己称手的即可。

* 现代编辑器

    VSCode / Atom

* 传统编辑器

    Vim / Emacs / Sublime Text / Notepad++

* IDE 自带编辑器

    IntelliJ IDEA / Android Studio / WebStorm

* 专用编辑器

    Ulysses / Mou / Typora / Markpad

* 在线编辑器

    各种支持 Markdown 的网站都提供了在线编辑器

## 语法

### 标题

**Markdown：**

```
# atx-style 一级标题

## 二级标题

###### 六级标题

Setext-style 一级标题
===

二级标题
---
```

**预览效果：**

> # atx-style 一级标题
> 
> ## 二级标题
> 
> ###### 六级标题
>
> Setext-style 一级标题
> ===
>
> 二级标题
> ---

**对应 HTML：**

```html
<h1>atx-style 一级标题</h1>

<h2>二级标题</h2>

<h6>六级标题</h6>

<h1>Setext-style 一级标题</h1>

<h2>二级标题</h2>
```

### 段落

中间没有空行的连续不断的几行文字被视为一个段落。

**Markdown：**

```
白日依山尽，

黄河入海流。
（句号后面没空格）

欲穷千里目，

更上一层楼。  
（句号后面有俩空格）
```

**预览效果：**

白日依山尽，

黄河入海流。
（句号后面没空格）

欲穷千里目，

更上一层楼。  
（句号后面有俩空格）

**对应 HTML：**

```html
<p>白日依山尽，</p>

<p>黄河入海流。
（句号后面没有空格）</p>

<p>欲穷千里目，</p>

<p>
  更上一层楼。
  <br>
  （句号后面有俩空格）
</p>
```

### 行内格式

对段落或者部分文本的强调效果。

**Markdown：**

```
后面俩字**加黑**

后面俩字*斜体*
```

**预览效果：**

后面俩字**加黑**

后面俩字*斜体*

**对应 HTML：**

```html
<p>
  后面俩字
  <strong>加黑</strong>
</p>
<p>
  后面俩字
  <em>斜体</em>
</p>
```

### 引用块

**Markdown：**

```
> 引用块段落一。
>
> 引用块段落二。
>> 内嵌引用块段落一。
>
> ### 引用块内的标题
```

**预览效果：**

> 引用块段落一。
>
> 引用块段落二。
>
> > 内嵌引用块段落一。
>
> ### 引用块内的标题

**对应 HTML：**

```html
<blockquote>
  <p>引用块段落一。</p>
  <p>引用块段落二。</p>
  <blockquote>
    <p>内嵌引用块段落一。</p>
  </blockquote>
  <h3 id="引用块内的标题">引用块内的标题</h3>
</blockquote>
```

### 超链接

Markdown 支持行内式链接和引用式链接。

**Markdown：**

```
行内式 [博客](https://chenchi-cc.github.io/ "我的个人博客") 链接，带 title。

行内式 [GitHub](https://github.com/chenchi-cc) 链接。

引用式 [博客][1] 链接。

引用式 [GitHub][2] 链接，带 title。

[1]: https://chenchi-cc.github.io/
[2]: https://github.com/chenchi-cc "我的 GitHub 主页"
```

**预览效果：**

行内式 [博客](https://chenchi-cc.github.io/ "我的个人博客") 链接，带 title。

行内式 [GitHub](https://github.com/chenchi-cc) 链接。

引用式 [博客][1] 链接。

引用式 [GitHub][2] 链接，带 title。

[1]: https://chenchi-cc.github.io/
[2]: https://github.com/chenchi-cc "我的 GitHub 主页"

**对应 HTML：**

```html
<p>行内式 <a href="https://chenchi-cc.github.io/" title="我的个人博客">博客</a> 链接，带 title。</p>

<p>行内式 <a href="https://github.com/chenchi-cc">GitHub</a> 链接。</p>

<p>引用式 <a href="https://chenchi-cc.github.io/">博客</a> 链接。</p>

<p>引用式 <a href="https://github.com/chenchi-cc" title="我的 GitHub 主页">GitHub</a> 链接，带 title。</p>
```

### 图片

在超链接的写法前加一个 `!`，就是引用图片的方法。

**Markdown：**

```
![Alt text](https://chenchi-cc.github.io/favicon.ico "favicon")
```

**预览效果：**

![Alt text](https://chenchi-cc.github.io/favicon.ico "favicon")

**对应 HTML：**

```html
<img src="https://chenchi-cc.github.io/favicon.ico" alt="Alt text" title="favicon">
```

### 列表

包括有序列表和无序列表。

**Markdown：**

```
- 苹果
- 葡萄
- 榴莲

1. 苹果
2. 葡萄
3. 榴莲
```

**预览效果：**

- 苹果
- 葡萄
- 榴莲

1. 苹果
2. 葡萄
3. 榴莲

**对应 HTML：**

```html
<ul>
  <li>苹果</li>
  <li>葡萄</li>
  <li>榴莲</li>
</ul>
<ol>
  <li>苹果</li>
  <li>葡萄</li>
  <li>榴莲</li>
</ol>
```

其中无序列表的标记可以使用 `+`、`-` 或 `*`，有序列表前的数字可以是乱序的。

### 代码块

支持行内代码和代码块。

**Markdown：**

    Android 里使用 `TextUtils` 类的 `isEmpty` 方法来判断字符串是否为空。

    ```java
    if (TextUtils.isEmpty(text)) {
        return null;
    }
    ```

**预览效果：**

Android 里使用 `TextUtils` 类的 `isEmpty` 方法来判断字符串是否为空。

```java
if (TextUtils.isEmpty(text)) {
    return null;
}
```

**对应 HTML：**

```html
<p>Android 里使用 <code>TextUtils</code> 类的 <code>isEmpty</code> 方法来判断字符串是否为空。</p>

<div class="highlight highlight-source-java"><pre><span class="pl-k">if</span> (<span class="pl-smi">TextUtils</span><span class="pl-k">.</span>isEmpty(text)) {
    <span class="pl-k">return</span> <span class="pl-c1">null</span>;
}</pre></div>
```

上例中的语言标记 `java` 可选填，可用于在编辑器和渲染后的效果里添加语法高亮。

块式代码也可以对整个代码段缩进四个空格，或一个 Tab 来实现。

### 水平分割线

使用一个单独行里的三个或以上 `*`、`-` 来生产一条水平分割线，它们之间可以有空格。

**Markdown：**

```
***

-----

- - -
```

**预览效果：**

***

-----

- - -

**对应 HTML：**

```
<hr />

<hr />

<hr />
```

### 嵌入 HTML

Markdown 标记语言的目的不是替代 HTML，也不是发明一种更便捷的插入 HTML 标签的方式。它对应的只是 HTML 标签的一个很小的子集。

对于那些没有办法用 Markdown 语法来对应的 HTML 标签，直接使用 HTML 来写就好了。

## 扩展语法

本节的内容是介绍一些受到广泛支持的 Markdown 扩展语法。

### 表格

**Markdown：**

    | 编号  | 任务（左） | 耗时（右） | 状态（中） |
    | ----- | :--------  | ---------: | :------:   |
    | 0     | 数据同步   | 28 秒      | 成功         |
    | 1     | 指标汇总   | 29 秒      | 成功         |

**预览效果：**

| 编号  | 任务（左） | 耗时（右） | 状态（中） |
| ----- | :--------  | ---------: | :------:   |
| 0     | 数据同步   | 28 秒      | 成功         |
| 1     | 指标汇总   | 29 秒      | 成功         |

**对应 HTML：**

```html
<table>
  <thead>
    <tr>
      <th>编号</th>
      <th align="left">任务（左）</th>
      <th align="right">耗时（右）</th>
      <th align="center">状态（中）</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>0</td>
      <td align="left">数据同步</td>
      <td align="right">28 秒</td>
      <td align="center">成功</td>
    </tr>
    <tr>
      <td>1</td>
      <td align="left">指标汇总</td>
      <td align="right">29 秒</td>
      <td align="center">成功</td>
    </tr>
  </tbody>
</table>
```

### 任务列表

在 GitHub / GitLab 里有较好的支持。

**Markdown：**

```
- [x] 洗碗
- [ ] 清洗油烟机
- [ ] 拖地
```

**预览效果：**

- [x] 洗碗
- [ ] 清洗油烟机
- [ ] 拖地

**对应 HTML：**

```html
<ul class="contains-task-list">
  <li class="task-list-item"><input type="checkbox" id="" disabled="" class="task-list-item-checkbox" checked=""> 洗碗</li>
  <li class="task-list-item"><input type="checkbox" id="" disabled="" class="task-list-item-checkbox"> 清洗油烟机</li>
  <li class="task-list-item"><input type="checkbox" id="" disabled="" class="task-list-item-checkbox"> 拖地</li>
</ul>
```

### 删除线

**Markdown：**

```
后面三个字打上~~删除线~~。
```

**预览效果：**

后面三个字打上~~删除线~~。

**对应 HTML：**

```html
<p>后面三个字打上<del>删除线</del>。</p>
```

### 自动链接

自动链接扩展，即：当识别到 URL，或用 `<`、`>` 包括的 URL 时，会自动为其生成 `a` 标签。

**Markdown：**

```
https://github.com

<chenchi.darren@gmail.com>
```

**预览效果：**

https://github.com

<chenchi.darren@gmail.com>

**对应 HTML：**

```html
<p><a href="https://github.com">https://github.com</a></p>

<p><a href="mailto:chenchi.darren@gmail.com">chenchi.darren@gmail.com</a></p>
```

### emoji

以 GitHub Pages 为例。

**Markdown：**

```
:camel: :blush: :smile:
```

**预览效果：**

:camel: :blush: :smile:

**对应 HTML：**

```html
<p>
  <img class="emoji" title=":camel:" alt=":camel:" src="https://assets-cdn.github.com/images/icons/emoji/unicode/1f42b.png" height="20" width="20">
  <img class="emoji" title=":blush:" alt=":blush:" src="https://assets-cdn.github.com/images/icons/emoji/unicode/1f60a.png" height="20" width="20">
  <img class="emoji" title=":smile:" alt=":smile:" src="https://assets-cdn.github.com/images/icons/emoji/unicode/1f604.png" height="20" width="20">
</p>
```

## 图表和公式

本站的 [Markdown 维基]({{ '/wiki/markdown/' | relative_url }}) 演示了流程图、时序图和公式。给文章启用相应的渲染脚本后，可以直接在正文里写图表。

### 从数据源到报表

例如，在文章头部设置 `mermaid: true`，再用下面的片段描述一条离线数据链路。

```html
<div class="mermaid">
graph LR
  A[业务日志] --> B[离线明细表]
  B --> C[按天汇总]
  C --> D[数据报表]
</div>
```

### 插入数学公式

文章头部设置 `mathjax: true` 后，可以用 LaTeX 记录计算公式。例如，下面的表达式表示一组数的算术平均值。

```tex
$$\bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i$$
```

## 参考

* [GitHub Flavored Markdown 规范](https://github.github.com/gfm/)
* [本站的中文技术笔记排版约定]({{ '/wiki/chinese-copywriting-guidelines/' | relative_url }})
