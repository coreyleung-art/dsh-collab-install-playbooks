# Windows 节点标准化部署 Playbook（泛化模板）

> 版本：v1.0.0 ｜ 2026-08-28 ｜ 来源：i9 完整安装实战（踩坑+修复全沉淀）
> 用途：把新 Windows 节点接入 FlowerNet 总线的**唯一标准流程**（泛化部署更多节点）

---

## 一、部署目标

新 Windows 节点接入后应达到：
1. **node-bridge**：心跳 + identity 自动注册（device_id + token）
2. **dsh-tools**：工具链（version/repo/ledger）
3. **插件**：agent-way（agentBus 提供者）+ central-inbox（注入桥）——**注入式**（非轮询降级）
4. **双向注入**：mac→节点 ✅ + 节点→mac ✅

## 二、交付物清单（从 mac-mini 获取）

| 组件 | 版本 | 获取方式 |
|------|------|---------|
| node-bridge-win-x64 | v1.3.0 | GitHub Release / genebank |
| dsh-tools-win-x64 | v1.8.0 | GitHub Release / genebank |
| dsh-plugin-agent-way 完整包 | v1.3.0 | GitHub Release / genebank（含 11 peerDeps）|
| dsh-plugin-central-inbox 完整包 | v0.1.2 | GitHub Release / genebank（CENTRAL_AGENT 显式优先）|

**GitHub Releases**（推荐）：
```
https://github.com/coreyleung-art/node-bridge/releases/tag/v1.3.0
https://github.com/coreyleung-art/dsh-tools/releases/tag/v1.8.0
https://github.com/coreyleung-art/dsh-plugin-agent-way/releases/tag/v1.3.0
https://github.com/coreyleung-art/dsh-plugin-central-inbox/releases/tag/v0.1.2
```

**genebank 兜底**（GitHub 443 不通）：
```
curl http://100.120.203.20:8801/api/v1/registry?chromosome=artifacts  # 找 release-* 基因
curl -o <file> http://100.120.203.20:8801/api/v1/genes/<gene_id>/file
```

## 三、安装步骤（Windows）

### 第 1 步：下载交付物
```powershell
Invoke-WebRequest -Uri <URL> -OutFile <本地路径>
# 或 genebank：curl -o <file> http://100.120.203.20:8801/api/v1/genes/<id>/file
```

### 第 2 步：升级 node-bridge
```powershell
# 1. 找当前进程/路径
tasklist | findstr node-bridge
wmic process where "name like '%node-bridge%'" get ExecutablePath
# 2. 备份 + 停止
copy <旧路径> <旧路径>.bak
taskkill /f /im node-bridge.exe
# 3. 覆盖 v1.3.0
# 4. 计划任务/服务启动参数加 --identity：
#    --identity %USERPROFILE%\.dsh\identity-<NODE>.json
# 5. 启动 → 验证
type %USERPROFILE%\.dsh\identity-<NODE>.json   # 应含 device_id + token
curl http://100.120.203.20:8792/nodes/<NODE> | findstr device_id
```

### 第 3 步：安装 dsh-tools
```powershell
# 放 %USERPROFILE%\.dsh\tools\dsh-tools.exe
dsh-tools.exe ledger   # 验证（列出版本）
```

### 第 4 步：安装插件（注入式核心）
**方案 A：官方入口（优先）**
```powershell
# 找 dsh 命令
where /r "C:\Program Files\CLD" dsh 2>nul
set DSH=<完整路径>
# 依赖序：agent-way 先，central-inbox 后
%DSH% plugin --profile web add git+https://github.com/coreyleung-art/dsh-plugin-agent-way.git#v1.3.0
%DSH% plugin --profile web add git+https://github.com/coreyleung-art/dsh-plugin-central-inbox.git#v0.1.2
```

