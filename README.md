# 代理与网络排查记录

本仓库记录 2026-08-13 在 macOS 上对终端代理、DNS 与网络连通性的排查结果，以及已应用的终端修复方式。

## 现象

- 终端中的 Git、curl 和依赖下载偶发断连或长时间等待。
- 直接访问 `github.com` 与 Google 等部分 HTTPS 站点时连接超时。

## 排查结论

| 项目 | 结果 |
| --- | --- |
| 活动网络 | Wi-Fi（`en0`），已获取局域网 IP 与默认网关 |
| DNS | 工作正常；路由器 DNS 查询约 7 ms，已配置的 IPv6 DNS 查询约 3–10 ms |
| 可访问端点 | `api.github.com`、npm registry 的 HTTPS 请求约 0.32 秒完成 |
| 异常端点 | 直连 `github.com:443` 约 8 秒超时 |
| 本地代理 | FlClash 正在监听 `127.0.0.1:7890` |
| 经代理验证 | `github.com` HTTPS 返回 200，约 0.46 秒；Git `ls-remote` 成功 |

根因不是 DNS 故障：终端没有设置代理环境变量，而部分开发站点的直连流量被网络侧阻断或丢弃。FlClash 已正常运行，但其代理设置没有传递给终端进程。

## 已实施修复

在 `~/.zprofile` 中加入了以下可开关的终端代理配置：

```zsh
proxy_on() {
  export http_proxy='http://127.0.0.1:7890'
  export https_proxy="$http_proxy"
  export all_proxy="$http_proxy"
  export HTTP_PROXY="$http_proxy"
  export HTTPS_PROXY="$http_proxy"
  export ALL_PROXY="$http_proxy"
  export no_proxy='localhost,127.0.0.1,::1,*.local,192.168.0.0/16,10.0.0.0/8,172.16.0.0/12'
  export NO_PROXY="$no_proxy"
}

proxy_off() {
  unset http_proxy https_proxy all_proxy HTTP_PROXY HTTPS_PROXY ALL_PROXY no_proxy NO_PROXY
}

proxy_on
```

新开终端后会自动启用代理。FlClash 必须保持运行。

## 日常操作

确认代理：

```zsh
echo $https_proxy
# 预期：http://127.0.0.1:7890
```

临时直连：

```zsh
proxy_off
```

恢复代理：

```zsh
proxy_on
```

快速验证：

```zsh
curl -I https://github.com
git ls-remote https://github.com/git/git.git HEAD
```

## 注意事项

- 关闭 FlClash 后，终端仍会尝试连接本机代理端口；需要启动 FlClash，或先执行 `proxy_off`。
- 不建议为此问题手动替换系统 DNS；此次测试中 DNS 解析稳定且快速。
- 若 FlClash 的 HTTP 端口变化，请将 `~/.zprofile` 中的 `127.0.0.1:7890` 更新为新端口，然后执行 `source ~/.zprofile` 或新开终端。
