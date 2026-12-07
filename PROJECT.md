# 三宝订阅聚合系统

## 1. 项目简介
Cloudflare Workers 上的订阅聚合与节点管理。README 写明面向需要稳定国内线路、避免海外地址频繁切换的场景。默认分支 `main` 之外还有多条 CI 和修复分支。

## 2. 核心功能
README 与仓库文件能对应的部分：

- 合并多个订阅，协议包含 vless、vmess、trojan、ss
- 按城市分组，失败后进入 REJECT，避免落到海外节点
- 健康检查和节点清理
- Telegram 通知
- 管理页和二维码
- GitHub 上托管 `clash_config_optimized.ini`，避免被机场订阅覆盖
- `telegram-bot/` 子目录带自己的 `docker-compose.yml`
- `tests/`、`src/`、`public/`、`_worker.js`

## 3. 技术架构
- 运行环境：Cloudflare Workers
- 配置：`wrangler.toml`，另有 `workspace/wrangler.sample.toml`
- 存储：README 写 KV（主节点与访客）
- 定时：README 写 Cron `0 0 */3 * *`
- 通知：Telegram Bot API
- Node 包：根目录 `package.json`
- 没有传统 MySQL

## 4. 项目目录结构
- `src/`、`public/`、`_worker.js`：Worker 与页面
- `telegram-bot/`：机器人及其 Docker Compose
- `workspace/`：Worker 说明和示例配置
- `tests/`：测试
- `.github/`：CI
- `clash_config_optimized.ini`、`完整路由模板deepseek_json.json`：路由与规则材料
- `wrangler.toml`：部署配置

## 5. 核心业务流程
管理页写入订阅。Worker 合并节点并按城市和故障转移输出。国内节点不可用时按 README 的 Failover 落到 REJECT。定时任务做健康检查，结果经 Telegram 推送。

## 6. 部署说明
使用 Wrangler 部署 Worker。示例配置在 `workspace/wrangler.sample.toml`，正式绑定以 `wrangler.toml` 为准。机器人若单独跑，看 `telegram-bot/docker-compose.yml`。KV 和 Cron 必须在 Cloudflare 控制台或 wrangler 配置里已经存在，本文不猜测命名空间 ID。

## 7. 配置说明
需要在 Cloudflare 配置 KV、Cron 和 Telegram 通知所需的令牌。令牌只放在 Worker Secret 或本地未提交的环境文件中，不要写入本文件。

## 8. 当前项目状态
完整项目。存在多条历史分支，默认分支才是当前说明的依据。

## 9. 已知问题与注意事项
- CI 分支很多，不要从旧的 `copilot/*` 分支发布
- README 里的部署状态列表是空的，不能当成已经上线的证明
- 规则文件和 Worker 代码要一起改，避免只更新 ini

## 10. 项目维护建议
改分组策略时同步 `clash_config_optimized.ini` 和 Worker。发布前在默认分支跑仓库里的测试，而不是在一次性 CI 分支上改。

## 11. 文档核查信息
- GitHub 仓库：San-quan/muse-bob
- 核查分支：main
- 核查日期：2026-12-08
- 最新提交：9e1526cb3d539cad80ad7cfc515d8b67dbca08c2
- 依据：`README.md`、`wrangler.toml`、目录树
