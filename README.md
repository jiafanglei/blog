# 拾光

一个简洁的中文个人博客，使用原生 HTML 和 CSS 构建，并通过 GitHub Pages 发布。

## 本地预览

在仓库根目录运行：

```sh
python3 -m http.server 8000
```

然后访问 <http://localhost:8000>。

## 写新文章

1. 在 `posts/` 中复制 `hello-world.html` 并编辑内容。
2. 更新 `index.html` 中的文章列表、日期、摘要和链接。
3. 将改动推送到 `main` 分支。GitHub Actions 会自动发布网站。

站点地址：<https://jiafanglei.github.io/blog/>
