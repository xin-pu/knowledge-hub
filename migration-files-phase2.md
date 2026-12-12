# 第二阶段：文件级迁移清单（首批）

**盘点时间**：2026-12-12。以下路径来自已实际读取的仓库导航与文件，非全量仓库扫描。状态“候选”不代表已经完成内容审核。

| 原仓库 | 原文件路径 | 处理决定 | 状态 |
| --- | --- | --- | --- |
| ai-research-playbook | knowledge-base/solutions/00-知识库治理/00-01-证据分级与引用口径.md | 提炼研究证据分级与引用原则 | **已提炼** → [新文档](knowledge/knowledge-engineering/evidence-and-citation.md) |
| ai-research-playbook | knowledge-base/solutions/00-正式正文导航.md | 保留为原仓库章节状态证据，不直接迁移导航 | 已审阅 |
| optical-module-playbook | knowledge-base/solutions/01-模块管理基础/01-00-本章导读.md | 合并到光模块管理知识地图 | 已审阅，待提炼 |
| optical-module-playbook | knowledge-base/solutions/01-模块管理基础/01-01-I2C低速管理接口.md | 光通信管理接口候选正文 | 候选，未读取正文 |
| optical-module-playbook | knowledge-base/solutions/03-CMIS与标准体系/03-01-标准体系与CMIS概览.md | CMIS 标准体系候选正文 | 候选，未读取正文 |
| optical-module-playbook | knowledge-base/solutions/00-正式正文导航.md | 用于章级盘点；测试脚本章节存在受控例外，暂不迁移 | 已审阅 |
| test-platform-playbook | OpenTestMind/solutions/index.md | 用于章节索引，不直接复制 | 已审阅 |
| test-platform-playbook | OpenTestMind/solutions/01-平台定位与架构总览/01-00-本章导读.md | 通用测试平台架构候选 | 候选，未读取正文 |
| troubleshooting-playbook | knowledge-base/solutions/00-正式正文导航.md | 提取故障知识目录；过滤本机细节 | 已审阅 |
| troubleshooting-playbook | knowledge-base/solutions/01-Windows系统与网络/01-01-winnat-保留端口与本地服务绑定失败.md | 通用故障机理候选 | 候选，未读取正文 |
| dev-standards | dotnet/coding-style.md | 仅提炼通用设计原则，排除代码示例和实现细节 | 已审阅，待提炼 |

## 迁移质量门槛

1. 不复制任何源代码、代码片段、脚本、工具配置、运行指令。
2. 不读取或纳入个人档案、个人信息、职业规划。
3. 内部系统、客户、设备、敏感实现资料须先审查；不因仓库私有而默认可以迁移。
4. 原文件须有明确来源，提炼后保留链接与核验状态。
5. 不把旧仓库目录原样搬入；按知识主题重组，去重后只保留一份权威正文。
6. 不归档旧仓库，直至内容核对与自动化依赖审查完成且获得单独确认。

## 待继续

- 逐篇读取候选正文，扩大文件级清单。
- 识别 AI、光通信、软件架构和测试方法之间的重复主题。
- 检查旧仓库的定时采集及 Documize 同步依赖，再制定归档顺序。

## 第二批迁移记录（2026-12-12）

| 来源文件 | 迁移结果 | 备注 |
| --- | --- | --- |
| optical-module-playbook / knowledge-base/solutions/01-模块管理基础/01-01-I2C低速管理接口.md | [光模块管理接口分层关系](knowledge/optical/optical-module-management-overview.md) | 与 CMIS 概览交叉提炼，未复制访问命令 |
| optical-module-playbook / knowledge-base/solutions/03-CMIS与标准体系/03-01-标准体系与CMIS概览.md | [光通信标准体系](knowledge/optical/standards-landscape.md) | 同时为光模块管理概览提供来源 |
| troubleshooting-playbook / knowledge-base/solutions/01-Windows系统与网络/01-01-winnat-保留端口与本地服务绑定失败.md | [Windows 排除端口范围故障机理](knowledge/troubleshooting/windows-excluded-port-ranges.md) | 去除设备细节、具体端口与命令脚本 |
| test-platform-playbook / OpenTestMind/solutions/01-平台定位与架构总览/01-00-本章导读.md | 未迁移 | 章节导航显示正文存在待完善及设计稿；需逐篇审核后再提炼 |

**统计口径**：本阶段累计新增 4 篇提炼后的正式知识正文（第一批 1 篇，本批 3 篇）。这不是全量迁移数量；来源仍须按原始规范进一步核对。
