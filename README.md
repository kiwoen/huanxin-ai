# 幻炘AI · huanxin-ai

**自进化多智能体 AI 系统**：多个专长不同的智能体（「大臣」）协作执行任务，任务结果驱动进化；治理、审批与审计贯穿全程，而不是事后补丁。

> 代码在 [`huanxin-ai/`](huanxin-ai/) 子目录，仓库根目录同时是项目知识库（见文末）。克隆后请先进入子目录再安装。

## 为什么是幻炘AI

市面上的多智能体框架大多解决「怎么让 Agent 协作」，幻炘AI 额外解决「怎么管住它们」：

- **治理与审批**：`governance_agent` / `approval` 审批闸门，高风险动作先批准再执行
- **审计**：`audit` 全程落库，任务、进化、告警均可追溯与导出（JSON/CSV）
- **自进化**：任务成功率驱动智能体的稳定度与功绩动态调整，周期性自动进化
- **能力系统**：12 种内置能力（计算、文本、哈希、天气、新闻、网页搜索/抓取等）+ 插件系统（10+ 生命周期钩子）
- **模型无关**：OpenAI 兼容接口统一接入多家大模型，支持多 provider 回退；不填任何 Key 时自动降级 mock 模式，离线也能完整启动
- **MCP 支持**：内置 MCP 客户端/管理器，可接入外部工具生态
- **Dashboard**：实时监控系统健康、进化趋势、能力命中、任务与告警，支持暗/亮主题

## 快速开始

需要 Python 3.11+。

```bash
git clone https://github.com/kiwoen/huanxin-ai.git
cd huanxin-ai/huanxin-ai

pip install -e .
python -m huanxin serve
```

启动后访问 http://127.0.0.1:8000 打开 Dashboard。也可以用 CLI：

```bash
huanxin task "计算 2+3"     # 手动执行任务
huanxin status              # 查看系统状态
huanxin ministers           # 查看智能体列表
huanxin evolve              # 手动触发一轮进化
```

> 说明：当前依赖较全（含向量库、浏览器自动化等），首次安装体积较大、耗时较长，这是已知取舍，正在评估拆分可选依赖。
> Windows 用户建议克隆到 `E:\AI\huanxin-ai`，避免占用 C 盘。

## 配置

复制 [`huanxin-ai/.env.example`](huanxin-ai/.env.example) 为同目录 `.env` 并填入真实值：

- `HUANXIN_API_TOKEN`：访问鉴权，**强烈建议设置**，避免服务在公网裸奔
- `OPENAI_API_KEY` / `OPENAI_BASE_URL` / `OPENAI_MODEL`：接入真实大模型（OpenAI 兼容接口）
- 不设大模型 Key 时为 mock 模式，适合先体验流程

完整配置参考见 [`huanxin-ai/README.md`](huanxin-ai/README.md)。

## 仓库结构

| 路径 | 内容 |
|---|---|
| [`huanxin-ai/`](huanxin-ai/) | 项目源码（`huanxin/` 核心包、测试、部署脚本、详细 README） |
| [`01-项目概览.md`](01-项目概览.md) | 一句话定位与核心能力 |
| [`02-代码地图.md`](02-代码地图.md) | 关键文件速查 |
| [`03-部署与中转站.md`](03-部署与中转站.md) | 部署实战记录 |
| [`05-积分中转站设计.md`](05-积分中转站设计.md) | 积分中转站设计 |
| [`06-GitHub同步.md`](06-GitHub同步.md) | 同步操作手册与安全红线 |

## 参与贡献

- 提 Issue / PR 前先读 [`CONTRIBUTING.md`](CONTRIBUTING.md)（开发环境、mock 验证与治理红线）
- 发现安全问题按 [`SECURITY.md`](SECURITY.md) 私下报告，不要先开公开 Issue 贴漏洞细节
- 社区互动遵守 [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md)

## 安全红线

- **绝不提交** `.env`（含真实 API Key）、`*.db`（业务数据）、缓存/构建产物。
- 对外暴露服务前务必设置 `HUANXIN_API_TOKEN` 并关闭公开注册（`HUANXIN_OPEN_REGISTRATION=0`）。

## 许可证

本项目以 [MIT License](LICENSE) 开源。

## 关于本仓库

本仓库同时是 GitHub `kiwoen/huanxin-ai` 的本地知识库镜像，用 Obsidian 管理：根目录为项目笔记，`huanxin-ai/` 为源码工作树。同步方式见 [`06-GitHub同步.md`](06-GitHub同步.md)。
