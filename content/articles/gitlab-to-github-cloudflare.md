+++
title = 'GitLab 账号过期后，我把 Hugo 博客迁移到了 GitHub + Cloudflare Pages'
date = 2026-12-15T13:15:00+08:00
draft = false
tags = ['Hugo', 'GitHub', 'Cloudflare', 'GitLab']
+++

### 起因：GitLab 不再服务中国大陆账号

我的博客是 Hugo 搭的，源码放在 GitLab，部署在 Cloudflare Pages，靠 GitLab 仓库自动构建。后来收到 Google Search Console 的邮件，说博客一堆页面 404，我才想起来去看源码，结果发现：GitLab 登录账号忘了。

查了邮箱才知道，GitLab 从 2026 年 8 月开始就发邮件通知：中国大陆、香港、澳门的 GitLab.com 账号要迁移到极狐 GitLab，截止日期是 10 月 19 日，逾期账号直接删除。我一封都没看，完美错过。

好在源码在本地还有一份，`D:\Hugo\Sites\dream-scape`。这是这次迁移能成功的前提，也是第一个教训：**源码一定要在本地留一份完整的，包括 `.git` 目录，云端仓库说没就没。**

### 第一步：源码推到 GitHub

在 GitHub 建了新仓库 `dream-scape`，本地改 remote 推送，结果被拒：

```
! [rejected] master -> master (non-fast-forward)
```

原因是建仓库时勾了自动生成 README，GitHub 上先有了一个初始提交，本地 master 和远程不是一条历史线。处理办法是先 `git fetch` 看清远程有什么，确认只是初始文件后合并再推，不要上来就 `--force`。

还有一个坑：GitHub 默认分支是 `main`，而我的博客源码在 `master`。后面连 Cloudflare 时如果选错分支，部署的就是个空壳。建议直接把默认分支改成 master，省心。

### 第二步：Cloudflare Pages 新建项目

旧的 Pages 项目连的是已删除的 GitLab 仓库，自动部署链已经断了，但已部署的版本还在托管，所以博客一直能打开。Cloudflare 不支持给已有项目换仓库，官方建议是新建项目。

新建 Pages 项目，连接 GitHub 仓库，生产分支选 `master`，框架预设选 Hugo，构建命令 `hugo --gc --minify`，输出目录 `public`。

第一次构建直接失败：

```
Error: failed to create config: unknown output format "redir" for kind "home"
ERROR deprecated: site config key paginate was deprecated in Hugo v0.128.0 and subsequently removed.
```

我的博客配置是老版本 Hugo 的写法，新版 Hugo 把 `paginate` 配置项移除了，主题用的 `redir` 输出格式也不认。两个选择：改配置适配新版，或者把 Hugo 版本固定回旧版。我选了后者，在 Pages 项目的环境变量里加：

```
HUGO_VERSION = 0.127.0
```

构建立刻通过。**老项目迁移时，先固定工具版本让它跑起来，升级是后面的事，不要在迁移的同时升级。**

### 第三步：文章少了三篇，draft 的锅

新项目部署成功，预览地址打开一看，文章从 9 篇变成 7 篇，少了 Grafana 和 K8s 两篇，杂谈里还少了一篇岳阳楼记。

查了一圈，文件都在仓库里，是这三篇的 front matter 里写着 `draft = true`。Hugo 默认不构建草稿。以前旧站能显示，是因为我本地构建时带了草稿参数，或者直接把本地构建好的 `public/` 提交上去部署的——旧 Pages 项目的构建命令是空的，也印证了这一点。

把三篇的 `draft` 改成 `false` 重新提交，文章齐了。教训：**新建文章时 Hugo 默认 `draft = true`，发布前一定检查；靠本地构建产物部署会掩盖这个问题，换个环境就暴露。**

### 第四步：切换域名

预览确认内容和旧站一致后，把自定义域名 `cshblog.xyz` 从旧项目解绑，绑到新项目。Cloudflare 同账户内切换，DNS 自动更新成 CNAME 指向新项目的 `pages.dev` 地址，状态显示「正在初始化」，几分钟后正式域名恢复正常。旧项目没删，留着当备份。

### 还没解决的问题

迁移完还有一堆 404 没修：54 张文章图片和 favicon 全部 404。原因是仓库的 `static/` 目录里根本没有 `images/` 文件夹和图标文件——Hugo 会把 `static/` 的内容原样复制到站点根目录，文章里引用的 `/images/xxx.png` 需要 `static/images/xxx.png` 才行。图片大概率在本地某个没提交的目录里，或者被 `.gitignore` 挡了，下一步处理。

### 总结

1. 源码本地留完整备份，云端账号会过期、会删号
2. 迁移和升级分开做，先固定版本跑起来
3. `draft = true` 是 Hugo 新文章的默认状态，发布前检查
4. 不要只提交构建产物 `public/`，源码和静态资源要完整进仓库
5. 平台的重要邮件要看，GitLab 发了四封，我一封没打开

现在博客的链路是：本地写文章 → 推 GitHub master → Cloudflare Pages 自动构建部署。比以前还顺手一点。
