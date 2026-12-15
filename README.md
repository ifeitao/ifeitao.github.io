# 易飞滔的个人博客 | Todd's Personal Blog

> **墨筹斋（The Ink & Coin Study）** - 记录思考，分享知识

[![Hugo](https://img.shields.io/badge/Hugo-0.172.1-ff4088?style=flat-square&logo=hugo)](https://gohugo.io/)
[![Theme](https://img.shields.io/badge/Theme-Resound-blue?style=flat-square)](https://github.com/ifeitao/hugo-theme-resound)
[![License](https://img.shields.io/badge/License-CC--BY--4.0-green?style=flat-square)](LICENSE)

## 📖 关于本站

这是我的个人博客，使用 Hugo 静态网站生成器和 Resound 主题构建。关注价值投资、学习科学和人工智能。

## 🚀 技术栈

- **静态网站生成器**: [Hugo](https://gohugo.io/)
- **主题**: [Resound](https://github.com/ifeitao/hugo-theme-resound)
- **部署**: GitHub Pages
- **评论系统**: [Giscus](https://giscus.app/)
- **字体**: 默认系统字体，可按页面切换霞鹜文楷、思源宋体、霞鹜新晰黑、得意黑标题与 JetBrains Mono / 霞鹜文楷 Mono 代码字体


## 🛠️ 本地开发

```bash
# 克隆仓库（包含子模块）
git clone --recursive https://github.com/ifeitao/ifeitao.github.io.git
cd ifeitao.github.io.git

# 如果已经克隆，需要初始化子模块
git submodule update --init --recursive

# 启动本地服务器
hugo server -D

# 构建静态文件
hugo --minify

# 校验构建结果（内部链接、term 页、JSON、hreflang）
python3 tools/check_site.py public --base-url https://yifeitao.com/
```

## 🔍 搜索收录与部署

- 站点构建后输出 `/feed.json`（JSON Feed 1.1）与 RSS，并在 head 中声明自动发现链接
- 部署到 GitHub Pages 后，`deploy.yml` 会调用 `tools/indexnow.py` 自动把 sitemap 中的 URL 推送给 IndexNow（Bing 等）；密钥文件位于 `static/<key>.txt`
- 安全相关响应头由主题的 `static/_headers` 提供（在支持该文件的平台上生效）；GitHub Pages 无法自定义响应头，因此 `hugo.toml` 中配置了 `content_security_policy`，在页面中输出 CSP meta 标签
- 外部链接可通过 `python3 tools/check_external_links.py public` 手动巡检

## 📝 内容许可

- **博客内容**（`content/` 目录下的文章）: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh)
- **网站代码**（配置和自定义代码）: MIT License
- **主题**: [Resound Theme](https://github.com/ifeitao/hugo-theme-resound) - MIT License

转载文章请注明出处并保留原文链接。

## 🔗 友情链接

欢迎交换友链！请在 [Issues](https://github.com/ifeitao/ifeitao.github.io/issues) 留言。

## 📧 联系方式

- **个人网站**: [yifeitao.com](https://yifeitao.com)
- **GitHub**: [@ifeitao](https://github.com/ifeitao)
- **邮箱**: [通过博客评论联系]

---

Built with ❤️ using [Hugo](https://gohugo.io/) and [Resound](https://github.com/ifeitao/hugo-theme-resound)
    theme.