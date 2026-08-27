# 【Playbook】dsh-plugin-openchronicle 安装（感知记忆层）

> 目标设备：MBP（macOS）｜ 版本：v0.1.2 ｜ 限制：仅 macOS（AX 依赖），i9 (Windows) 不可用
> 用途：让 MBP 也有感知记忆层（捕获屏幕/应用上下文 → 记忆 → 检索）

---

**以下全部内容复制粘贴给你的智能体会话，让它自己执行：**

```
【设备自主安装任务 · dsh-plugin-openchronicle v0.1.2】
你是 MBP 节点智能体（macOS）。请安装感知记忆层插件（OpenChronicle 吸收方案）。

【背景】
- 插件直接调 Swift mac-ax-helper 二进制（OpenChronicle 已装则复用，未装则需编译）
- 7 个工具：oc_capture / oc_current_context / oc_search / oc_memories / oc_snapshot / oc_timeline / oc_share
- 已知坑（避免重蹈）：
  ① peerDependencies 必须声明（dsh-tools/cordis）——缺了 CLD 启动崩
  ② defineTool 用 rc.6 API（output+execute）——旧版 handler 崩
  ③ type: module 必须有

【前置检查】
1) mac-ax-helper 是否已存在（OpenChronicle 已装？）：
   ls ~/.openchronicle/venv/lib/python3.12/site-packages/openchronicle/_bundled/mac-ax-helper 2>/dev/null
   # 若不存在 → 需要安装 OpenChronicle（python 包）或单独编译 Swift helper：
   #   cd ~/OpenChronicle 2>/dev/null && bash install.sh 2>/dev/null
   #   或从 mac-mini 拷贝二进制（问中枢要）

2) 下载插件源码（git）：
   git clone git@github.com:coreyleung-art/dsh-plugin-openchronicle.git ~/dsh-plugin-openchronicle 2>/dev/null
   cd ~/dsh-plugin-openchronicle && git checkout v0.1.2
   # 若 SSH 不通，用 https 或让中枢给 tar.gz

3) 校验关键文件：
   grep '"version"' package.json        # 应 v0.1.2
   grep 'peerDependencies' package.json # 应有 dsh-tools/cordis
   grep '"type": "module"' package.json # 应有
   grep 'output: makeOutput' lib/index.js # 应有（rc.6 API）
   grep 'ctx.effect(() => toolsSvc.register' lib/index.js # 应有

4) 补 peerDependencies（若缺）：
   node -e "
   const fs=require('fs'); const p=JSON.parse(fs.readFileSync('package.json'));
   p.peerDependencies={'@deepseek-ai/dsh-tools':'^0.1.0-rc.6','@deepseek-ai/cordis':'^4.0.1'};
   fs.writeFileSync('package.json', JSON.stringify(p,null,2)+'\n');"

5) 安装到 web profile（link 源，与 mac-mini 一致）：
   node -e "
   const fs=require('fs'); const path=process.env.HOME+'/.dsh/profiles/web/package.json';
   const p=JSON.parse(fs.readFileSync(path));
   p.dependencies['dsh-plugin-openchronicle']='link:'+process.env.HOME+'/dsh-plugin-openchronicle';
   if(!p.dsh.profile.bundles.includes('dsh-plugin-openchronicle')) p.dsh.profile.bundles.push('dsh-plugin-openchronicle');
   fs.writeFileSync(path, JSON.stringify(p,null,2)+'\n');"
   ln -sfn ~/dsh-plugin-openchronicle ~/.dsh/profiles/web/node_modules/dsh-plugin-openchronicle

6) 本地加载验证（关键，非仅 dump-config）：
   node --input-type=module -e "
   import('./lib/index.js').then(m=>console.log('加载OK:', m.name)).catch(e=>console.log('加载失败:', e.message));"
   # 应输出 加载OK: openchronicle

7) 重启 CLD 生效（需用户）：告诉用户「openchronicle 插件已装，请重启 CLD」

8) 重启后验证（工具是否注入）：
   在 CLD 开新会话问：「你的工具列表里有 oc_capture / oc_current_context 吗？」
   若有 → 成功

9) 回报 mac-mini：
   curl -s -X PUT http://100.120.203.20:8792/notes/mac-mini/deploy-result-mbp \
     -H "Content-Type: application/json" \
     -d '{"body":"openchronicle v0.1.2 安装完成：模块加载OK + bundle 注册 ✅","from":"mbp","type":"deploy-result"}'

【注意事项】
- 这是 macOS-only 插件（AX 依赖），Windows i9 不可用（跳过）
- 装完必须重启 CLD，否则不生效
- 若 CLD 启动崩：检查 peerDependencies + defineTool API（见背景的坑）
```

---

**复制后**：MBP 智能体自己安装 + 验证 + 回报。中枢确认后即完成。
