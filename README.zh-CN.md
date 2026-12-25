# ZW-OpenClaw 中文运行指南

[项目首页](README.md) · [日常功能路线图](ROADMAP.zh-CN.md) · [上游快速入门](https://docs.openclaw.ai/start/getting-started)

本仓库基于 OpenClaw 2026.3.9。第一次使用时，先在本机控制台完成一次对话，再按需添加定时提醒、外部消息渠道和模型服务。

## 选择运行环境

| 组件        | 要求                           | 用途                               |
| ----------- | ------------------------------ | ---------------------------------- |
| Node.js     | 22.12.0 或更高                 | 运行命令行和网关                   |
| pnpm        | 10.23.0                        | 按锁文件安装依赖、构建和测试       |
| Git 和 Bash | 从源码安装时使用               | 下载代码、运行包含 Bash 的构建脚本 |
| 浏览器      | 可访问本机网关                 | 打开控制台和测试对话               |
| 模型服务    | 配置一个可用的模型及其鉴权方式 | 生成回复和摘要                     |

Windows 用户可以先用现有的原生环境运行。全新安装推荐使用 [WSL2 和 Ubuntu](https://docs.openclaw.ai/platforms/windows)。在同一环境内安装 Node.js、pnpm 和依赖，避免在 Windows 与 WSL2 之间共用 `node_modules`。

本版本在 Windows 11、Node.js 24.18.0、pnpm 10.23.0 下已验证命令行启动、`pnpm check` 和 115 项命令行及路由测试。模型连通性、外部消息投递和开机自启需要在部署机器上单独验证。

## 从源码安装

已有项目副本时，直接进入项目根目录。首次下载本仓库时执行以下命令。

```bash
git clone https://github.com/q103413/zw-open-claw.git
cd zw-open-claw
```

确认版本后安装依赖并构建。Windows 原生环境请在 Git Bash 中运行构建命令。已有可用构建的用户可直接进入下一节。

```bash
node --version
pnpm --version
pnpm install --frozen-lockfile
pnpm ui:build
pnpm build
node openclaw.mjs --version
```

## 启动和验证

1. 首次使用时运行 `node openclaw.mjs onboard`，选择本地网关并配置模型。已有配置时可跳过。若向导已启动网关，直接检查状态。
2. 在项目根目录启动网关，保持该终端运行。

   ```bash
   node openclaw.mjs gateway --port 18789 --verbose
   ```

3. 在另一个终端进入同一目录，检查网关并打开控制台。

   ```bash
   node openclaw.mjs gateway status
   node openclaw.mjs dashboard
   ```

4. 默认地址为 [本机控制台](http://127.0.0.1:18789/)。如需认证，使用 `dashboard` 命令生成的入口。发送“请只回复连接成功”，收到模型回复后再配置自动任务。

### 试运行一条提醒

以下示例创建一次性任务，两分钟后向主会话提交系统事件。它用于验证网关调度。要把提醒送到手机，还需配置外部渠道和收件人。

```bash
node openclaw.mjs cron add --name "两分钟提醒" --at 2m --session main --system-event "提醒我检查今天的待办" --wake now --delete-after-run
node openclaw.mjs cron list
```

记下任务 ID。触发后运行 `node openclaw.mjs cron runs --id TASK_ID`，将 `TASK_ID` 替换为实际值。一次性任务成功后会从任务列表移除。定时调度依赖网关持续运行，电脑休眠期间无法保证准时执行。

## 按需增加组件

| 目标           | 准备工作                                                          |
| -------------- | ----------------------------------------------------------------- |
| 早报和主动推送 | 选择天气或新闻数据源，配置消息渠道，先向自己的测试会话投递        |
| 记账和报表     | 可用 Node.js 内置 SQLite 保存本地账本，截图识别另需支持图像的模型 |
| 知识检索       | 确定允许索引的目录，按检索方案配置嵌入模型                        |
| 语音和文件处理 | 按处理流程选择 FFmpeg、语音识别服务或 Python 工具                 |
| 离线推理       | 可选 Ollama，先用小模型实测内存、响应时间和工具调用能力           |

首次运行无需单独部署数据库服务器，也无需同时安装 Docker、Python 和本地大模型。

## 常见问题

| 现象                       | 处理方式                                                               |
| -------------------------- | ---------------------------------------------------------------------- |
| 找不到 `dist/entry.js`     | 在项目根目录重新执行 `pnpm build`                                      |
| 网关启动但控制台缺少资源   | 执行 `pnpm ui:build`，刷新控制台                                       |
| 默认端口已占用             | 先运行 `node openclaw.mjs gateway status`，确认是否已有网关运行        |
| 控制台可打开但模型没有回复 | 运行 `node openclaw.mjs models status`，检查默认模型和凭据，再重试对话 |
| 任务执行了但没有收到消息   | 分别检查任务运行记录、投递方式、渠道登录状态和收件人                   |

## 本地数据与提交

默认用户配置位于用户主目录下的 `.openclaw/openclaw.json`。保留本机配置和密钥，避免把 `.env`、带令牌的控制台链接或真实账单贴到公开仓库。建议把新增的数据库、附件、知识库原文和备份放到源码目录之外。

提交前运行 `git status --short` 和 `git diff --cached --stat` 检查变更范围。运行 `pnpm check` 检查格式、类型和代码规范。
