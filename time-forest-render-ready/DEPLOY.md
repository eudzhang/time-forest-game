# 使用 GitHub 部署到 Render

## 1. 推送到 GitHub

先在 GitHub 创建一个空仓库，不要勾选 README、.gitignore 或 License。

在本目录打开终端：

```bash
git init -b main
git add .
git commit -m "Initial deploy"
git remote add origin https://github.com/你的用户名/time-forest.git
git push -u origin main
```

## 2. 在 Render 创建静态站点

1. 登录 Render。
2. 选择 **New > Static Site**。
3. 连接 GitHub，并选择刚创建的仓库。
4. 填写：
   - Branch: `main`
   - Root Directory: 留空
   - Build Command: `echo "Static site - no build required"`
   - Publish Directory: `.`
5. 点击 **Create Static Site**。

## 3. 后续更新

```bash
git add .
git commit -m "Update game"
git push
```

Render 会根据已连接的 `main` 分支自动重新部署。
