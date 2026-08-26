# P3 渐进发现练习

## 学习目标

面对陌生代码库或未知信息空间时，不全量加载，也不把一次检索当成答案；而是通过 **Forage（广扫）→ Focus（精读）→ Deepen（深追）** 的循环，逐步缩小范围，直到证据充分、连续没有新发现或预算耗尽。

## 练习场景

一个多租户电商系统偶尔出现“订单确认邮件混入其他客户条目”的事故。代码库约 4,000 个文件，Agent 不知道邮件发送、用户缓存和租户隔离分别在哪些文件中；语义检索也没有召回相关实现，因为代码里没有出现 `order` 这个业务词。

本次探索预算为 **5,000 tokens**，最多 3 个循环。每轮最多保留 5 个候选文件、完整精读 2 个文件，Deepen 最多沿调用链追 2 跳。

## 第一轮：从业务现象广扫到可疑链路

### Forage：低成本广扫

先把任务描述变成更精确的查询，而不是只搜索 `order`：

```text
grep: send.*confirm
grep: ConfirmationEmail
grep: mail.*receipt
glob: **/*mail*  **/*email*
```

返回 38 个候选。按“生产文件优先、发送入口优先、最近修改优先”打分，保留：

1. `jobs/send_confirmation_email.ts`
2. `services/email_renderer.ts`
3. `cache/customer_profile.ts`
4. `tests/confirmation_email.spec.ts`
5. `legacy/mail_adapter.ts`

### Focus：完整读取高信号生产文件

精读前两个生产文件后，发现调用链：

```text
send_confirmation_email
  → email_renderer.render_confirmation
  → CustomerProfileCache.get(user_id)
```

此时尚未证明问题在缓存，只得到一个新的、可验证的线索：缓存读取只显式传入了 `user_id`。

### Deepen：沿线索追两跳

读取 `CustomerProfileCache.get` 的调用处和相邻测试。发现测试只覆盖单租户场景，未验证两个租户拥有相同 `user_id` 时的行为。因此不立即下结论，而是用新证据改写下一轮查询。

## 第二轮：围绕缓存键缩小范围

### Forage：基于第一轮证据更新关键词

```text
grep: CustomerProfileCache
grep: profile:.*user_id
grep: tenant_id.*cache
grep: get\(user_id\)
```

这次只得到 7 个候选，最相关的是：

- `cache/customer_profile.ts`
- `tests/customer_profile_cache.spec.ts`
- `migrations/tenant_cache_namespace.md`

### Focus：验证关键实现

精读 `cache/customer_profile.ts`，发现：

```ts
const key = `profile:${userId}`
return cache.get(key)
```

缓存键没有 `tenant_id`。再读缓存测试，确认它只使用单租户数据，因此没有覆盖键冲突。

### Deepen：补齐因果证据

沿测试和历史提交继续读取，找到迁移说明：共享缓存实例本应以租户做 namespace。至此形成完整证据链：

```text
共享缓存实例
→ key 仅含 user_id
→ 不同租户的相同 user_id 发生覆盖
→ 邮件渲染读取到其他租户的客户资料
```

证据已充分，停止探索；不再为了“多找一点”继续扫描 4,000 个文件。

## Discovery Trace

```text
budget: 5000
max_cycles: 3

cycle_1:
  forage:
    keywords: [send.*confirm, ConfirmationEmail, mail.*receipt]
    candidates: 38
    kept: 5
    tokens: 220
  focus:
    files_read: [jobs/send_confirmation_email.ts, services/email_renderer.ts]
    tokens: 840
  deepen:
    path: CustomerProfileCache.get(user_id)
    files_read: 2
    new_signal: cache call lacks an explicit tenant argument
    tokens: 670

cycle_2:
  forage:
    keywords: [CustomerProfileCache, profile:.*user_id, tenant_id.*cache]
    candidates: 7
    kept: 3
    tokens: 160
  focus:
    files_read: [cache/customer_profile.ts, tests/customer_profile_cache.spec.ts]
    tokens: 430
  deepen:
    evidence: shared cache + profile:${userId} + missing tenant namespace
    tokens: 760

stop_reason: evidence_sufficient
tokens_used: 3080
next_action: cache key 改为 tenant_id + user_id，并新增跨租户回归测试
```

## 学习结论

P3 管理的是“未知信息如何主动进入当前 session”。第一轮不追求结论，只用低成本广扫找到入口；后续每一轮都由已发现的代码、依赖或参数改写查询。高质量的渐进发现要记录每轮关键词、候选数、读取文件和新增信号，并在证据充分、预算耗尽或连续无新发现时停止，避免在低信号分支里无休止深追。
# p3-Progressive-Discovery-Exercise
