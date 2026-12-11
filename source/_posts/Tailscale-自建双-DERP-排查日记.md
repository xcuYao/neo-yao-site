---
title: Tailscale 自建双 DERP 排查日记：DNS 负缓存、Docker 端口映射与 STUN 假 IP
date: 2026-12-11 16:00:00
tags:
  - Tailscale
  - DERP
  - Docker
  - 网络排查
cover: /images/tailscale-dual-derp/cover-card.jpg
---

![Tailscale 双 DERP](/images/tailscale-dual-derp/cover.jpg)

国内用 Tailscale，官方 DERP 中继都在海外（香港、东京、旧金山等，延迟普遍 180～300ms），跨网打洞慢、遇上严苛 NAT 中继体验也很差。最近把腾讯云和华为云两台 2G 小机器凑成了一套「双国内自建 DERP 互备」，统一走非标端口 `TCP 1443` / `UDP 13478` 并开启 `-verify-clients` 防白嫖。

本来以为 `curl https://derp-tx.example.com:1443/` 返回 200 就大功告成了，结果在 Mac 上实际用起来连续挖出几个非常隐蔽的坑。把这次从证书、DNS 负缓存到 Docker UDP STUN 假 IP 的完整排查过程记下来，方便以后回看。

## 1. 整体架构（双云互备）

| 节点 | 部署方式 | 监听端口 | 证书签发与续期 | IP 栈 |
| --- | --- | --- | --- | --- |
| 腾讯云（Region 901） | Docker `fredliang/derper` | TCP 1443 / UDP 13478 | 宿主机 Certbot（HTTP-01）+ Hook 自动同步 | IPv4 + IPv6 |
| 华为云（Region 900） | 原生 `derper` + systemd | TCP 1443 / UDP 13478 | `acme.sh`（DNS-01）自动续期并重启服务 | IPv4 |

之所以统一避开 `80/443` 改用高位端口，是因为国内云机房对未在该云厂商做接入备案的域名会直接拦截 `80` 和 `443`。

## 2. 坑一：华为云 80 端口被拦，用 DNS-01 实现全自动续期

![坑一：华为云 80 端口被拦，证书改走 DNS-01](/images/tailscale-dual-derp/pitfall-1-dns01.jpg)

华为云这台之前试过 `derper -certmode letsencrypt`（走 80 端口 HTTP-01），因为域名未在华为云接入备案，Let's Encrypt 验证请求直接吃 403。

换成 **DNS-01** 后彻底绕开了服务器端口限制——CA 不再连你的机器，而是要求在域名 DNS 里加一条临时 `_acme-challenge` TXT 记录，验完即删：

- 在 DNS 所在云厂商新建最小权限编程子账号（仅授予 DNS 记录增删改查权限，隔离主账号风险）。
- 在华为云安装 `acme.sh`，默认 CA 切到 Let's Encrypt，签发并绑定自动安装与重启钩子：

```bash
export Tencent_SecretId="<你的_SecretId>"
export Tencent_SecretKey="<你的_SecretKey>"

/root/.acme.sh/acme.sh --set-default-ca --server letsencrypt
/root/.acme.sh/acme.sh --issue --dns dns_tencent -d derp-hw.example.com

/root/.acme.sh/acme.sh --install-cert -d derp-hw.example.com \
  --key-file       /var/lib/derper/certs/derp-hw.example.com.key \
  --fullchain-file /var/lib/derper/certs/derp-hw.example.com.crt \
  --reloadcmd      "systemctl restart derper"
```

对应的 systemd 启动命令关掉无用的 HTTP 端口，开启客户端校验：

```bash
/usr/local/bin/derper \
  -hostname derp-hw.example.com \
  -a :1443 -http-port -1 -stun-port 13478 \
  -certmode manual -certdir /var/lib/derper/certs \
  -verify-clients
```

这样每 60 天由 root `crontab` 自动走 DNS-01 续期并重启 `derper`，原生部署内存只占 14MB 左右，非常轻。

## 3. 坑二：服务端一切正常，Mac 上 `netcheck` 却死活连不上

![坑二：Mac 休眠唤醒后 DNS 负缓存，derpMap 写死 IP](/images/tailscale-dual-derp/pitfall-2-dns-cache.jpg)

双节点搭好后，从华为云和腾讯云互相跑 `tailscale netcheck` 都是 `27～31ms`，但回到自己 Mac 上跑 `tailscale netcheck`，腾讯云节点延迟一片空白：

