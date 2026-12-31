![ItZile · Java Backend Developer](assets/banner.png)

你好，我是 **ItZile**。我主要做 Java 后端开发，关注并发控制和 AI 工具调用的可靠性。

## 开源贡献 · 4 个 PR 已合并

- [Redisson #7554](https://github.com/redisson/redisson/pull/7554)　修复本地缓存复用过期值的问题。8 线程并发测试 200 轮，每轮每个过期键只加载一次。
- [Redisson #7552](https://github.com/redisson/redisson/pull/7552)　修复 `RList` 迭代器反向遍历后修改或删除错误元素的问题。
- [Spring AI Alibaba #5414](https://github.com/alibaba/spring-ai-alibaba/pull/5414)　将模拟调用的取消信号传回上层，避免误执行真实工具。
- [Spring AI Alibaba #5391](https://github.com/alibaba/spring-ai-alibaba/pull/5391)　修复反序列化后同一 ID 因 `Long` 和 `Integer` 类型不同而匹配失败的问题。

## 个人项目

### [青禾门诊](https://github.com/ItZile/smart-appointment-agent) · 智能预约与导诊

输入“明天上午内科”，就能查看出诊医生和剩余号源。模型只负责查号，用户选定时段并确认后，后端才会占号。

![青禾门诊预约页，展示智能导诊、科室和日期筛选、医生排班与余号](assets/clinic-desktop.png)

**200 人抢 20 个号。** 我用 MySQL 条件扣减防止超卖，用 Redis 到期提醒和数据库扫描回收超时未确认的号源。单机测试四轮（含一轮预热），每轮 20 人占号成功，180 人收到约满提示。

<details>
<summary>查看多轮查号、确认与取消预约的完整示例</summary>

![本地模拟对话逐步确认科室、医生和时段，用户占号后确认再取消，重复请求返回同一订单](assets/agent-demo.png)

</details>

[手机端界面](assets/clinic-mobile.png) · [架构与预约时序](https://github.com/ItZile/smart-appointment-agent/blob/main/docs/12-架构与回归验收.md) · [逐轮测试数据](https://github.com/ItZile/smart-appointment-agent/blob/main/scripts/verify/final/http-rounds.csv)

### [AI 面试平台](https://github.com/ItZile/ai-interview-platform) · 模拟面试与流式评分

上传简历或使用示例简历，逐题作答、接受追问，再根据技术深度、表达能力和逻辑性三项评分复盘。

![智能面试平台首页，展示简历导入、示例简历和模拟面试流程](assets/demo-home.png)

**100 个相同请求，模拟模型只收到 1 次调用。** 我用 Single-flight 合并进程内的重复请求，再用 Redisson 加锁并复查 Redis 缓存。同机双实例、冷缓存、关闭限流的实验中，同一会话的 100 个并发同步评分请求全部成功，MySQL 新增 1 条记录。

<details>
<summary>查看模拟作答、评分建议与面试报告</summary>

![Redis 面试题的示例回答、三个维度的评分与改进建议](assets/demo-score.png)

![本地模拟面试报告，展示能力分布、单题得分和逐题复盘](assets/demo-report.png)

</details>

[手机端界面](assets/demo-mobile.png) · [评分时序](https://github.com/ItZile/ai-interview-platform/blob/main/docs/architecture.md#score-flow) · [双实例实验](https://github.com/ItZile/ai-interview-platform/blob/main/docs/benchmark.md)
