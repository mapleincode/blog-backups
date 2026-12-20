<!--
 * @Author: maple
 * @Date: 2019-04-29 18:05:34
 * @LastEditors: maple
 * @LastEditTime: 2020-02-15 17:16:29
 -->
# blog-backups

个人博客（Hexo 6.3 + archer 主题）的源文件备份仓库，属私有数据仓库。

## 目录内容

```
├── _config.yml            # Hexo 主配置（站点信息、部署配置等）
├── _config.landscape.yml  # 备用主题配置
├── _config.theme.bak.yml  # 主题配置备份
├── package.json           # Hexo 及插件依赖（sitemap、git deployer、wordcount 等）
├── scaffolds/             # 文章模板（draft / page / post）
├── source/                # 站点源文件
│   ├── _posts/            # 博客文章，按年份目录存放（2019–2026）
│   ├── assets/            # 文章附件资源
│   ├── CNAME              # 自定义域名
│   └── ...                # 头像、favicon、站点验证文件、测速脚本等
├── themes/archer/         # 当前使用的 archer 主题（含本地修改）
├── db.json                # Hexo 生成的缓存数据
└── public/                # hexo generate 生成的静态产物
```

## 用途与注意事项

- 本仓库以**备份**为主：`source/_posts` 与主题本地修改是核心资产；`db.json`、`public/` 为生成产物，可随时重建。
- 恢复/本地预览：`npm install`（或 yarn）后 `npx hexo server`；生成静态站 `npx hexo generate`；部署 `npx hexo deploy`（部署目标见 `_config.yml`）。
- `_config.yml` 等配置可能含部署仓库地址等信息，仓库须保持私有；不要向其中写入密码/token 等凭据，也不要在文档中引用。
- 远程：origin 同时推送 `git.vvcat.cn:private-data/blog-backups` 与 `github.com:mapleincode/blog-backups`（均为私有用途，勿公开）。