```text
* Nearest DERP: hw-ecs
* DERP latency:
    -  hw: 48.8ms  (hw-ecs)
    - sfo: 179.8ms (San Francisco)
    ...
    - ubt:         (tx-ubt)   <-- 空白，连不上
```

### 排查过程

一开始怀疑是腾讯云多了 IPv6（AAAA）或防火墙拦截，结果加上 `--verbose` 一看，真相直接写在日志里：

```bash
tailscale netcheck --verbose
# 关键报错：
# DNS lookup error for "derp-tx.example.com" (node "tx-ubt-1" region 901): lookup derp-tx.example.com: no such host
```

诡异的是，直接用 `dig` 问本机全部 3 个上游 DNS（Tailscale `100.100.100.100`、路由器 IPv4、路由器 IPv6）都能正常返回 `NOERROR` 和正确 IP，唯独 macOS 系统缓存查询返回空：

```bash
dscacheutil -q host -a name derp-tx.example.com   # 输出为空
```

临时清一次 macOS DNS 缓存（`sudo dscacheutil -flushcache && sudo killall -HUP mDNSResponder`）确实能立刻恢复；但过了几天换了个 Wi-Fi，同样的问题**又复发了**。

### 根因：Tailscale DNS 的「鸡生蛋」自举死锁

Mac 开启了 Tailscale DNS（`100.100.100.100` 优先级高于本地网卡 DNS）。每当电脑**休眠唤醒或切换 Wi-Fi**，网卡刚恢复的一瞬间 Tailscale 就立刻去解析 `derpMap` 里的域名，一旦那一刻上游还没就绪，macOS 的 `mDNSResponder` 就会把「查无此域名」牢牢放进负缓存里，之后一直报 `no such host`。

### 治本方案：在 `derpMap` 里显式写明 `IPv4` / `IPv6`

翻了一下 `tailscale debug derp-map`，发现 Tailscale 官方全球节点**每一个都显式写了 `IPv4` / `IPv6`**，根本不靠客户端临时做 DNS 解析。

在 Tailscale Admin Console 的 ACL `derpMap` 中补上固定 IP（保留 `HostName` 用于 TLS 证书 SNI 校验）：

```json
"900": {
  "RegionID": 900,
  "RegionCode": "hw",
  "RegionName": "hw-ecs",
  "Nodes": [
    {
      "Name": "hw-ecs-1",
      "RegionID": 900,
      "HostName": "derp-hw.example.com",
      "IPv4": "198.51.100.20",
      "STUNPort": 13478,
      "DERPPort": 1443
    }
  ]
},
"901": {
  "RegionID": 901,
  "RegionCode": "ubt",
  "RegionName": "tx-ubt",
  "Nodes": [
    {
      "Name": "tx-ubt-1",
      "RegionID": 901,
      "HostName": "derp-tx.example.com",
      "IPv4": "203.0.113.10",
      "IPv6": "2001:db8::10",
      "STUNPort": 13478,
      "DERPPort": 1443
    }
  ]
}
```

保存后**连 macOS 缓存都没清**，`tailscale netcheck` 几秒内立刻恢复正常，休眠切网也不再受 DNS 负缓存影响。

## 4. 坑三：最隐蔽的暗坑——Docker 端口映射让 STUN 报出假内网 IP

![坑三：Docker 端口映射让 STUN 报出 172.18.0.1，改成 host 网络](/images/tailscale-dual-derp/pitfall-3-stun.jpg)

刚修完 DNS，再看 `tailscale netcheck` 的输出时，又注意到一个非常反常的细节：当 `Nearest DERP` 变成腾讯云 `tx-ubt` 时，上面那行探测到的本机 IPv4 竟然变成了内网地址：

```text
* UDP: true
* IPv4: yes, 172.18.0.1:49745        <-- 假的！这是 Docker 网桥网关
* Nearest DERP: tx-ubt
    - ubt: 52.6ms  (tx-ubt)
    -  hw: 52.9ms  (hw-ecs)
```

而在腾讯云本机跑 `netcheck` 时，显示的同样是 `172.18.0.1`；反观走华为云节点时，就能准确报出家庭宽带真实的公网 IPv4。

### 为什么会这样？

Tailscale 的 **STUN** 就像一面镜子：客户端往 DERP 的 UDP 端口发包，DERP 看到来包的源 IP:端口后原样告诉客户端，客户端再拿这个真实公网地址去和别的设备打洞（P2P 直连）。

对比两台机器的包路径，原因一目了然：

