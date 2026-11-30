<div align="center">

# <img src="docs/static/logo.svg" width="45" align="center"> Save Any Bot

> **把 Telegram 上的文件转存到多种存储端**

> [!NOTE]
> 本仓库是 [krau/SaveAny-Bot](https://github.com/krau/SaveAny-Bot) 的个人二开 fork, 增强: **发推文链接 → 自动以最高画质下载视频到 NAS 本地目录**
> - 多级解析兜底链 (fxtwitter → getxbot 插件 → yt-dlp+cookies)
> - 断点续传 + 下载完整性校验 (Range 请求, 字节数不符自动重试)
> - 按"昵称(@handle)_推文内容"生成可读文件名
> - yt-dlp 新增 `cookies_file` / `fallback` / `path` 配置
>
> Docker 镜像: `ghcr.io/taffyblog/saveany-bot:latest` (每次 push 到 main 由 GitHub Actions 自动构建). 部署见 [DEPLOY.md](./DEPLOY.md).

[![Build Status](https://img.shields.io/github/actions/workflow/status/TaffyBlog/SaveAny-Bot/docker.yml?label=build)](https://github.com/TaffyBlog/SaveAny-Bot/actions/workflows/docker.yml)
[![Stars](https://img.shields.io/github/stars/TaffyBlog/SaveAny-Bot?style=flat)](https://github.com/TaffyBlog/SaveAny-Bot/stargazers)
[![Issues](https://img.shields.io/github/issues/TaffyBlog/SaveAny-Bot)](https://github.com/TaffyBlog/SaveAny-Bot/issues)
[![License](https://img.shields.io/github/license/TaffyBlog/SaveAny-Bot)](./LICENSE)

</div>

## 特性

- 支持文档、视频、图片、贴纸及 [Telegraph](https://telegra.ph/) 图集
- 支持转存受限频道中禁止转发与保存的内容
- 批量下载
- 流式传输
- 多用户支持
- 基于规则自动分类整理
- 监听指定聊天并按过滤器自动转存
- 存储端之间互相传输文件
- 集成 yt-dlp，下载视频并转存
- 集成 Aria2，支持直链与磁力链接转存
- 支持编写 JavaScript 解析器插件扩展站点
- 存储端支持:
  - Alist
  - S3
  - WebDAV
  - 本地磁盘
  - Rclone
  - Telegram (重传回指定聊天)

## 快速开始

SaveAny-Bot 通过 Web 控制台配置。启动时挂载数据、下载和缓存目录：

```bash
docker run -d --name saveany-bot \
    -p 28080:28080 \
    -e SAVEANY_LISTEN=0.0.0.0:28080 \
    -v ./data:/app/data \
    -v ./downloads:/app/downloads \
    ghcr.io/taffyblog/saveany-bot:latest
```

请 [**查看文档**](https://sabot.unv.app/) 以获取更多配置选项和使用方法 (上游文档; 本 fork 的 NAS 部署指南见 [DEPLOY.md](./DEPLOY.md)).

## 赞助

本项目受到 [YxVM](https://yxvm.com/) 与 [NodeSupport](https://github.com/NodeSeekDev/NodeSupport) 的支持.

如果这个项目对你有帮助, 你可以考虑通过以下方式赞助我:

- [爱发电](https://afdian.com/a/unvapp)
- TRON: `TDyuEkV6qChgFbMRtveLiLcGWrF5hEYLap`
- EVM: `0xAB77832Ed3E17A5967A8bA3618A7c9bD022f548c`

## 鸣谢

- [gotd](https://github.com/gotd/td)
- [TG-FileStreamBot](https://github.com/EverythingSuckz/TG-FileStreamBot)
- [gotgproto](https://github.com/celestix/gotgproto)
- [tdl](https://github.com/iyear/tdl)
- All the dependencies, contributors, sponsors and users.

## 社区和关于作者

- [![通知群组](https://img.shields.io/badge/ProjectSaveAny-Group-blue)](https://t.me/ProjectSaveAny)
- [![讨论区](https://img.shields.io/badge/Github-Discussion-white)](https://github.com/krau/saveany-bot/discussions)
- [![个人频道](https://img.shields.io/badge/Krau-PersonalChannel-cyan)](https://t.me/acherkrau)