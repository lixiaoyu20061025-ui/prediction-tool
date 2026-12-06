# prediction-tool

A multi-functional prediction tool for football, divination, and finance.

一个多功能预测工具集，包含足球赛事、占卜与金融三个模块，后端为 Python，前端为静态页面，并通过 GitHub Actions 定时抓取竞彩数据发布到 GitHub Pages。

## Features / 功能

- **Football（足球）**：竞彩（Sporttery）数据抓取与赛事预测，抓取说明见 `docs/SPORTTERY_SCRAPER.md`
- **Divination（占卜）**：占卜类小工具模块
- **Finance（金融）**：金融数据与分析模块
- **API**：后端接口层（`backend/api`）
- **Static UI**：静态报告页面（`frontend`），由 GitHub Actions 发布到 gh-pages

## Project structure / 目录结构

```
backend/
  app.py               # 后端入口
  api/                 # 接口层
  football/            # 足球模块
  divination/          # 占卜模块
  finance/             # 金融模块
  utils/               # 工具函数
  config.example.py    # 配置示例（复制为 config.py 后按需修改）
  requirements.txt     # Python 依赖
frontend/              # 静态前端页面
docs/
  SPORTTERY_SCRAPER.md # 竞彩抓取说明
.github/               # GitHub Actions：每日抓取并发布 gh-pages
```

## Getting started / 快速开始

```bash
pip install -r backend/requirements.txt
cp backend/config.example.py backend/config.py
python backend/app.py
```

## Automation / 自动化

GitHub Actions 工作流每日抓取竞彩数据并将静态页面发布到 `gh-pages` 分支，详见 `.github/workflows` 与 `docs/SPORTTERY_SCRAPER.md`。

## Contributing / 参与

欢迎提交 Issue 与 Pull Request，贡献约定见 `CONTRIBUTING.md`。

## License / 许可证

本项目采用 [MIT License](LICENSE) 开源。
