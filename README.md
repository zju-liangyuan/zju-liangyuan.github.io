# 我的小博客

线上地址：<https://zju-liangyuan.github.io/>

技术栈：Hexo 8 + Butterfly 5.7.3（主题 commit `32a9cc7`）

## 仓库分支说明

- **main**：Hexo 生成的静态网页，`npx hexo deploy` 自动推送，GitHub Pages 从这里发布
- **source**：博客源码（配置、Markdown 文章、主题），用于备份和换电脑恢复

## 本地位置

```
D:\tools\hexo-blog
```

## 常用命令

在项目根目录执行：

```bash
npx hexo server     # 本地预览 http://localhost:4000
npx hexo new "标题"  # 新建文章（在 source/_posts 下生成 md）
npx hexo clean
npx hexo generate
npx hexo deploy     # 生成并发布到线上
```

## 修改网站

- 站点标题、作者、网址：`_config.yml`
- 主题外观（菜单、颜色、搜索、公式）：`_config.butterfly.yml`
- 文章：`source/_posts/*.md`

## 换电脑恢复

```bash
git clone -b source https://github.com/zju-liangyuan/zju-liangyuan.github.io.git blog
cd blog
npm install --registry=https://registry.npmmirror.com
npx hexo server
```

主题文件已包含在仓库中；若需更新主题，删除 `themes/butterfly` 后重新克隆：
<https://github.com/jerryc127/hexo-theme-butterfly>
