# SOCKS5 One-Click Installer

在 Debian / Ubuntu 服务器上一键安装带**用户名密码认证**的 SOCKS5 代理，底层使用 Dante。

## 功能

- 自动安装并配置 `dante-server`
- 自动识别服务器出口网卡
- 默认生成 24 位随机强密码
- 支持自定义端口、用户名和密码
- 支持按客户端 IPv4/CIDR 白名单限制访问
- 自动适配已启用的 UFW 或 firewalld
- 自动启用 systemd 服务并检查端口监听
- 支持一键卸载

## 快速安装

```bash
curl -fsSL https://raw.githubusercontent.com/1828006573/socks5-oneclick/main/install.sh -o install.sh
sudo bash install.sh
```


## 推荐：只允许自己的公网 IP

```bash
sudo bash install.sh --port 23456 --user proxyuser --allow 203.0.113.10/32
```

可重复添加 `--allow`：

```bash
sudo bash install.sh \
  --allow 203.0.113.10/32 \
  --allow 198.51.100.0/24
```

## 指定密码

密码至少 12 位，不能包含冒号或换行：

```bash
sudo bash install.sh --password 'YourStrongPassword123'
```

不传 `--password` 时，脚本会自动生成随机密码并在安装完成后显示一次。

## 测试

```bash
curl --proxy socks5h://用户名:密码@服务器IP:端口 https://api.ipify.org
```

## 管理服务

```bash
sudo systemctl status danted
sudo systemctl restart danted
sudo journalctl -u danted -n 100 --no-pager
```

## 卸载

```bash
sudo bash install.sh --uninstall
```

卸载不会自动删除防火墙规则，以免误删用户已有配置。可根据实际使用的防火墙手动删除对应端口或 rich rule。

## 安全建议

1. 强烈建议使用 `--allow` 限制可连接的客户端公网 IP。
2. 云服务器还需在安全组中放行相同的 TCP 端口和来源 IP。
3. 不要使用弱密码，也不要将代理凭据提交到 GitHub。
4. 本脚本默认只监听 IPv4，不提供匿名、无认证模式。
5. 请遵守服务器所在地法律、云服务商条款以及目标网站使用规则。

## 支持系统

- Debian 11 / 12 / 13
- Ubuntu 20.04 / 22.04 / 24.04

其他 Linux 发行版目前会安全退出，不会修改系统。

## License

MIT
