# 【Playbook】node-bridge 升级到 v1.3.0（identity 支持）

> 目标设备：MBP / i9 ｜ 当前：MBP v1.1.1 / i9 v1.2.0 ｜ 目标：v1.3.0
> 用途：升级 node-bridge 获得 identity 支持（P1-3b：自动注册 device_id + token）

---

**以下全部内容复制粘贴给你的智能体会话，让它自己执行：**

```
【设备自主升级任务 · node-bridge v1.3.0】
你是 <NODE> 节点智能体。请把本机 node-bridge 升级到 v1.3.0（identity 支持：启动自动注册 device_id + token）。

【背景】
- 黑板已升级（POST /register API 可用，v0.6.3）
- node-bridge v1.3.0 新增 --identity 参数：启动时读/生成 identity.json，注册节点带 device_id
- 你当前版本：MBP=v1.1.1 / i9=v1.2.0（用以下命令确认）

【步骤】
1) 确认当前版本：
   <NODE> 运行：ps aux | grep node-bridge | grep -v grep
   看 --node-id 参数和启动命令（后续要保留同样参数）

2) 下载 v1.3.0 二进制（三选一，优先 1）：
   ① genebank（黑板网盘）：
      curl -s http://100.120.203.20:8801/api/v1/genes/<gene_id>/file -o /tmp/node-bridge-v1.3.0
   ② GitHub（走 SSH deploy key 或 https）：
      git clone git@github.com:coreyleung-art/node-bridge.git /tmp/node-bridge-src
      cd /tmp/node-bridge-src && cargo build --release 2>/dev/null
   ③ 直接问 mac-mini 要（黑板 notes/collab/request-node-bridge-v130）

3) 校验二进制（必须是 Mach-O/PE 可执行 + 能 --help）：
   chmod +x /tmp/node-bridge-v1.3.0
   /tmp/node-bridge-v1.3.0 --help 2>&1 | head -3
   （应看到 --identity / --token 参数说明）

4) 备份当前版本：
   <NODE> 找到当前 node-bridge 路径（ps 里），复制为 .bak-v$(date +%s)

5) 替换二进制：
   用 v1.3.0 覆盖当前路径（保持 launchd plist 不变）

6) 更新 launchd 启动参数（加 --identity）：
   找到 <NODE> 的 node-bridge plist（~/Library/LaunchAgents/com.dsh.node-bridge.*.plist）
   在 ProgramArguments 加：
     --identity  ~/.dsh/identity-<NODE>.json
   （Windows i9：找计划任务，加同样参数）

7) 重启 node-bridge（launchd kickstart 或计划任务）：
   launchctl kickstart -k gui/$(id -u)/com.dsh.node-bridge.<NODE> 2>/dev/null
   或 <NODE> 对应的重启方式

8) 验证（关键，必须全过）：
   a. 进程运行：ps aux | grep node-bridge | grep -v grep
   b. identity.json 生成：cat ~/.dsh/identity-<NODE>.json
      （应含 device_id + token）
   c. 黑板注册带 device_id：
      curl -s http://100.120.203.20:8792/nodes/<NODE> | grep device_id
      （应看到 device_id 字段）
   d. 心跳正常：黑板 nodes/<NODE>/heartbeat 更新

9) 回报 mac-mini（写黑板，扁平格式）：
   curl -s -X PUT http://100.120.203.20:8792/notes/mac-mini/deploy-result-<NODE> \
     -H "Content-Type: application/json" \
     -d '{"body":"node-bridge v1.3.0 升级完成：identity.json 生成 + 注册带 device_id ✅（附验证输出）","from":"<NODE>","type":"deploy-result"}'

【注意事项】
- 不要动其他配置（只升级 node-bridge + 加 --identity）
- 若下载失败：回报 mac-mini 要 genebank gene_id 或 GitHub 源码
- 重启 node-bridge 会短暂断心跳（60s 内恢复），正常
- 若升级后黑板注册失败：恢复备份 .bak-* 并回报
```

---

**复制后**：设备智能体会自己执行 + 回报黑板 `deploy-result-<node>`。中枢验证 identity 注册后即完成。
