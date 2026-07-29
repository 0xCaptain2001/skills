---
name: code-review
description: Java 专项 Code Review 技能，5 个子代理并行审查正确性、并发安全、数据库事务、安全日志、架构可维护性，每条问题精确定位到文件:行号并按严重级别分层输出报告，覆盖 Spring Boot、Spring XML、MyBatis、JPA、SCF 等主流技术栈。
---

# Java Code Review

针对 Java 代码做系统性审查，覆盖正确性、并发、性能、安全、架构和可维护性。

## 适用场景

- review 当前分支所有改动
- 审查指定文件或目录
- 合并前 PR 质量评估
- 定位潜在 bug 或性能问题

## 审查流程

### Phase 1：获取上下文（先做，不跳过）

1. 若用户未指定文件，运行 `git diff --name-only origin/master...HEAD` 找出本次改动文件
2. 读取改动文件，理解业务意图
3. 识别技术栈（Spring Boot / Spring XML / MyBatis / JPA / SCF 等），审查时按实际栈调整侧重点
4. 评估改动规模：< 100 行快速审查；100-400 行标准审查；> 400 行提示用户是否分批

### Phase 2：并行派出子代理做专项审查

同时派出以下子代理（在同一条消息中调用多次 Agent 工具，并行执行），每个子代理读取完整的相关文件后输出发现：

- **子代理 A - 正确性与异常**：参考 [references/correctness.md](references/correctness.md)，检查空指针、边界条件、异常处理、集合操作
- **子代理 B - 并发与线程安全**：参考 [references/concurrency.md](references/concurrency.md)，检查静态字段、单例 Bean 可变状态、锁粒度、线程不安全类
- **子代理 C - 数据库与事务**：参考 [references/database.md](references/database.md)，检查 MyBatis `${}` 注入、N+1 查询、事务边界、批量操作
- **子代理 D - 安全与日志**：参考 [references/security.md](references/security.md)，检查硬编码密钥、敏感字段日志、权限校验、日志规范
- **子代理 E - 架构与可维护性**：参考 [references/architecture.md](references/architecture.md)，检查分层依赖、SOLID 违反、重复代码、魔法值

每个子代理输出格式：`文件路径:行号 | 严重级别 | 问题描述 | 建议修复`

### Phase 3：汇总输出

1. 对照 [assets/review-checklist.md](assets/review-checklist.md) 逐项核查，确认无遗漏
2. 使用 [assets/review-report-template.md](assets/review-report-template.md) 格式输出报告

## 严重级别

| 标签 | 含义 | 处理 |
|------|------|------|
| 🔴 | 必须修复才能合并 | 阻塞合并 |
| 🟡 | 强烈建议修复 | 讨论后决定 |
| 🟢 | 轻微改进 | 不阻塞 |
| 💡 | 可选优化方案 | 供参考 |
| 📚 | 教育性说明，无需动作 | 仅供参考 |
| 🎉 | 做得好 | 正向反馈 |

## 参考文档

| 文档 | 内容 |
|------|------|
| [references/correctness.md](references/correctness.md) | 空指针、异常处理、Optional、Stream、集合操作 |
| [references/concurrency.md](references/concurrency.md) | 线程安全、锁、原子操作 |
| [references/database.md](references/database.md) | MyBatis、N+1、事务、RPC 调用 |
| [references/security.md](references/security.md) | 安全审查、日志规范、资源释放 |
| [references/architecture.md](references/architecture.md) | 分层架构、SOLID、性能、可维护性 |
| [assets/review-checklist.md](assets/review-checklist.md) | 快速 Review Checklist |
| [assets/review-report-template.md](assets/review-report-template.md) | 审查报告输出模板 |
