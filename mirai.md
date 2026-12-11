## 自构建

oss:cli_proxy
- What:
  - 核心 fork 为 [laaaaaaaaaxxxx/CLIProxyAPI](https://github.com/laaaaaaaaaxxxx/CLIProxyAPI)，上游为 [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)；`custom` 初始基线为 [v8.0.36](https://github.com/router-for-me/CLIProxyAPI/tree/20c9095cac089c6a8e40554debe4dd8a19d4c14f)，当前基线为 [v8.1.13](https://github.com/router-for-me/CLIProxyAPI/tree/2609fdf2c93df26c4178528166f14f9248c4f1b2)。

oss:分支
- What:
  - 两个 fork 均以 `main` 保留上游镜像，`custom` 承载自有补丁。
- How:
  - 同步时
    -- `main` → 服务端 fast-forward 到上游 main
    -- `custom` → rebase 到上游 release tag，补丁逐条重放；上游已实现的部分取上游
- Rules:
  - 同步基线为上游 release tag，不是上游主线头。
- status:
  - 2026-11-19 两个 fork 同步到 CLIProxyAPI v8.0.78、kiro-ha v0.9.21；sgtx02 先换核心镜像、观察 30 分钟后换插件 `0.9.21-mirai.1-sync.20261119.9c566a53`，候选与线上验收通过，见 [[upstream_sync_20261119_result.json]]。
  - 2026-11-19 kiro-ha `custom` 已强推为 `9c566a53`（自 `9976d89`），较上游 v0.9.21 多 3 个补丁提交。
  - 2026-12-03 两个 fork 同步到 CLIProxyAPI v8.1.13、kiro-ha v0.9.22；sgtx02 先换核心镜像、观察 30 分钟后换插件 `0.9.22-mirai.1-sync.20261203.77904712`，候选与线上验收通过，见 [[upstream_sync_20261203_result.json]]。
  - 2026-12-04 kiro-ha `custom` 已强推为 `77904712`（自 `9c566a53`），较上游 v0.9.22 多 4 个补丁提交。
  - 2026-12-07 kiro-ha `custom` 快进到 `83ceb97`（自 `77904712`），较上游 v0.9.22 多 6 个补丁提交；线上插件取自其中的 `911d907d`。

oss:部署
- What:
  - 正式实例部署于新加坡 sgtx02。
- How:
  - 管理实例与接入客户端的地址 → [[cliproxyapi]]。

---

## cli_proxy 补丁

patch:管理页避开奶昔 BT 关键词审计（EPY-1096）
- What:
  - 关闭管理页自动更新，`management.html` 中 `announce`／`Announce` 统一换成 `proclaim`／`Proclaim`。
- Why:
  - 奶昔节点会卡住明文 HTTP 里含 BT 关键词的连接；管理页首个 `announce` 在第 745,104 字节，加载停在 745 KB，见 [[epy1096_panel_keyword_audit.json]]。
- Rules:
  - 手动升级管理页后重做替换，替换前确认文件里原本没有 `proclaim`。
- status:
  - 2026-11-19 sgtx02 已替换 19 处，经奶昔 HK 18 完整加载 3/3、浏览器源码编辑器无报错；`disable-auto-update-panel` 已写入配置，见 [[epy1096_panel_keyword_audit.json]]。
  - 2026-11-19 原地换文件导致配置监听失效，按原规格重建 Pod 后启动日志确认自动更新已跳过、配置监听恢复；页面哈希未变，经奶昔加载与 API 调用通过，见 [[epy1096_panel_keyword_audit.json]]。
  - 2026-11-19 核心升到 v8.0.78 后页面哈希不变、自动更新仍跳过，经奶昔 Hong Kong 13 完整加载 3/3；种子配置已补 `disable-auto-update-panel`，见 [[upstream_sync_20261119_result.json]]。
  - 2026-12-03 核心升到 v8.1.13 后页面哈希不变、自动更新仍跳过，见 [[upstream_sync_20261203_result.json]]。
