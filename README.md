# 开源软件开发课程文档

本项目使用 MkDocs 生成静态技术文档，并通过 GitHub Actions 在代码推送到 main 分支后自动构建并部署到 GitHub Pages（gh-pages 分支）。

## 技术栈

- 文档编写：Markdown
- 静态站点生成：MkDocs + Material 主题
- 持续集成/部署：GitHub Actions
- 托管平台：GitHub Pages

## 目录结构

```
my-docs/
├── docs/
│   ├── index.md
│   ├── about.md
│   ├── guide.md
│   └── api.md
├── .github/
│   └── workflows/
│       └── deploy.yml
├── mkdocs.yml
└── README.md
```

## 网站地址

部署完成后可通过 GitHub Pages 访问（地址见仓库 Pages 设置）。
