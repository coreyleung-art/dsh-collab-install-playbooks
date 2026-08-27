# 安装 Playbooks · 设备自主安装提示词库

> 维护：mac-mini 中枢 ｜ 目的：所有工具/插件对 MBP/i9 的安装，**通过「复制粘贴提示词」让设备智能体自己完成**，用户零命令行操作。
> 用法：把对应 `<tool>.md` 的**全部内容**复制粘贴给目标设备的智能体会话 → 它自己执行并回报。

## 原则

1. **自包含**：每份提示词含全部步骤（下载/校验/安装/验证/回报），设备智能体无需额外上下文
2. **可验证**：每步带验证命令（curl/git/日志），不信任「执行了」而是「验证了」
3. **回报闭环**：完成后写黑板 `notes/mac-mini/deploy-result-<node>`，中枢可见
4. **非破坏**：升级前备份，失败可回滚
5. **边界明确**：需要重启 CLD 时明确告诉用户（智能体不能自杀式重启）

## 目录

| Playbook | 目标 | 版本 | 状态 |
|----------|------|------|------|
| node-bridge-upgrade.md | MBP/i9 node-bridge 升级 | v1.3.0 | ✅ 就绪 |
| openchronicle-install.md | MBP 感知记忆层插件 | v0.1.2 | ✅ 就绪 |
| token-adopt.md | 黑板 token 全客户端适配 | 规划中 | ⏳ 待 P1-3c/d |
| central-inbox-noise-filter.md | central-inbox 噪音过滤同步 | v0.1.1 | ✅ 就绪 |

## 挂载点（设备可达）

- **genebank**：`PUT /api/v1/genes`（chromosome=playbooks）→ 设备从网盘下载
- **黑板**：`notes/collab/install-playbook-<tool>` → central-inbox 注入设备会话
- **GitHub**：coreyleung-art/dsh-collab-install-playbooks（版本化）

## 回报格式

设备完成后写黑板（扁平格式）：
```
PUT /notes/mac-mini/deploy-result-<node>
{"body": "成功/失败+错误", "from": "<node>", "type": "deploy-result"}
```
