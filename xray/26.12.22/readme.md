# Xray-core 26.12.22

## 构建

在当前目录执行，支持 Linux amd64 和 arm64。

```sh
docker build -t litongjava/xray:26.12.22 .
```

## 运行

镜像默认监听 `10086/tcp`，不预设任何 VLESS 用户。复制配置并生成自己的 UUID：

```sh
cp config.json config.local.json
docker run --rm litongjava/xray:26.12.22 uuid
```

将 `config.local.json` 中的 `"clients": []` 改为 `"clients": [{"id": "生成的 UUID"}]`，然后只读挂载配置：

```sh
docker run -d --name xray -p 127.0.0.1:10086:10086 \
  -v "$PWD/config.local.json:/opt/xray/config.json:ro" \
  litongjava/xray:26.12.22
```

示例未启用加密，仅供本机测试。对外提供服务前请配置 TLS 或 REALITY。容器以 `nobody` 运行，挂载的配置文件需对该用户可读。

## 推送

```sh
docker push litongjava/xray:26.12.22
```
