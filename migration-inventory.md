# 知识迁移盘点（第一轮）

> 状态：初步盘点，仅依据下列仓库 README；未完成全量文件审查，不代表已迁移内容。

| 来源仓库 | 初步知识范围 | 迁移策略 | 风险与注意事项 | 状态 |
| --- | --- | --- | --- | --- |
| [ai-research-playbook](https://github.com/xin-pu/ai-research-playbook) | RL、DL、LLM Agent、MCP、论文证据与知识地图 | 提炼正式结论、保留来源；排除 automation、skills、脚本、临时草稿 | 预印本与来源证据需分级；避免搬运版权原文 | 待逐篇审核 |
| [optical-module-playbook](https://github.com/xin-pu/optical-module-playbook) | I2C、MSA/HCI、CMIS、测试方法、标准动态 | 整理光通信专题与验证过的参考信息 | README 指出存在私有实现隔离规则及内部资料，必须先筛查 | 待逐篇审核 |
| [test-platform-playbook](https://github.com/xin-pu/test-platform-playbook) | 测试平台架构、能力地图、历史工程经验 | 仅提炼通用架构与测试方法论 | Coherent、Pulse 等内部系统事实及 SQL/API/配置等内容需排除或脱敏 | 待逐篇审核 |
| [troubleshooting-playbook](https://github.com/xin-pu/troubleshooting-playbook) | 开发环境排障经验 | 提炼可复用的故障原因、诊断思路和验证方法 | 排除个人设备环境、机器路径、凭据及命令脚本 | 待逐篇审核 |
| [dev-standards](https://github.com/xin-pu/dev-standards) | .NET 工程规范、质量与安全原则 | 仅保留原则、决策与方法论 | 排除 SKILL、代码模板、脚本、CI 配置及执行指令 | 待逐篇审核 |

## 排除范围

- 个人信息、职业规划及个人档案；不读取或迁移这类仓库。
- 源代码、代码片段、脚本、工具技能、可执行配置、密钥、令牌。
- 未经许可的标准全文、论文全文和受限内部原件。

## 后续步骤

1. 列举各候选仓库的文档目录和导航，建立文件级迁移清单。
2. 按主题识别重复、过时、冲突和敏感内容；标注来源与证据等级。
3. 分批迁入经审查的知识文档，逐批核对链接与完整性。
4. 完成验收后再提交旧知识仓库归档建议；归档需单独确认。

**重要**：原始仓库中有定时采集及 Documize 同步流程。归档前必须核查其运行依赖，避免中断现有自动化。
