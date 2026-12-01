---
title: 欢迎来到我的博客
date: 2026-12-01 17:00:00
categories: 随笔
tags:
  - Hexo
  - 教程
---

这是第一篇文章，用来说明这个博客怎么用。看到它说明 Hexo + Butterfly 已经跑起来了，之后可以把它删掉或者改成真正的内容。

## 怎么写文章

在 `source/_posts` 目录下新建 Markdown 文件，或者在项目根目录运行：

```bash
npx hexo new "文章标题"
```

然后在生成的文件里写正文，保存后刷新浏览器就能看到。

## 数学公式

Butterfly 支持 KaTeX，行内公式写成 `$...$`，比如 $E = mc^2$；独立成行的公式用 `$$...$$`：

$$
P = \frac{EU}{X_d}\sin\delta
$$

## 代码块

```python
def hello(name):
    print(f"Hello, {name}!")

hello("ZJU")
```

## 下一步

- 把首页标题、作者改成你自己的（`_config.yml`）
- 把主题色、头像、背景图换成喜欢的（`_config.butterfly.yml`）
- 写完后执行 `npx hexo generate`，再把 `public/` 发布到 GitHub Pages
