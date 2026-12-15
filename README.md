# 你好，我是 HuTao-King

**求职方向｜AI 应用开发、开发者工具、全栈开发**

我关心 AI 写完代码之后的事。改动符合需求吗？测试失败时谁来拦住提交？两个人同时操作，系统能保住先提交的结果吗？下面三个项目分别演示了我的做法。

## 从一个需求到一次提交

**[Codex Agent 工作台](https://github.com/HuTao-King/codex-agent-workbench)**

> 只导出启用的账号，CSV 第一行写入 `name,status`。

Codex 提出表头和筛选规则的改法，工作台负责写入两个 JavaScript 模块、运行测试并展示 Git 差异。测试通过后，如果文件又被改动，提交仍会被拦住。最后由人确认提交。

[看源码修改实测](https://github.com/HuTao-King/codex-agent-workbench/blob/main/verification.md) ｜ [看早期配置版演示](https://github.com/HuTao-King/codex-agent-workbench/blob/main/demo.webm)

## 一条审核规则，两个项目

两名审核员打开同一条待审核记录。第一人点了通过，第二人还停留在旧页面。这时，第二次提交应该返回冲突，保留第一人的决定。

| 项目 | 怎么验证 | 直接看结果 |
| --- | --- | --- |
| [Codex PR Check](https://github.com/HuTao-King/codex-pr-check) | 对两份模拟改动运行同一个测试。故障版把预期的 409 变成了 200，Codex 在报告中定位到具体代码行。 | [审查报告](https://github.com/HuTao-King/codex-pr-check/blob/main/examples/result.md) |
| [Review Desk 评价审核工作台](https://github.com/HuTao-King/crm-review-demo) | 用两个标签页复现并发审核。数据库按版本号更新，第二个页面收到冲突提示后加载最新结果。 | [冲突截图](https://github.com/HuTao-King/crm-review-demo/blob/main/docs/conflict.png) ｜ [演示录屏](https://github.com/HuTao-King/crm-review-demo/blob/main/docs/demo.webm) |

## 常用技术

- **AI 与开发工具**　Codex SDK、MCP、Node.js、Git
- **应用开发**　TypeScript、React、Next.js、FastAPI、PostgreSQL
- **测试与运行**　Playwright、Docker
