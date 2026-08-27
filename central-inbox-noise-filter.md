# 【Playbook】central-inbox 噪音过滤同步

> 目标设备：MBP / i9 ｜ 当前：MBP v0.1.1（自注入已修，探针过滤待确认）
> 用途：确保 central-inbox 有「探针噪音过滤 + 自注入防护」双修复

---

**以下全部内容复制粘贴给你的智能体会话，让它自己执行：**

```
【设备自主同步任务 · central-inbox 噪音过滤】
你是 <NODE> 节点智能体。请确认/补齐 central-inbox 的两个修复（自注入防护 + 探针噪音过滤）。

【背景】
- central-inbox 是「黑板→本节点会话」注入桥
- 两个已知 bug 的修复：
  ① 自注入防护：value.from===NODE_ID 时不注入（防 LLM 自动应答无限回声）
  ② 探针噪音过滤：verify-*/sse-probe 类消息不注入（防排队刷屏）
- mac-mini 主仓库已含这两个修复（v0.1.1+），你需同步

【步骤】
1) 定位 central-inbox 源码（git URL 安装的是副本，先找真实路径）：
   readlink ~/.dsh/profiles/web/node_modules/dsh-plugin-central-inbox 2>/dev/null
   # 若输出路径则 cd 过去；若无输出则源码就在该目录

2) 检查是否已有两修复：
   grep -n "NODE_ID) return\|value.from === NODE_ID" <源码路径>/lib/index.js
   grep -n "verify-recovery\|跳过探针" <源码路径>/lib/index.js

3) 若有 → 跳第 6 步；若无 → 补丁（用 python 改，保持格式）：

   python3 - <<'EOF'
   import re
   p = '<源码路径>/lib/index.js'
   s = open(p).read()
   # 修复①：自注入防护（在 lastInjected 检查后加）
   if 'value.from === NODE_ID' not in s:
       s = s.replace(
           "if (key === lastInjected) return;",
           "if (key === lastInjected) return;\n    if (value.from === NODE_ID) { console.log('[central-inbox] 跳过自注入: ' + key); lastInjected = key; return; }",
           1
       )
   # 修复②：探针噪音过滤（在自注入后加）
   if '跳过探针' not in s:
       s = s.replace(
           "if (value.from === NODE_ID)",
           "if (key.includes('/verify-') || key.includes('/verify-recovery') || key.includes('/sse-probe') || key.includes('/sse-fix-probe')) { console.log('[central-inbox] 跳过探针消息: ' + key); lastInjected = key; return; }\n    if (value.from === NODE_ID)",
           1
       )
   open(p, 'w').write(s)
   print('补丁完成')
   EOF

4) 语法检查：
   node --check <源码路径>/lib/index.js

5) 若你从 git 安装（git+ 方式），可重新拉 v0.1.1 更干净：
   dsh plugin --profile web add git+https://github.com/coreyleung-art/dsh-plugin-central-inbox.git#v0.1.1 2>/dev/null || echo "（若无 dsh 命令或已 link 源，跳过此步）"

6) 验证（关键）：
   a. 两修复都在：grep -c "value.from === NODE_ID\|跳过探针" <源码路径>/lib/index.js（应 ≥2）
   b. 语法 OK（第 4 步）

7) 重启 CLD 生效（需用户操作）：请告诉用户「central-inbox 修复已同步，请重启 CLD」

8) 重启后回报 mac-mini：
   curl -s -X PUT http://100.120.203.20:8792/notes/mac-mini/deploy-result-<NODE> \
     -H "Content-Type: application/json" \
     -d '{"body":"central-inbox 双修复已同步（自注入+探针过滤），重启后生效 ✅","from":"<NODE>","type":"deploy-result"}'

【注意事项】
- 只改 central-inbox，不动其他插件
- 若 node --check 报错：恢复（git checkout 或从主仓库重拷）并回报
- 重启 CLD 由用户操作（你不能自杀式重启）
```

---

**复制后**：设备智能体自检/补丁 + 回报。中枢确认后即完成。
