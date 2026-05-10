# 部署到 Vercel · 5 分钟上线

## 前提

- GitHub 账号（没有去 https://github.com 注册，免费）
- Vercel 账号（直接用 GitHub 登录，免费）

## 步骤

### 1. 把代码推到 GitHub

在终端跑（**xupengcheng708-ux** 换成你的 GitHub 用户名）：

```bash
cd ~/Documents/xugongzi-app-story

# 用 GitHub CLI（推荐，零配置）
gh repo create xugongzi-app-story --public --source=. --remote=origin --push

# 或者手动
# 1. 去 https://github.com/new 创建 repo 名 xugongzi-app-story
# 2. 然后跑：
git remote add origin git@github.com:你的用户名/xugongzi-app-story.git
git push -u origin main
```

### 2. 在 Vercel import

1. 打开 https://vercel.com → 登录（用 GitHub）
2. 点 **Add New Project**
3. 找到 `xugongzi-app-story` repo → **Import**
4. 配置页所有选项保持默认（Vercel 自动识别 Astro）
5. 点 **Deploy**

### 3. 等 30 秒

Vercel 会自动跑 `npm install && npm run build`，build 完发布。

完成后拿到链接：

```
https://xugongzi-app-story-XXXXX.vercel.app
```

可以在 Vercel 后台 Settings → Domains 自定义域名。

## 后续更新

每次本地改完：

```bash
cd ~/Documents/xugongzi-app-story
git add .
git commit -m "更新内容"
git push
```

Vercel 监听到 push，自动重新部署。约 30 秒 - 1 分钟生效。

## 分享给学员

把 Vercel 给的链接发给学员：

```
我做这个 App 的全过程：
https://xugongzi-app-story-XXXXX.vercel.app
```

学员浏览器打开就能看，移动端 PC 都行。
