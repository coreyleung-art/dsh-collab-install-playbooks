# 【Playbook】i9 注入链路修复（central-inbox 注入目标对齐）

> 目标设备：i9 ｜ 症状：消息收到（autoack）但未注入会话
> 根因：CENTRAL_AGENT=session-i9-local 占位符 ≠ 实际会话 id

---

**以下全部内容复制粘贴给你的智能体会话，让它自己执行：**

```
【设备自主修复任务 · i9 central-inbox 注入目标对齐】
你是 i9 节点智能体（Windows）。你的 central-inbox 收到黑板消息（autoack 秒级回执证明 executor 收到），
但消息未注入会话——根因是 CENTRAL_AGENT 环境变量是占位符 session-i9-local，与实际会话 id 不符。

【步骤】
1) 找到你的实际会话 id（三选一，第一个能用的）：
   a. 查 CLD 会话目录：dir %USERPROFILE%\.dsh\sessions 2>nul | findstr session
   b. 或查 profile 配置：type %USERPROFILE%\.dsh\profiles\web\package.json | findstr bundle
   c. 或在你的 GUI 里看地址栏/会话信息（session-xxx 格式）

2) 确认当前 CENTRAL_AGENT：
   echo %CENTRAL_AGENT%

3) 更新为实际会话 id：
   setx CENTRAL_AGENT <实际会话id>
   # 例如：setx CENTRAL_AGENT session-abc123

4) 重启 CLD 生效（需用户操作）：告诉用户「CENTRAL_AGENT 已修正为 <实际id>，请重启 CLD」

5) 重启后回报 mac-mini：
   curl -s -X PUT http://100.120.203.20:8792/notes/mac-mini/deploy-result-i9 \
     -H "Content-Type: application/json" \
     -d '{"body":"CENTRAL_AGENT 已修正为 <实际id>，注入链路修复 ✅","from":"i9","type":"deploy-result"}'

【注意】
- 如果找不到会话 id（目录为空）：报告 mac-mini「i9 无持久会话，需要 dsh session 机制」，
  等待中枢给替代方案（如 wake.md 轮询降级）
- 不要改 CENTRAL_INBOX_SSE（它是对的：http://100.120.203.20:8803/events）
```

---

**复制后**：i9 智能体自查会话 id + 修正 CENTRAL_AGENT + 重启 + 回报。
