# rssbot

iovxw/rssbot 的个人 fork，由 GitHub Release 的二进制部署，仅自用。

## 已评估的安全问题

扫描依赖或做安全检查时先看这里，结论没有失效就不用重复上报。

- **没有配置 `--admin`**：不需要。2026-12-26 起在 BotFather 打开了 Bot Settings → Access →「Restrict bot usage」，由 Telegram 限制只有 bot 主人能使用。
- **`Cargo.lock` 里的旧依赖漏洞**（quick-xml、openssl、hickory、rustls 等，2026-12-26 扫出 55 条）：暂不处理。主要风险是解析恶意 RSS 导致拒绝服务，而订阅源现在只能由本人添加；容器另有内存上限。

以下情况要重新评估：关闭了上述访问限制，或把 bot 开放给别人；出现可远程执行代码、且解析 RSS 或发起 HTTPS 请求就能触发的漏洞。

下次发版时顺便升级依赖。改依赖后要重新发 Release 并更新部署引用的版本，只改 `Cargo.lock` 不影响线上。

## 验证

需要 nightly Rust 和子模块（`git submodule update --init`）：`cargo test`；改了 `locales/` 再分别用 `LOCALE=zh` 和 `LOCALE=en` 跑 `cargo check`。
