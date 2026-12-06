# 医讯通 · Medi Info Hub

养老金融领域的公共信息与测算平台：政策库、五个测算工具、家庭养老规划、医养服务参考、产品特征图谱、数据洞察与 AI 养老金融顾问。不卖产品、不收佣金。

## 项目简介

医讯通是一个养老金融公共信息平台：把散落在各处的政策文件、测算公式与产品条款整理成可读、可算、可核对的形式。不销售任何金融产品，不代办理财、保险、贷款，不收取销售佣金或导流费用——这个边界写进了 About 页，也写进了产品设计。

每个测算工具公示公式与假设，结果可复核；AI 顾问基于本站内容库检索增强问答，明确不提供医疗诊断 / 法律意见 / 税务方案。

## 功能特性

| 模块 | 说明 |
| --- | --- |
| 政策库 | 公开政策文件的结构化整理，正文为要点归纳 |
| 测算工具 | 退休年龄 / 养老金估算 / 缺口测算等五个工具，给公式与假设 |
| 家庭养老规划 | 按家庭情况生成规划路径 |
| 医养服务参考 | 服务机构信息整理 |
| 产品特征图谱 | 示意性产品特征对照（非在售产品推荐） |
| 数据洞察 | 人口与基金数据可视化 |
| AI 养老金融顾问 | 基于本站内容库的检索增强问答 |
| 用户体系 | 注册登录、个人档案、测算记录与收藏管理 |

## 技术架构

monorepo 结构，前后端分离：

```
web/（Vue 3 + Vite 前端）
  └── views/ 政策库 / 测算工具 / 规划 / 图谱 / 数据洞察 / About
        ↓ HTTP API
server/（Express 4 后端）
  ├── src/index.js        API 入口（默认端口 8787）
  ├── src/routes/         各业务路由
  ├── src/models/         数据模型
  ├── src/mysql.js        MySQL 连接（业务数据）
  └── src/sqlite.js       SQLite（轻量配置）
shared/                   前后端共享配置与常量
analytics/                数据洞察模块
scripts/                  数据种子与运维脚本
```

- MySQL 存业务数据（用户 / 测算记录 / 收藏），SQLite 存轻量配置，按需选用
- 生产单端口模式：`start.bat` 先构建 `web/dist/`，再由 server 托管，一个端口（8787）对外
- 开发双端口模式：`dev.bat` 前端 5599 + API 8787

## 项目结构

```
├── web/                  # Vue 3 前端
│   ├── src/              # 页面与组件
│   └── package.json
├── server/               # Express 后端
│   ├── src/              # index.js / routes / models / mysql.js / sqlite.js
│   ├── .env.example      # 后端环境变量模板
│   └── package.json      # 依赖（express / mysql2）
├── shared/               # 前后端共享配置与常量
├── analytics/            # 数据洞察模块
├── deploy/               # 生产部署配置
├── scripts/              # 数据种子与运维脚本
├── dev.bat               # Windows 开发模式启动（前端 5599 + API 8787）
├── start.bat             # 一键生产启动（单端口 8787）
├── 数据库浏览面板.html    # 独立的数据库浏览小工具（诊断用）
└── package.json          # monorepo 根（npm run dev / build）
```

## 环境要求

- **Node.js** ≥ 22.5（`node:sqlite` 需要；推荐 24）
- **MySQL** ≥ 5.7（建议 8.x）——业务数据存储；SQLite 由后端自动创建

## 安装与启动

**开发模式（双端口）：**

```bat
dev.bat
:: API   → http://127.0.0.1:8787
:: 前端  → http://127.0.0.1:5599
```

**生产模式（单端口）：**

```bat
start.bat
:: http://127.0.0.1:8787（自动构建前端后启动）
```

或手动：

```bash
npm install
npm run build          # 构建前端到 web/dist
node server/src/index.js
```

### 配置项（后端环境变量，见 `server/.env.example`）

| 变量 | 说明 |
| --- | --- |
| `MYSQL_HOST` / `MYSQL_PORT` / `MYSQL_USER` / `MYSQL_PASSWORD` / `MYSQL_DATABASE` | MySQL 连接（业务数据） |
| `PORT` | 后端监听端口（默认 8787） |
| SQLite 路径 | 轻量配置存储，由后端管理 |

## 使用指南

1. 打开首页，查看政策库与最新数据洞察
2. 使用测算工具：退休年龄 / 养老金估算 / 缺口测算等，每个工具公示公式与假设
3. 注册登录后保存测算记录与收藏，跨设备查看
4. AI 顾问问答：基于本站内容库检索增强，明确边界（不提供医疗诊断 / 法律意见 / 税务方案）
5. 管理：数据种子脚本在 `scripts/`，数据库浏览面板可独立查看数据

## 常见问题

**Q：启动报 MySQL 连接失败？**
A：检查 `server/.env` 的 `MYSQL_*` 配置与 MySQL 是否启动；确认数据库已建表（跑 `scripts/` 种子脚本）。

**Q：`node:sqlite` 报错？**
A：Node 版本过低。`node:sqlite` 需要 Node ≥ 22.5，推荐 24。

**Q：前端页面空白 / API 404？**
A：开发模式确认 5599 与 8787 都起来；生产模式确认 `web/dist/` 已构建（`start.bat` 会自动构建）。

**Q：端口被占用？**
A：`PORT=8788 node server/src/index.js` 换端口；`dev.bat` 里同步改前端代理地址。

**Q：测算结果和官方口径不一致？**
A：本站测算公示公式与假设，部分参数为估算口径（如替代率），结果仅供参考，不构成对实际待遇的承诺。

## 设计思路

- **公共信息定位**：明确"不卖产品"的边界，把边界写进 About 页
- **测算给假设**：每个测算工具公示公式与假设，结果可复核
- **双数据库**：MySQL 存业务数据，SQLite 存轻量配置，按需选用
- **单端口生产**：构建产物由 server 托管，部署只需一个端口

## 技术栈

Vue 3 · Vite · Express 4 · MySQL · SQLite · ECharts

## 许可证

MIT
