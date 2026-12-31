# HARDENING — 本 fork 的安全规则

本仓库是 `gfydfhcf/wechat-ilink-muse-bridge` 的 fork，钉死在已审计版本
v1.3.4（上游 commit `127f267c`，2026-12-31 只读审计，中风险、条件性 GO）。

## 与上游的差异（hardened 分支）

1. 更新源（版本检查、release 下载）从作者仓库改指本 fork，
   作者账号被攻破也推不进本部署。
2. `.gitignore` 补全运行时数据排除（owner.json、pending/、processing/、
   队列与缓存文件等），防登录态误提交。
3. `AGENTS.md` 顶部加强制覆盖规则：微信里永不装更新、记忆合并不自动、
   后果动作回主聊天确认、hook-only 禁 keeper/systemd/Docker/示例 daemon。

## 更新流程（唯一允许路径）

1. 上游出新版后，先在主聊天审计 diff（网络外联、凭证处理、执行面）。
2. 审计通过才合并进本 fork 的 hardened 分支。
3. 在本 fork 发 release，release notes 附 `ilink.py sha256: <hash>` 一行
   （update-to 强制校验，缺失即拒绝）。
4. 部署侧才允许 update-to 本 fork 的 tag。永不在微信里回「安装更新」。

## 部署红线

- 只装在 Muse VM 内（真 Jett），不装 Oracle 小内存 VM 与 NAS。
- hook-only 试运行；数据目录与 hooks/state 手动确认 0700。
- 扫码绑定窗口（600 秒、首发者获胜）全程值守，自己发第一条并核对 owner id。
- 敏感文件不走微信通道（媒体加密无完整性保护）。
- 每条微信消息都会唤醒 Muse 本人，烧 Muse 额度，不是免费模型额度。
- GitHub 账号必须开双因素认证：本 fork 是部署的信任锚。
