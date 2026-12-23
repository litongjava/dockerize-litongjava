---
name: Xray VLESS 本地转发测试超时
description: Xray 26.12.22 通过配置检查且已监听端口，但访问同一网络命名空间内的测试服务时超时。
---

## Symptom

VLESS 测试用户已配置，容器能直接访问 `127.0.0.1:80` 上的 Nginx，但通过 Xray 请求同一地址时超时。

## Cause

Xray 26.12.22 的 [Freedom 默认安全策略](https://xtls.github.io/config/outbounds/freedom.html) 会阻止来自 VLESS 入站、目标为私有或保留 IP 的请求，包括回环地址。

## Fix

仅在临时测试配置的 Freedom 出站 `settings.firewall` 中添加规则 `{"action":"allow","network":"tcp","ip":["127.0.0.1/32"],"port":80}`。将该配置只读挂载到 `/opt/xray/config.json`，保留镜像默认策略。

## Verification

在 linux/amd64 上让 Nginx 与 Xray 共享网络命名空间。使用临时用户通过 `10086/tcp` 访问 Nginx，增加上述测试规则后收到 HTTP 200。测试结束后移除容器和临时配置。