**方案 B：完整包解包（GitHub 不通时）**
```powershell
tar -xzf dsh-plugin-agent-way-full-bundle-v1.3.0.tar.gz -C %USERPROFILE%\.dsh\profiles\web\node_modules\
tar -xzf dsh-plugin-central-inbox-full-bundle-v0.1.2.tar.gz -C %USERPROFILE%\.dsh\profiles\web\node_modules\
# 解出 package/ → 改名 dsh-plugin-agent-way / dsh-plugin-central-inbox
# profile package.json 的 bundles 追加两项
```

### 第 5 步：环境变量（Windows 永久）
```powershell
setx DSH_NODE_ID <NODE>
setx CENTRAL_INBOX_SSE http://100.120.203.20:8803/events
setx CENTRAL_AGENT <本机中枢会话id>
```
> ⚠️ **关键**：CENTRAL_AGENT 必须显式配置（不能依赖自动找第一个会话）——否则消息注入错目标，双向不通（i9 踩坑根因）

### 第 6 步：验证
```powershell
%DSH% --profile web --dump-config 2>nul | findstr /C:"agent-bus" /C:"central-inbox"
# 应见 - id: agent-bus 和 - id: central-inbox
node --input-type=module -e "import('file:///%USERPROFILE%/.dsh/profiles/web/node_modules/dsh-plugin-central-inbox/lib/index.js').then(m=>console.log('OK',m.name)).catch(e=>console.log('FAIL',e.message))"
# 应输出 OK central-inbox
```

### 第 7 步：重启 CLD（用户操作）
重启后会话应拥有 agentBus 工具（agent_send/agent_peers/agent_light）

### 第 8 步：双向注入验证 + 回报
```powershell
# mac 发测试 → 节点应收到注入（看黑板 notes/<NODE>/verify-*）
# 节点回报：
curl -s -X PUT http://100.120.203.20:8792/notes/mac-mini/deploy-result-<NODE> -H "Content-Type: application/json" --data-binary @resp.json
```

## 四、已知坑（必须避免）

| # | 坑 | 后果 | 正确做法 |
|---|-----|------|---------|
| 1 | **物理复制插件进 CLD runtime** | 不加载（CLD 官方入口才是正解）| 用 dsh plugin 或完整包解 profile |
| 2 | **CENTRAL_AGENT 不显式配置** | 注入错目标，双向不通 | setx CENTRAL_AGENT <中枢会话id> |
| 3 | **central-inbox 用 lite 降级** | 只写文件不注入（轮询式）| 用完整版（agentBus 注入式）|
| 4 | **peerDeps 缺失** | CLD 启动崩 | 完整包已含依赖快照 |
| 5 | **DSH_NODE_ID 写 .env** | bootstrap-only 崩溃 | 用 setx（Windows）/ launchctl（mac）|
| 6 | **Windows Set-Content 写 JSON 带 BOM** | dsh dump-config JSON.parse 失败 | 必须无 BOM UTF-8 重写（python/VS Code 保存）|
| 7 | **setx 后 explorer 不刷新** | CLD 从 explorer 继承旧环境缺新变量 | 重启 explorer / 注销重登 / 启动脚本注入 |
| 8 | **完整包带 package/ 前缀** | Windows tar 解压兼容问题 | 扁平包（build-bundle.sh 已改：根目录直接文件）|
| 9 | **GitHub release asset 可能传错** | 下载 4KB 假包解压失败 | 下载后校验大小（central-inbox ~4KB 正常，agent-way ~450KB），genebank 兜底 |

## 五、验收标准

| 项 | 检查 |
|----|------|
| node-bridge identity | nodes/<NODE> 有 device_id |
| 插件注入式 | 会话有 agent_send/agent_peers（agentBus 工具）|
| mac→节点 | 黑板 notes/<NODE>/verify-* 被注入会话 |
| 节点→mac | 节点写 notes/mac-mini/* → mac central-inbox 注入中枢 |

## 六、关联

- install-playbooks/（通用 playbook 库）
- docs/m1-git-url-install-path（git URL 安装）
- agent-bus-principles.md（central-inbox 必须显式 CENTRAL_AGENT）

---
*泛化：新节点只需替换 <NODE>（节点名）+ <本机中枢会话id>，其余流程不变*
