# Changelog

## 1.0.1 — 2026-12-12

基于一次真实接入复盘：执行者只做通文本就宣布接通，媒体收发缺失
直到用户要用文件时才暴露。本版把「完整性」写成硬性标准，并补入实测坑。

### 新增

- `SKILL.md`「接入完成标准（强制）」：文本 + 出站图片/视频/文件
  （QQ 含语音）+ 入站附件下载 + 产物直接发回原渠道 + 守护/已回复登记，
  全部实测通过才算接通；缺项必须明说，不许用「已接通」概括。
- 微信大文件兜底（实测）：CDN 上传体约 >280KB 在部分网络下 HTTP 500，
  图片/视频/音频 ffmpeg 自动压缩，大文件拆 256KB 分片并附合并说明，
  上传失败换新 `upload_param` 重试。
- 微信连发限制（实测）：短时间连发触发 `errcode -2 prepare failed`，
  要求发送间隔、有限重试，持续 -2 请用户先发消息刷新回复窗口。
- 可靠性要求：适配器守护进程（常规重启静默）、已回复登记 +
  超时未回复自动重触发，写入必守不变量与故障速查。
- `references/wxclaw-integration.md` 新增 13.5 节汇总上述限制与策略；
  `references/qqbot-integration.md` 改为建议始终传 `file_name`（实测）。

## 1.0.0 — 2026-11-06

首个版本。

### 新增

- `SKILL.md` — 多渠道机器人适配器入口：触发场景、三层架构、接入流程、渠道差异、
  必守不变量、故障速查、配置参考、测试与验收。
- `references/qqbot-integration.md` — QQ 官方 Bot 全量接入指南：
  扫码绑定、AES-256-GCM 解密、AccessToken 刷新、WebSocket 网关/心跳/Resume、
  文本与 Markdown、富媒体上传、语音直传、附件下载、踩坑清单。
- `references/wxclaw-integration.md` — 微信 wxclaw / iLink Bot 全量接入指南：
  请求头三件套、扫码长轮询、getupdates 游标与去重、文本与富媒体发送、
  AES-ECB 上传/下载解密、多账号回填、诊断接口、踩坑清单。
- `references/protocol-cheatsheet.md` — 两个渠道的端点、请求头、payload、
  媒体映射、去重与状态上报并排速查。
- `references/adapter-contract.md` — 标准消息、BaseAdapter 契约、dispatch 投递顺序、
  Manager 生命周期、会话/产物/语音/管理员/推送，以及新增第三个渠道的骨架。
- `agents/openai.yaml` 与 `.codex-plugin/plugin.json` — 平台展示与插件元数据。
- `assets/icon-1024.png`、`icon-512.png`、`icon-256.png`、`icon-128.png` — 技能图标。
- `tools/make_icon.py` — 本地矢量图标生成脚本，可复现、可改色，不依赖外部服务。
- `README.md` — 安装、使用、目录结构、打包说明。

### 工程化

- `scripts/package_skill.py` — 本地与 CI 共用的打包脚本：校验 frontmatter、
  构建 `.skill` / `.zip` / Codex 插件包，并生成 `sha256sums.txt`。
- `.github/workflows/release.yml` — 推送 `v*` tag 或手动触发时，校验 tag 与
  `SKILL.md` 版本一致，自动打包并创建 / 更新 GitHub Release。
- `.gitignore` — 忽略 `dist/`、缓存与临时文件。

### 基线

内容对齐以下已跑通实现：

- `backend/app/channels/qqbot_adapter.py`
- `backend/app/channels/wxclaw_adapter.py`
- `backend/app/channels/base_adapter.py`
- `backend/app/channels/manager.py`
- `backend/app/api/v1/qqbot_login.py`
- `backend/app/api/v1/wxclaw_login.py`
- `backend/app/api/v1/channels.py`
