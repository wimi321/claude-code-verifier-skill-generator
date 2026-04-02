# Verifier Skill Generator

[English](./README.md) | 简体中文

Use when a project needs one or more verifier skills for web, CLI, or API runtime checks that the Verify agent can discover automatically.

## 这个技能是做什么的

Verifier Skill Generator 把 Claude Code 中可复用的一类工作流提取成独立 skill 仓库，方便在不同智能体环境里直接安装、复用和持续维护。

## 核心特点

- 聚焦单一能力边界，适合公开分发
- 仓库根目录就是 skill 根目录
- 内置 `agents/openai.yaml` 元数据
- 保留来源说明，便于追踪提取依据
- 提供中英文双语 README

## 擅长场景

- Generate project-specific verifier skills
- 执行 `SKILL.md` 中定义的标准工作流
- 为智能体或操作者提供稳定、可复用的输出

## 示例请求

- Generate verifier skills for this frontend and API.
- Inspect the project and create runtime verifier skills the Verify agent can find.

## 工作流程

1. Detect project areas and application types.
2. Decide whether each area needs web, CLI, or API verification.
3. Identify available automation tools and setup gaps.
4. Ask only the project-specific questions needed to finalize each verifier.
5. Generate verifier skill folders in the repo so verification can be repeated later.

## 输入

- Project layout
- Detected stacks
- Verification tooling availability

## 输出

- One or more verifier skill folders
- Project-specific setup guidance

## 成功标准

- Relevant project areas were detected correctly.
- Generated verifiers match web, CLI, or API needs.
- Each verifier is discoverable and reusable.

## 不适用场景

- Unit-test-only verification setup
- Generic verifier templates with no project specifics

## 安装方式

### 作为独立 skill 使用

克隆本仓库，并将仓库根目录放入兼容的 skill 目录即可。

### 从合集仓库使用

该 skill 也收录在总仓库中：

- [claude-code-skills-extract](https://github.com/wimi321/claude-code-skills-extract)

## 仓库结构

- `SKILL.md`：技能主定义
- `README.md`：英文说明
- `README.zh-CN.md`：中文说明
- `agents/openai.yaml`：面向智能体 UI 的元数据
- `references/`：来源与补充说明
- `LICENSE`：开源许可证

## 来源说明

Derived from `src/commands/init-verifiers.ts`.

## 相关项目

- 总仓库：[claude-code-skills-extract](https://github.com/wimi321/claude-code-skills-extract)
- 当前仓库：[verifier-skill-generator-skill](https://github.com/wimi321/verifier-skill-generator-skill)
