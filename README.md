# AgentOps 官网 / 宣传站

AgentOps（给生产环境的 AI Agent 装上运维层）的营销站点：介绍页、定价页、使用文档。

纯静态（HTML/CSS，无构建），部署在 GitHub Pages。

## 页面

- `index.html` —— 介绍 / 落地页（Hero、痛点、三大能力、架构图、运行截图）
- `pricing.html` —— 定价（四档套餐 + 功能对比 + FAQ）
- `docs.html` —— 使用文档（快速开始、数据面/控制面 API、架构、护栏、策略、回放）

## 本地预览

```bash
cd AgentOps-Site
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 部署

推送到 GitHub 仓库的 `main` 分支，GitHub Pages 从仓库根目录发布即可。

## 素材

`assets/` 下为产品真实运行截图与控制台图表（架构图 / ER 图 / 时序图）。
