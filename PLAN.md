# 币圈信号频道监控 · 方案备忘（2026-12-01 晚定稿）

频道：https://t.me/biquanxinhao/5 （公开频道，预览页 t.me/s/biquanxinhao）

## 已拍板的 12 条
1. 数据源：手机不挂 VPN（没有机场），GitHub 因谷歌登录进不去 —— 弃用
2. 判定：只推「信号强度＝强」的帖子
3. 推送内容：原文全抄，不加工
4. 时间：全天推送；只走通知栏，不做强提醒/不弹窗
5. 通知落地：DSH Go App 的系统通知（不是 Telegram）
6. 延迟：1 分钟内
7. 认不出但像信号：推一条「没看懂，你自己看」
8. 汇总：不做
9. 故障（断线/取不到数）：立刻通知
10. 仓库：可以公开
11. 授权：不需要 GitHub 了
12. 速度方案：要 1 分钟 → 用 Cloudflare 定时器

## 新架构（待搭建）
Cloudflare Worker（cron 每分钟，海外可直连 t.me）
  → 解析出「强」信号
  → 写入 Gitee 公开仓库的 signals.json
  → 手机端 DSH Go 插件每 30–60s 轮询 Gitee
  → 发系统通知

## 实测结论（在这台手机上）
- 直连不通：t.me、api.telegram.org、r.jina.ai、workers.dev、rsshub 系镜像
- 直连可用：baidu、github.com、api.github.com、raw.githubusercontent.com、cdn.jsdelivr.net、gitee.com、corsproxy.io（要 key）
- tg.i-c-a.su 可达但被限流（FLOOD_WAIT 4h+），不可靠

## 明天从哪继续
第一步：注册 Gitee（手机号）→ 建公开仓库 `biquan-signal`
第二步：注册 Cloudflare（QQ 邮箱）
第三步：拿 Gitee token + Cloudflare token，之后全自动搭建
备注：手机端通知用 dsh-go-plugin 写原生插件轮询
