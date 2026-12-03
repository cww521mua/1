# User Instruction Memory

This file records user instructions, preferences, and teachings for reference in future interactions.

## Format

[Summary]
- Date: YYYY-MM-DD
- Context: scenario
- Instructions / Knowledge:
  - line by line points

## Entries

[Project Knowledge Summary]
- Date: 2026-12-03
- Context: 移植 qq-farm-bot-li 游戏活动到本仓库后的部署与联调
- Category: Operations & Deployment / Build Methods
- Instructions:
  - core 的 `pnpm dev` = `tsx client.ts`，无热重载；改后端代码后必须 kill 并重启 core 才生效
  - 本地预览：web vite (5173) 代理 /api 与 /socket.io 到 core (3007)；vite.config.ts 已配 allowedHosts `.monkeycode-ai.online`
  - 后台 API 测试：POST /api/login {username:admin,password:admin} 取 token，请求头同时带 x-admin-token 与 x-account-id
  - 账号启停端点：POST /api/accounts/:id/start、/stop（farm-routes.ts）
  - 平台凭据 helper 里存的 GitHub token 会过期；推送失败报 Invalid username or token 时，用临时 URL `https://x-access-token:<PAT>@github.com/...` 推送（PAT 由用户在聊天中提供，用完提醒吊销）
  - QQ 扫码登录在后台未开启（QQ扫码登录未开启）；账号连接失效（code=400 可能需要更新 Code）时需用户从 QQ 牧场小游戏重新取 Code，在账号管理里更新后启动
  - 写操作报「活动操作失败」时先查 /tmp/terminal_*.log 中上游真实异常（proto 未注册类型会报 undefined.encode），error-handler.ts 的 errorDetail 透传已修
