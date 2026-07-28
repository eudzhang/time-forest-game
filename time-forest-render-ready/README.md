# 时光森林

一个基于 WebGL/Three.js 构建的静态 3D 网页游戏。

## 本地预览

不要直接双击 `index.html`，请通过本地 HTTP 服务运行：

```bash
python -m http.server 4173
```

然后访问 `http://localhost:4173`。

## Render 部署设置

- Service Type: Static Site
- Branch: main
- Build Command: `echo "Static site - no build required"`
- Publish Directory: `.`

项目中的资源路径使用 `/assets`、`/audio` 和 `/models`，因此这些目录必须和 `index.html` 一起位于发布目录根部。
