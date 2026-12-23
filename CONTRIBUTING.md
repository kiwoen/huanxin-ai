# 贡献指南 · Contributing

感谢你对幻炘AI（huanxin-ai）的兴趣。本项目是自进化多智能体系统，治理、审批与审计是核心差异点——贡献请勿削弱这三条路径。

## 开始之前

- 报告问题或提新想法：先用仓库的 Issue 模板（Bug report / Feature request）开 issue，说明复现步骤或使用场景，避免重复劳动。
- 大改动（架构调整、新增重依赖、对外发布相关）请先开 issue 讨论再动手；小修复、文档改进可直接提 PR。
- AI 编码工具请先读根目录 [`AGENTS.md`](AGENTS.md)，它是跨工具的统一指令。

## 仓库结构

- 源码在 [`huanxin-ai/`](huanxin-ai/) 子目录（核心包 `huanxin-ai/huanxin/`、测试在 `huanxin-ai/tests/`）。
- 仓库根目录同时是项目知识库（`01-项目概览.md` 等笔记），改代码与改笔记请分清。

## 开发环境

需要 Python 3.11+。所有命令在源码子目录执行：

```bash
cd huanxin-ai
pip install -e ".[dev]"   # 开发依赖：pytest / black / ruff / mypy / pre-commit
python -m huanxin serve   # 启动服务，Dashboard 在 http://127.0.0.1:8000
```

不填任何大模型 Key 时自动降级 mock 模式，可离线完整启动；验证改动优先用 mock 模式，不依赖真实 Key。配置复制 `huanxin-ai/.env.example` 为同目录 `.env` 再填真实值。

> 说明：当前依赖较全（含向量库、浏览器自动化等），首次安装体积较大、耗时较长，这是已知取舍。

## 提交前检查

```bash
pytest                                   # 测试（tests/，含 conftest.py）
ruff check . && ruff format --check .    # lint 与格式检查（line-length 120，py311）
```

- 改行为必须带测试，或在 PR 中说明为何无法测。
- 跑不了的检查（如缺真实 Key 的集成路径）如实说明，不假装通过。
- 改了命令、配置项或目录结构，同步更新 `README.md` 与 `AGENTS.md` 对应行。

## PR 约定

- 小步提交：一件事一个 PR，标题/提交信息写清「改了什么 + 为什么」，中文或英文均可。
- 最小实现：用最小最直接的代码解决问题，不添加非要求的功能、配置或扩展能力；不顺手重构无关代码。
- 新增依赖只加必要的；重依赖（向量库、浏览器自动化类）须先说明理由、体积与替代方案。
- 做新功能/引新工具前，先找成熟开源方案并审查许可证、活跃度、安全与权限面，不重复造轮子。

## 安全红线

- 绝不提交 `.env`（含真实 API Key）、`*.db`（业务数据）、缓存/构建产物；提交前检查 diff 里有没有密钥与私人信息，issue/PR 贴日志前先脱敏。
- 不绕过治理/审批闸门：高风险动作（对外发布、删除、权限变更、付费）先批准再执行。
- 审计日志是产品功能不是调试输出：不得为图方便关闭或删减审计/审批相关代码路径。
- 发现安全问题时，不要在公开 issue 中贴可利用细节或真实凭据；按 [`SECURITY.md`](SECURITY.md) 的流程私下报告。

## 许可证

本项目以 [MIT License](LICENSE) 开源。