```text
【华为云：原生部署】
客户端(192.0.2.88) ──UDP:13478──▶ 宿主机 derper（直接看到真实源 IP: 192.0.2.88）

【腾讯云：Docker 默认 bridge + ports 映射】
客户端(192.0.2.88) ──UDP:13478──▶ 宿主机 docker-proxy ──SNAT(源改为 172.18.0.1)──▶ 容器 derper(172.18.0.2:3478)
                                                                                 └─ 傻傻地把 172.18.0.1 当成客户端公网 IP 报回去
```

因为腾讯云 `docker-compose.yml` 写了 `ports: - "13478:3478/udp"`，UDP 包经过宿主机 `docker-proxy` 转发进 `172.18.0.x` 虚拟桥接网段时做了 SNAT，源 IP 被改成了 Docker 网桥网关 `172.18.0.1`。虽然中继还能通，但腾讯云的 IPv4 STUN 打洞辅助功能实际上是废的。

### 解法：切到 `network_mode: host`

撤掉 `ports:` 端口映射，让容器直接共用宿主机网络栈，环境变量直接绑定宿主机实际端口（记得把 `DERP_HTTP_PORT` 设为 `-1`，避免跟宿主机 Nginx 的 `80` 端口冲突）：

```yaml
services:
  derper:
    image: fredliang/derper
    container_name: derper
    restart: always
    network_mode: host
    environment:
      - DERP_CERT_MODE=manual
      - DERP_ADDR=:1443
      - DERP_CERT_DIR=/app/certs
      - DERP_HTTP_PORT=-1
      - DERP_STUN=true
      - DERP_STUN_PORT=13478
      - DERP_DOMAIN=derp-tx.example.com
      - DERP_VERIFY_CLIENTS=true
    volumes:
      - /var/run/tailscale/tailscaled.sock:/var/run/tailscale/tailscaled.sock
      - /home/ubuntu/derper/certs:/app/certs
```

重建容器后用 `ss -tulpn` 确认监听进程已从 `docker-proxy` 变为 `derper` 本身：

```text
udp   UNCONN 0  0  *:13478  *:*  users:(("derper",...))
tcp   LISTEN 0  0  *:1443   *:*  users:(("derper",...))
```

再次在 Mac 本机和腾讯云复测 `tailscale netcheck`：

```text
* UDP: true
* IPv4: yes, 192.0.2.88:28769         <-- 恢复真实公网 IPv4
* IPv6: yes, [2001:db8:cafe::1]:65160
* Nearest DERP: tx-ubt
    - ubt: 46.2ms  (tx-ubt)
    -  hw: 46.3ms  (hw-ecs)
```

两端 STUN 均立刻报出真实公网 IPv4，不再出现 `172.18.0.1`。

## 5. 顺手厘清两个实用问题

### 怎么看 Tailscale 内部到底走了直连还是中继？

- `tailscale status`：看每个节点后面写的是 `direct <IP:端口>`（P2P 直连）还是 `relay "hw"` / `relay "ubt"`（走自建 DERP 中继）。
- `tailscale ping <节点名>`：能现场看到第 1 个包先走 `via DERP(ubt)` 秒通，下一秒打洞成功后自动切到 `via <公网IP:端口>` 直连。

### 家里大部分节点都能 `direct`，自建 DERP 是不是白搭了？

并不是：

1. **打洞与首包加速**：哪怕最终是 `direct`，建连前的 STUN 探测和第 1 秒首包仍走 DERP；国内 45ms 比海外 240ms 快 5 倍，打洞更快、连接无卡顿。
2. **出门后的兜底**：在公司严格防火墙、酒店双层 NAT 或手机 5G 蜂窝网下，P2P 经常打不通，此时国内双 DERP 就是流畅访问家里 NAS 和远程桌面的主力通道。

## 6. 自建 DERP 避坑 Checklist

1. **未接入备案的国内云主机**：不要用 `80/443`，改高位端口 + `acme.sh` 最小权限子账号 DNS-01 自动续期。
2. **ACL `derpMap` 务必写明 `IPv4` / `IPv6`**：避免客户端开启 Tailscale DNS 后在切网/唤醒时触发系统 DNS 负缓存死锁。
3. **Docker 部署优先用 `network_mode: host`**：不要用桥接 `ports:` 映射 UDP STUN 端口，否则 `docker-proxy` 会把源 IP 改写成 `172.x.0.1`，坑掉 IPv4 打洞。
4. **记得加 `-verify-clients`**：挂载宿主机 `tailscaled.sock`，防止自建 DERP 被扫出来白嫖流量。
5. **排障先跑 `tailscale netcheck --verbose`**：比盲猜网络和防火墙快十倍。
