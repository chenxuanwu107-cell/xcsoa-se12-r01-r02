# XCSOA SE12 — R01 与 R02

**制止 AI 在需求与协作中擅自丢弃否定约束（如“不得上传”）、把可商量的技术猜测（如“Redis 也许行”）当成硬指标，以及把共享设备争用混写成假依赖环或把未跑验证的草稿标成“已验证”。**

`v0.1.0-rc.2`（Pre-release）· `METHOD_RESEARCH_CANDIDATE` · `MODEL_BEHAVIOR_NOT_RUN` · `CUSTOM_LICENSE / SOURCE_AVAILABLE / LEGAL_REVIEW_REQUIRED`  
[English](README.md) · [快速开始](docs/QUICK_START.md) · [组合示例](docs/COMBINED_EXAMPLE.md) · [已知限制](docs/RESEARCH_STATUS.md#known-limitations) · [许可证](LICENSE) · [安全报告](SECURITY.md)

## 30 秒零依赖挂载（无需安装玄武 AI）

将所需完整 Skill 目录复制到宿主的 skills 目录（保持 `SKILL.md`、`references/`、`examples.md`、`tests/` 与根 `LICENSE` 声明完整）：

```bash
git clone https://github.com/chenxuanwu107-cell/xcsoa-se12-r01-r02.git
mkdir -p .agents/skills && cp -R xcsoa-se12-r01-r02/skills/r01-requirements xcsoa-se12-r01-r02/skills/r02-coordination .agents/skills/
# Codex / Gemini / Cursor / Claude Code 按宿主规范放入 .agents/skills/、.cursor/skills/ 或 .claude/skills/
```

## 行为对比：不用 Skill vs. 使用 R01 + R02

> 输入示例：*“本地离线工具必须用 SQLite，严禁上传客户数据；Redis 也许有帮助。两个互不依赖的测试套件共用一台独占设备，目前仅做规划。”*

| 维度 | 不用 Skill（常见坏习惯） | 使用 R01 + R02（严格对应 [R01 SKILL.md](skills/r01-requirements/SKILL.md) 与 [R02 SKILL.md](skills/r02-coordination/SKILL.md)） |
| --- | --- | --- |
| **保留否定词与剥离方案** | 擅自推荐云数据库或遥测上报；把可商量的 `Redis` 锁死成必选项。 | **保留否定词、拆分硬约束与提议（R01 §1–§2）**：`离线 / SQLite / 严禁上传` 保持强制绑定，`Redis` 降格为可协商建议，未知保留期只阻断依赖决策。 |
| **逻辑 DAG 与资源争用** | 把两个无关套件强行串联或画成循环依赖，或默认可同时执行。 | **拆分逻辑依赖与共享资源排队（R02 S2）**：保留两条独立逻辑任务与一条由既有资源 Owner 准入的串行队列，不虚构吞吐量或运行授权。 |
| **可反驳验收与用途交接** | 用“响应延迟低”顶替“用户独立完成度”；把未跑过的草稿标成“已就绪/已验证”。 | **可反驳验收与用途化交接（R01 §4、R02 S3）**：代理指标不替代结果约束；执行标记为 `NOT_RUN`，仅在明确用于审阅时标 `FOR_REVIEW`。 |

## 包含的两个独立 Skill

| Skill | 解决的核心问题 | 入口 |
|---|---|---|
| **R01 需求工程** | 保留原意、否定词和硬约束，有界澄清，构造可反驳的验收意图 | [SKILL.md](skills/r01-requirements/SKILL.md) · [独立说明](skills/r01-requirements/README.md) · [示例](skills/r01-requirements/examples.md) |
| **R02 工程协调与交接** | 可消费工作计划，逻辑/资源/权限分离，用途化交接，按失败对象有界重开 | [SKILL.md](skills/r02-coordination/SKILL.md) · [独立说明](skills/r02-coordination/README.md) · [示例](skills/r02-coordination/examples.md) |

两者可单独使用，也可组合（R01 输出有界需求说明，R02 消费并组织计划与交接）。普通明确任务保持短记录；不强制十二岗位串联，也不提供调度器、运行时、授权服务或模型。

<details>
<summary>快速提示词样例与发布/研究状态细节（v0.1.0-rc.2、兼容性与限制）</summary>

### 最小提示词示例

```text
使用 r02-coordination。两个互不依赖的测试任务共用一台设备。
请给出资源等待与执行许可分开的短计划；不要把资源争用写成逻辑循环。
当前只允许规划，不运行测试。
```

更多参见 [R01 示例](skills/r01-requirements/examples.md)、[R02 示例](skills/r02-coordination/examples.md) 与 [组合示例](docs/COMBINED_EXAMPLE.md)（均为合成预期演示，非真实客户记录或模型实测）。

### 发布与质量状态

- **当前公开版本**：[v0.1.0-rc.2](https://github.com/chenxuanwu107-cell/xcsoa-se12-r01-r02/releases/tag/v0.1.0-rc.2) Pre-release（替代早期 [v0.1.0-rc.1](https://github.com/chenxuanwu107-cell/xcsoa-se12-r01-r02/releases/tag/v0.1.0-rc.1) 预览，实际状态见 [Releases](https://github.com/chenxuanwu107-cell/xcsoa-se12-r01-r02/releases)）。
- **R01 W8**：`HUMAN_FREEZE_PENDING`；保留原始核心，W4 三项补丁未采用。
- **R02 FR1**：`FROZEN_RESEARCH_CANDIDATE / NOT_ACTIVE`；保留五步核心。
- **行为验证**：24 组公开 JSON 测试设计仍为 `MODEL_BEHAVIOR_NOT_RUN`；有限本地 Smoke 见 [检查报告](reports/check-results.json) 与 [最终发布审查](reports/FINAL_PUBLICATION_REVIEW.md)。不宣称任何 Benchmark 分数、通过率或生产资格。
- **Codex Native Compatibility：UNVERIFIED**（原生初始化受阻，发现与显式调用均为 `NOT_RUN`，详见 [原生验收](NATIVE_ACCEPTANCE_REPORT.md) 与 [快速开始](docs/QUICK_START.md)）。
- **SE12 公开进度**：R03 架构设计师已在 [xcsoa-se12-r03](https://github.com/chenxuanwu107-cell/xcsoa-se12-r03) 单独发布（`v0.1.0-rc.1`）；其余九个岗位（R04–R12）见 [路线图](ROADMAP.md)，R01/R02 始终可独立使用。

</details>

## 许可证摘要

已采用 **XCSOA Individual & Independent Professional Use License v0.1.0**（由自然人 **yidewen / `chenxuanwu107-cell`** 于 2026-11-03 采用，自 `v0.1.0-rc.2` 获准公开发布起向将来生效；`v0.1.0-rc.1` 保留历史待采用声明）：

- **允许**：个人商业项目、独立开发者与自由职业者承接企业付费订单并交付普通工作成果（成果不得夹带 Skill 本体或运行访问权）。
- **未另行书面授权则不涵盖**：员工代表雇主使用、企业内部运营部署、企业 API、托管集成与代理规避。
- **Source-Available，非 OSI Open Source**：适用平台条款与法定例外继续有效；独立权属与律师审查尚未完成（`LEGAL_REVIEW_REQUIRED`）。

<details>
<summary>法律文件、来源账本与 50 文件审计索引</summary>

- **许可与法务**：[根 LICENSE](LICENSE) · [英文入口](legal/LICENSE-CANDIDATE.en.md) · [中文参考译文](legal/LICENSE-CANDIDATE.zh-CN.md) · [场景 FAQ](legal/FAQ.md) · [法律审查](legal/REVIEW.md) · [平台披露](legal/PLATFORM_PATHS.md)
- **来源与维护**：[来源清单](provenance/SOURCE_LEDGER.json) · [适配映射](provenance/ADAPTATION.md) · [权利审计](legal/RIGHTS_AUDIT.md) · [50 文件边界](FILE_LIST.md) · [贡献规则](CONTRIBUTING.md) · [变更记录](CHANGELOG.md)
- **自检与安全**：[静态检查](docs/TESTS.md) · 保密漏洞请走 GitHub Private Vulnerability Reporting（见 [SECURITY.md](SECURITY.md)），普通反馈请至 [Issues](https://github.com/chenxuanwu107-cell/xcsoa-se12-r01-r02/issues)。

</details>
