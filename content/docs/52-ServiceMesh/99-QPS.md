---
weight: 99
title: "QPS"
---

# QPS

## 一、先明确：QPS 不是"一个数"

所有"某组件 QPS 是多少"的问题，答案都取决于 **报文大小 / 连接是否复用 / 是否 TLS / 开了几个插件 / 给了几个 CPU**。脱离这些前提的 QPS 数字没有参考价值。

| 指标 | 含义 | 什么时候用 |
|------|------|------------|
| **QPS** | Queries Per Second，每秒请求数 | 应用层接口容量 |
| **RPS** | Requests Per Second，每秒请求数 | 与 QPS 常混用；代理/网关厂商多用 RPS |
| **TPS** | Transactions Per Second | 完整业务事务；数据库/支付场景 |
| **CPS** | Connections Per Second | 短连接、TLS 握手能力（SSL TPS） |
| **并发数** | 同一时刻正在处理的请求数 | 与 QPS、延迟互相换算 |
| **PV** | Page View，页面浏览量；同一个人刷新 3 次算 3 次 | 从访问统计反推 QPS |
| **UV** | Unique Visitor，独立访客数（一般按天、按 cookie/设备去重） | 与 PV 一起看人均浏览深度 |
| **IP** | 独立 IP 数，按网络出口去重 | 粗略估算流量来源规模 |

两个必背换算：

```text
QPS      = 并发数 / 平均响应时间(秒)        # 例：1000 并发、50ms → 20,000 QPS
并发数    = QPS × 平均响应时间(秒)          # Little's Law

# 平均口径：一天 N 个请求，平均每秒多少个
日均 QPS  = PV / 86400                     # 86400 = 24 × 3600

# 峰值估算（二八原则：80% 的请求集中在 20% 的时间里）
峰值 QPS ≈ PV × 0.8 / (86400 × 0.2)
         = PV × 4    / 86400
         ≈ PV × 4.63e-5                    # 4.63e-5 就是 4/86400
```

看清这个化简结果：**二八原则等价于「峰值 = 日均的 4 倍」**（0.8 / 0.2 = 4）。业界常说的“按峰值的 3~5 倍留余量”与它同源，不是另一套算法。

---

## 二、网站的 QPS 是多少

### 2.1 需求侧：从访问量反推

| 日均 PV | 平均 QPS（PV / 86400） | 峰值 QPS（二八原则 × 4.6） | 典型站点 |
|---------|------------------------|-----------------------------|----------|
| 1 万 | ~0.1 | < 1 | 个人博客 |
| 10 万 | ~1.2 | ~5 | 小型技术站 |
| 100 万 | ~12 | ~46 | 中型内容站 |
| 1000 万 | ~116 | ~460 | 大型门户 |
| 1 亿 | ~1,157 | ~4,630 | 头部平台 |

结论：**绝大多数博客/企业站的峰值 QPS 都在个位数到几十**。真正的瓶颈永远是带宽、后端慢查询和 1% 的毛刺，而不是代理的转发能力。

但注意：**PV 是“页面”数，不是“请求”数**。一个页面要拉 HTML + CSS + JS + 图片 + XHR，套公式前必须先换成请求数：

| 页面类型 | 每 PV 触发的 HTTP 请求数 |
|----------|--------------------------|
| 静态文档 / 服务端渲染页 | 10 ~ 20 |
| 现代 SPA / 微前端 | 30 ~ 100 |
| 纯 API（没有页面） | 1（此时直接用接口 QPS，不算 PV） |

所以完整写法是 `峰值 QPS = PV × 每页请求数 × 4.63e-5`。本文 5.2 节双 11 算例里的“请求放大系数 8”就是这个因子：583,000 笔订单 × 8 ≈ 466 万 QPS。把 PV 直接当请求数代入，是容量估算最常见的 10~30 倍低估。

### 2.2 静态站：先撞到的是带宽，不是 QPS

静态站（含本博客）由 CDN 直接返回文件，单机 QPS 无意义，可承载量的上限是流量：

```text
可承载月 PV ≈ 月带宽额度 / 单页平均传输字节（未命中 CDN 缓存的部分）
```

本站是 Hugo + GitHub Pages（Fastly CDN）托管，官方限制如下：

| 限制项 | 数值 | 说明 |
|--------|------|------|
| 站点体积 | 1 GB | 发布产物大小 |
| 软带宽限制 | **100 GB / 月** | 超出后 GitHub 可能限速或联系整改 |
| 软构建限制 | 10 次 / 小时 | 用自定义 GitHub Actions 构建时不适用 |
| 速率限制 | 未公布具体 QPS | 触发时返回 **HTTP 429** |

换算：100 GB ÷ 300 KB（一篇文章 + 缓存后的静态资源）≈ **35 万页浏览 / 月 ≈ 日均 1.1 万 PV ≈ 峰值 QPS 不到 1**。
即：**本站的"QPS 上限"不是算力问题，而是 100 GB/月 的带宽额度**；超过就上第三方 CDN 或换托管。

### 2.3 服务端网站：QPS 上限由四件事决定

1. **入口代理**（nginx / Envoy / 网关）—— 通常最容易满足，见第三节；
2. **后端应用**（CPU、GC、锁）—— 真正的瓶颈，一次慢 SQL 就能把 QPS 打到个位数；
3. **带宽**：`QPS × 平均响应字节 × 8` 换算成 bps，千兆 ≈ 12 万 QPS @1KB；
4. **连接数 / 文件句柄**：`worker_connections`、`ulimit -n`、`somaxconn` 忘调时，QPS 上千就报 `too many open files`。

---

## 三、各个工具的 QPS（厂商实测数据）

> 以下数字均为**供应商官方基准测试**，条件标注在表头。测试机都是几十核的裸金属或大规格云主机，**生产环境要按 1/3 ~ 1/10 打折**。

### 3.1 NGINX 作为 Web Server（官方 2017）

wrk + 50 连接，`access_log off`，静态文件，单位 RPS：

| CPUs | HTTP 1 KB | HTTP 10 KB | HTTPS 1 KB | HTTPS 100 KB |
|------|-----------|-----------|------------|--------------|
| 1 | 74,091 | 54,684 | 40,207 | 4,830 |
| 4 | 261,269 | 207,848 | 178,395 | 19,355 |
| 8 | 524,745 | 392,151 | 359,576 | 38,900 |
| 16 | 972,382 | 663,921 | 690,329 | 77,427 |
| 32 | 1,316,362 | 774,567 | 1,207,959 | 90,430 |

要点：

- 1 KB HTTP 约 **7 万 RPS/核**，16 核后增长明显变缓；
- **HTTPS 打掉约 45%**（1 KB），100 KB 大文件 HTTPS 只有 HTTP 的 1/7；
- 连接建立能力（CPS）远低于 RPS：1 核 3.4 万 CPS，16 核 25.5 万 CPS。

### 3.2 NGINX Ingress Controller（官方 2019，K8s 内）

1 KB 静态文件，经 Ingress 转发到上游 Pod，`keepalive` 开启：

| CPUs | HTTP RPS | HTTPS RPS | SSL TPS |
|------|----------|-----------|---------|
| 1 | 36,647 | 28,640 | 4,433 |
| 4 | 148,936 | 117,255 | 17,433 |
| 8 | 300,625 | 236,703 | 31,485 |
| 16 | 342,651 | 341,232 | 54,877 |
| 24 | 342,785 | 342,785 | 58,126 |

要点：

- **16 CPU 后完全进入平台期（约 34 万 RPS）**，加核无效，说明瓶颈转移到网络/CNI；
- 对比 3.1 可见 **Ingress 转发比纯静态文件服务低 2~3 倍**（多了一跳代理 + Service/iptables）；
- 把上游 Pod 改为 `hostNetwork: true` 可再提升 **10~15%**；把 CNI 从 VXLAN 换成 host-gw 亦有收益。

### 3.3 Envoy：官方不给 QPS，因为"取决于你用多少特性"

Envoy 官方 FAQ 明确表示：**不存在能代表 Envoy 的单一 QPS / 延迟 / 吞吐数值**，它取决于过滤器链长度、TLS、遥测（access log / tracing / metrics）等。

可量化的是**单位流量的 CPU 成本**（Istio 1.24 官方数据，1000 RPS、1 KB 报文体、2 worker）：

| 数据面形态 | vCPU | 内存 | 折算能力 |
|------------|------|------|----------|
| Sidecar（Envoy） | 0.20 | 60 MB | ≈ 5000 RPS / vCPU |
| Waypoint（Envoy） | 0.25 | 60 MB | ≈ 4000 RPS / vCPU |
| ztunnel（ambient L4） | 0.06 | 12 MB | 成本约为 sidecar 的 1/3 |

要点：

- Envoy **默认 worker 线程数 = 逻辑核数**，可用 `--concurrency` 控制；每核独立跑一个 event loop；
- 观测指标 `server.dispatcher.loop_duration_us` / `poll_delay_us` 是判断"是不是它拖慢了"的第一手证据；
- 遥测（尤其是 access log 和 tracing）对吞吐的影响是"相当可观"级别，压测时务必和生产同配置。

### 3.4 Istio / Gateway（ingress + sidecar 组合）

Istio 官方规模基准（1.24）：**1000 个 Service、2000 个 Pod、全网 70,000 RPS**，控制面 Istiod 仍可控。延迟基准用 500 → 1500 RPS/连接、1 KB 报文、mTLS 开启，比较 no-mesh / ambient L4 / ambient L4+L7 / sidecar 四种形态的 P90、P99。

要点：Istio 的性能问题基本都出在**控制面配置规模**（listener/cluster/route 数量决定 Envoy 内存）与**遥测开销**，而非转发本身。用 `Sidecar` CRD 缩小可见范围是降内存的第一手段。

### 3.5 Kong Gateway 3.16（官方基准）

环境：AWS EKS，单实例 `c5.4xlarge`（16 vCPU），HTTPS，5 次 × 15 分钟取均值：

| 场景 | RPS | P95 | P99 |
|------|-----|-----|-----|
| 纯代理（1 条路由） | **144,274** | 2.89 ms | 4.50 ms |
| 纯代理（100 条路由） | 139,641 | 3.04 ms | 4.59 ms |
| 限流（无限认证） | 120,012 | 3.55 ms | 6.54 ms |
| 限流 + Key Auth | 102,089 | 4.41 ms | 8.45 ms |
| 限流 + Basic Auth | 99,229 | 4.51 ms | 8.62 ms |

要点：**每加一层认证/限流插件掉 15%~30%**；路由数从 1 涨到 100 只掉约 3%，说明长连接哈希查找开销很小。

### 3.6 HAProxy（官方 2021）

单台 AWS ARM（Graviton）实例跑出 **204 万 RPS**，且 2.04~2.05 M 之间几乎是一条直线（吞吐饱和、延迟稳定）。这是纯转发场景的天花板级数据，常见于 L4/L7 负载均衡层。

### 3.7 Apache APISIX

官方基准环境：GCP `n1-highcpu-8`（8 vCPU），**只给 APISIX 4 核**，另 4 核留给系统与 wrk，1 KB 响应、无插件。官方仅公布 QPS/延迟曲线图（分"无插件"与"启用 limit-count + prometheus"两组），未列表格数值；若要写进容量规划，建议按 4 核 3~5 万 RPS 量级自压验证。

### 3.8 汇总对比（1 KB 报文、纯转发、官方面向的最好情况）

| 组件 | 规格 | QPS / RPS | 单位核能力 | 备注 |
|------|------|-----------|-----------|------|
| NGINX（静态 Web） | 1 核 / 16 核 | 74 K / 972 K | ~70 K/核 | HTTP 1 KB |
| NGINX（静态 Web, HTTPS） | 1 核 / 16 核 | 40 K / 690 K | ~40 K/核 | TLS 成本高 |
| NGINX Ingress | 1 核 / 16 核 | 37 K / 343 K | ~20 K/核（8 核内） | 16 核后饱和 |
| Envoy sidecar | 1 vCPU 折算 | ~5 K | 5 K/vCPU | 由 Istio 0.2 vCPU/1000 RPS 反推 |
| ztunnel (ambient) | 1 vCPU 折算 | ~16 K | 16 K/vCPU | 仅 L4 |
| Linkerd proxy | 1 vCPU 折算 | 万级 | ~4 核/万级 RPS（厂商口径 1/4 核） | 官方称 p99 < 1 ms |
| Kong Gateway | 16 vCPU | 144 K | ~9 K/核 | HTTPS + 插件场景 100 K |
| HAProxy | 单 ARM 整机 | 2,040 K | — | 纯转发天花板 |
| 阿里云 CLB（七层） | 超强型I | 50 K | — | 官方规格上限，想更高用 ALB |
| 阿里云 ALB | 单 VIP 弹性上限 | 500 K | — | 多 AZ 叠加（旧版 100 万） |
| 云原生 API 网关 | apigw.large.x4 | 560 K | — | 30% CPU 水位悲观值 |
| GitHub Pages / Fastly | — | 无公开数值 | — | 限制在 100 GB/月 带宽与 429 限流 |

### 3.9 阿里云托管入口：CLB / ALB / 云原生 API 网关

云上托管入口是**「买规格 = 买 QPS 天花板」**，不按核算，也不能自己调优。

#### CLB（传统型负载均衡，七层监听）

| 规格 | 最大连接数 | 每秒新建连接（CPS） | 每秒查询数（QPS） |
|------|-----------|-------------------|------------------|
| 简约型I（slb.s1.small） | 5,000 | 3,000 | 1,000 |
| 标准型I（slb.s2.small） | 50,000 | 5,000 | 5,000 |
| 标准型II（slb.s2.medium） | 100,000 | 10,000 | 10,000 |
| 高阶型I（slb.s3.small） | 200,000 | 20,000 | 20,000 |
| 高阶型II（slb.s3.medium） | 500,000 | 50,000 | 30,000 |
| 超强型I（slb.s3.large） | 1,000,000 | 100,000 | 50,000 |

要点：

- **七层 QPS 天花板只有 5 万**，官方文档直接写明「如需更高 QPS，请选择 ALB」；
- 四层（TCP）监听不看 QPS，看最大连接数与 CPS；
- 按量付费时按三个维度中**最高的那一档**计费（自带弹性，但上限是你选的规格）。

#### ALB（应用型负载均衡）

| 口径 | 最大 QPS | 最大 CPS | 最大并发连接 | 私网带宽 |
|------|----------|----------|--------------|----------|
| 升级后实例（单 VIP） | 500,000 | 200,000 | 5,000,000 | 25 Gbps |
| 升级前实例（动态 IP，2 AZ） | 1,000,000 | 1,000,000 | 10,000,000 | 100 Gbps |

要点：

- 多可用区部署时 **实例能力 = 可用区数 × 单 VIP 指标**（2 AZ 即翻倍）；
- 计费按 LCU（新建连接、并发连接、处理数据量、规则评估数四项取大），规格表里的数字是**弹性上限**，不是保底；
- 分布式集群架构下单条连接受单数据面节点单核性能限制，大流量长连接需拆成多条并发连接才能吃满总带宽。

#### 云原生 API 网关（APIG，专享实例，30% CPU 水位悲观值）

| 规格 | 长连接 1 KB（HTTP） | 短连接 1 KB（HTTP） | 短连接 1 KB（HTTPS） |
|------|--------------------|--------------------|---------------------|
| apigw.dev.x1（单节点，仅测试） | 2,200 | 1,700 | 500 |
| apigw.small.x1 | 4,400 | 3,400 | 1,000 |
| apigw.small.x2 | 8,800 | 6,800 | 2,000 |
| apigw.small.x4 | 17,600 | 13,600 | 4,000 |
| apigw.medium.x1 | 35,000 | 28,000 | 8,700 |
| apigw.medium.x2 | 70,000 | 56,000 | 17,400 |
| apigw.medium.x3 | 105,000 | 84,000 | 26,100 |
| apigw.large.x1 | 140,000 | 112,000 | 34,800 |
| apigw.large.x2 | 280,000 | 224,000 | 69,600 |
| apigw.large.x3 | 420,000 | 336,000 | 104,400 |
| apigw.large.x4 | 560,000 | 448,000 | 139,200 |

Serverless 实例（共享池）单租户配额：**QPS 10,000 / 新建连接 2,000/s / 总连接 100,000**，接近上限就该升专享。

老一代 MSE 云原生网关按 ECS 节点规格给数（3 或 5 节点集群、30% CPU 水位、1 KB）：

| 单节点规格 | 短连接 1 KB | 长连接 1 KB | 折合单节点 |
|------------|------------|------------|-----------|
| 2C4G | 5,200（3 节点）/ 8,700（5 节点） | 6,500 / 10,800 | ≈ 1,700 QPS |
| 4C8G | 10,500 / 17,500 | 13,000 / 21,700 | ≈ 3,500 QPS |
| 8C16G | 21,000 / 35,000 | 26,000 / 43,500 | ≈ 7,000 QPS |
| 16C32G | 42,000 / 70,000 | 52,000 / 87,000 | ≈ 14,000 QPS |

要点：

- 官方标明这是**悲观值**：已在 30% CPU 水位、1 KB 响应口径下打过折，可直接用于容量规划（比厂商峰值靠谱）；
- **HTTPS 短连接最贵**：small.x1 从 4,400 掉到 1,000，差 4 倍多；
- 开 gzip、响应涨到 10 KB 会再降 20%~50%；
- 自建 nginx-ingress 单核约 3~5 千 QPS（5.3 节 4.7 万/8 核），与托管网关单核 1,700 QPS 同量级，托管贵在 SLA 与免运维。

### 3.10 应用侧：Java / Go / Rust 单个 Pod 能扛多少 QPS

语言之间确实有量级差异，但都建立在同一前提上：**2C4G 容器、只回 JSON、不查数据库、keepalive、开日志与监控**。

| 运行时 / 框架 | 2C4G Pod QPS | 相对 Java | 内存占用 | 说明 |
|---------------|--------------|-----------|----------|------|
| Java · Spring Boot（Tomcat 阻塞式） | 1,000 ~ 3,000 | 1× | 200 MB ~ 1 GB | 业务代码加上 Mapper/日志后落到区间下半段 |
| Java · Spring WebFlux / Vert.x | 3,000 ~ 8,000 | 3× | 300 MB ~ 800 MB | Netty 响应式，代码写法受限 |
| Go · gin / 标准库 net/http | 8,000 ~ 20,000 | 6~8× | 20 ~ 100 MB | GMP 协程模型，部署最简单 |
| Go · fasthttp | 15,000 ~ 30,000 | 10× | 50 ~ 200 MB | 非标准语义，兼容性与可调试性差 |
| Rust · axum / actix-web | 15,000 ~ 35,000 | 10~15× | 10 ~ 50 MB | 无 GC，p99 最稳 |

口径依据（可自行复现）：HttpArena 基准集中 47 个框架，Rust actix-web JSON 序列化在 4096 连接下 1.13 M RPS、混合负载 76 K RPS，Go fasthttp 混合负载 88 K 但吃 10.2 GB 内存；TechEmpower 长期排序同样是 Rust/Go 高位、Spring Boot 垫底。上表是把这些整机数据按「核数 → Pod」折算并加上容器内真实开销后的**工程区间**，绝对值必须自测，**倍率关系比绝对值可靠**。

差异从哪里来：

| 维度 | Java | Go | Rust |
|------|------|----|------|
| 内存管理 | JVM 堆 + GC（G1 停顿毫秒级，ZGC < 1 ms） | 并发标记清除，STW 极短 | 无 GC，所有权模型 |
| 并发模型 | 一请求一线程（阻塞）或事件循环（响应式） | goroutine，栈 KB 级，百万级可开 | async task，Future 零成本抽象 |
| 启动与预热 | JIT 预热，**冷启动 QPS 只有稳态的 1/3~1/2** | 毫秒级启动，无预热 | 无预热 |
| 尾延迟 | 受 GC 与 safepoint 影响 | 参数调不好会抖 | 最稳 |

三个必须记住的结论：

1. **一加数据库，语言差异立刻被淹没**：单次 SQL 10 ms 时，单 Pod QPS 上限 ≈ 并发数 ÷ 0.01，200~500 并发就是 2~5 万理论值，实际受连接池限制通常只有 **200~500 QPS**——这也正是 5.6 节按 500 QPS/Pod 估算后端的原因；
2. **Java 的容量问题一半是运维问题**：预热不充分，零点第一批请求全打在冷 JVM 上，QPS 直接腰斩；大促前必须提前引流预热；
3. **CPU limit 会变成隐形天花板**：cgroup 限流（throttling）能让 p99 变差 2~3 倍，CPU 密集型服务建议 `requests == limits`（Guaranteed QoS），不要为了提利用率超卖。

### 3.11 这些数字怎么用

1. **先减半再减半**：去掉 TLS 差异、插件开销、CNI 损耗、日志与监控采集后，生产可用值通常是官方的 **1/3 ~ 1/10**；
2. **看平台期不看峰值**：Ingress 16 核后不再增长，说明加副本比加核有效；
3. **网关类按"每核 1 万 RPS"做初版容量规划**，然后用自己的真实报文压测修正；
4. **Gateway API 的各个实现本质上是底层代理的壳**：Envoy Gateway 对标 Envoy、NGINX Gateway Fabric 对标 NGINX、Istio Gateway 对标 Envoy，吞吐直接套用上表数据。

---

## 四、自己压测（3 条命令）

```bash
# 1) wrk：通用 HTTP 压测，注意 -c 连接数、-t 线程数
wrk -t4 -c200 -d60s --latency http://127.0.0.1:8080/1kb.bin

# 2) fortio：定速压测，看 P50/P90/P99 随 QPS 的变化（Istio 官方用它）
fortio load -qps 1000 -t 60s -c 8 -payload-size 1024 http://svc:8080/

# 3) nighthawk：Envoy 出品的压测器，可对齐 Envoy 官方基准口径
nighthawk_client --rps 1000 --duration 60 --concurrency 8 http://svc:8080/
```

压测时至少同时记录：**QPS、P99、代理 CPU、代理内存、网络带宽、连接数**。只报 QPS 的压测结论不可信。

---

## 五、实战算例：双 11 需要几台 nginx？

> 参照值：2020 年天猫双 11 在 0 点 26 秒达到 **583,000 笔订单/秒**（阿里官方口径，当年全球最高峰值）。下面用这个量级做一次完整的容量推算。

### 5.1 第一步：业务峰值 → 入口 QPS

下单只是入口请求里的一种，同一秒还有详情页、购物车、库存/优惠计算、支付回调。按经验放大：

```text
入口 HTTP QPS 峰值 = 583,000 × 8（浏览/查询/支付等请求放大）≈ 4,660,000 QPS
```

### 5.2 第二步：扣掉 CDN 与静态化

页面骨架、图片、JS/CSS 与可静态化的商品详情由 CDN 承担，假设 **90% 在边缘被消化**：

```text
到 nginx（七层动态入口）的 QPS = 4,660,000 × 10% ≈ 466,000 QPS
```

### 5.3 第三步：单机到底能扛多少（官方基准打折）

nginx-ingress 官方 8 核 = 300,625 RPS，但那是 HTTP + 1 KB + 关日志 + 无额外开销。生产逐项打折：

| 打折因素 | 系数 |
|----------|------|
| 官方基准（8C、HTTP、1 KB、access_log off） | 1.00 |
| 打开 access_log（序列化 + 落盘） | ×0.60 |
| 上游响应 5 KB（而非 1 KB） | ×0.65 |
| TLS / HTTP2 与 mTLS 开销 | ×0.75 |
| Service / iptables / CNI 一跳 | ×0.85 |
| 监控采集、健康检查、配置 reload | ×0.90 |
| **累计** | **×0.224** |

```text
单机能力 = 300,625 × 0.224 ≈ 67,300 QPS
按 70% 水位运行（留 30% 给突发与毛刺）≈ 47,100 QPS / 台（8C16G）
```

### 5.4 第四步：台数 = 峰值 ÷ 单机 × 冗余，再用故障域校验

| 台数 | 计算依据 | 单 AZ 故障后 | 结论 |
|------|----------|--------------|------|
| 10 | 466,000 ÷ 47,100 = 9.9 | — | 无冗余，不可用 |
| 13 | ×1.3 冗余 | 无法均分 3 个 AZ | 取 3 的倍数 |
| 15 | 每 AZ 5 台 | 10 台 → 47.0 万 QPS（余量 0.9%） | 太薄 |
| **18** | 每 AZ 6 台 | 12 台 → 56.4 万 QPS（余量 21%） | 最终值 |

**结论：双 11 这个量级，入口 nginx 需要 18 台 8C16G（3 个可用区各 6 台）**，此时实际水位 = 466,000 ÷ 18 ÷ 47,100 ≈ 55%。

> 真实架构不会把 46.6 万 QPS 堆在一个机房：阿里用「单元化（set 化）」把用户切片到 N 个单元，每个单元只承担 1/N 并由自己的入口层消化，故障域更小。上表的 18 台是「单集群一把打」的口径，实际按单元数再拆分。

### 5.5 二次校验一：带宽

```text
入向（请求 1 KB）= 466,000 × 1 KB  = 466 MB/s  ≈  3.7 Gbps
出向（响应 5 KB）= 466,000 × 5 KB  = 2.33 GB/s ≈ 18.6 Gbps  → 18 台约 1.03 Gbps/台，可行
出向（响应 20 KB 且不压缩）        = 74.6 Gbps  → 必须先 CDN + Brotli/gzip（5:1）压到 15 Gbps
```

### 5.6 二次校验二：后端才是真瓶颈

```text
466,000 QPS ÷ 500 QPS/Pod（2C4G Java 服务）≈ 933 Pod
再留 30% 余量 ≈ 1,213 Pod
```

即入口 18 台 nginx，后端要 1200 个 Pod。**容量预算里 nginx 通常只占零头**，这就是不必纠结「nginx 能跑多少 QPS」的原因。

### 5.7 中间件层：还需要多少 DB / Redis / ES / RocketMQ / Nacos

口径先摆出来（全部可改，改一个数字整套跟着变）：

| 假设 | 取值 | 说明 |
|------|------|------|
| 入口动态 QPS | 466,000 | 5.2 节结论 |
| 订单创建峰值 | 583,000 笔/s | 官方口径 |
| 每单写事务数 | 3（下单 / 扣库存 / 记优惠流水） | 写放大系数 |
| 每请求 SQL 数 | 3 条 | 详情 + 库存 + 优惠 |
| 缓存命中率 | 70% | 大促静态化后 |
| 每请求缓存命令数 | 3 | GET + SET + 计数 |
| 搜索流量占比 | 10% | 商品搜索 |
| 下游订阅组数 | 3 | 库存 / 物流 / 通知 |

#### 数据库（PolarDB MySQL 8.0 集群版，官方 sysbench 峰值）

| 规格（单读写节点 + 单只读节点） | 只读 QPS（point select） | 读写混合 TPS | 纯写 TPS |
|-----------------------------------|-------------------------|--------------|----------|
| 8C32G | 518,850 | 9,855 | 22,506 |
| 16C64G | 968,769 | 19,542 | 39,643 |
| 32C128G | 1,435,099 | 34,363 | 63,582 |
| 64C512G | 1,975,797 | 49,201 | 101,470 |
| 120C920G | 3,805,887 | 109,794 | 146,624 |

```text
写：583,000 × 3 = 1,750,000 写事务/s
→ 16C64G（读写混合 19,542 TPS）需 1,750,000 ÷ 19,542 ≈ 90 个分片
→ 或 120C920G（109,794 TPS）只需 16 个节点（但单机风险高，不推荐）

读：466,000 × 3 条 SQL × 30%（未命中）= 420,000 SQL/s
→ 单个 16C64G 只读节点 96 万 QPS，算力上 1 个就够，实际按分片 1:1 配只读
```

结论：**写是瓶颈，读靠只读实例与缓存水平扩展**。落成 90 分片 × （16C64G 主 + 16C128G 只读）= **180 个实例**。

> 这就是为什么双 11 不能用单机 MySQL：单机写 TPS 上限 3,000~5,000，1,750,000 写事务需要 350+ 台且无法事务一致。要么**分库分表**（如 256 库），要么换**分布式数据库**（OceanBase / PolarDB-X / TiDB）。

#### Redis（阿里云 Tair / Redis 开源版）

| 架构 | 单实例能力（16 字节 GET/SET 参考值） | 适用 |
|------|--------------------------------------|------|
| 标准架构（主备双副本） | 约 100,000 QPS，内存 ≤ 64 GB | 通用缓存 |
| 读写分离架构 | 约 600,000 QPS | 读多写少 |
| 集群架构 | 分片数 × 单分片性能 | 大容量/大流量 |
| Tair 企业版内存型（多线程） | 标准 30 万 / 集群 256 分片 6144 万 QPS | 高吞吐 |

```text
缓存 QPS = 466,000 × 3 = 1,398,000 ops/s
→ 标准架构（10 万/分片）需 14 分片，留 40% 余量 → 20 分片 = 20 主 + 20 从
→ 或读写分离架构 3 个实例（60 万 × 3）
```

要点：**热点 key 会先把单个分片打爆**（单品库存、秒杀商品），必须配合本地缓存 + 热点探测 + key 散列，而不是无脑子加分片。

#### Elasticsearch

| 角色 | 单节点经验能力 | 本算例需求 |
|------|----------------|------------|
| 协调/查询节点 | 1,000 ~ 3,000 QPS（简单查询，复杂聚合更低） | 搜索 46,600 QPS → **23 个** |
| 数据节点 | 2 ~ 5 万 docs/s（bulk，SSD） | 索引写入 60 万 docs/s → **20 个** |

共计约 **45 个节点**（数据 + 协调）。要点：

- ES **不承担交易主链路**，只做商品搜索与日志；
- 段合并（merge）与大查询抢 CPU，大促前要固定索引、调大 `refresh_interval`；
- 副本数 ≠ 吞吐，简单查询靠加副本，聚合查询加副本没用。

#### RocketMQ

```text
生产：订单事件 583,000 + 其他 ≈ 1,000,000 msg/s
单 Broker（8C32G + SSD，1KB，异步刷盘）经验值 5 ~ 7 万 TPS
→ 15 主 + 15 从（投递要乘 3 个订阅组，靠消费端并行，不靠加 Broker）
```

要点：MQ 的风险不在峰值 TPS，而在**堆积**：消费跟不上时磁盘先爆；需要提前预留 12 小时以上堆积容量并做消费限流演练。

#### Nacos

| 项目 | 结论 |
|------|------|
| 节点数 | **3 个（Raft 最少 3，2 节点无意义）**，4C8G 足够 |
| 容量口径 | 不看 QPS，看「实例数 × 心跳 + 配置推送」 |
| 本算例 | 约 5,000~8,000 个客户端，心跳 ≈ 1,000 QPS，可忽略 |
| 真实风险 | **配置推送风暴**：一次全量推送到 5,000 条长连接 |

大促做法：冻结配置变更、关闭自动刷新、按 namespace 隔离、推送前分批灰度。

#### 连接数总账（最容易翻车的地方）

```text
应用侧：1,213 Pod × 连接池 20 = 24,260 个数据库连接
单 MySQL 实例上限约 10,000 → 单库必爆
→ 分库分表后分摊到 90 个分片 ≈ 270 连接/分片，或上数据库代理收敛
Redis：24,260 连接 << 代理模式上限 500,000，无需担心
```

#### 双 11 这套系统的完整资源清单

| 层 | 组件 | 规格 | 数量 | 单价（元/月） | 月费用（元） |
|----|------|------|------|---------------|--------------|
| 接入 | nginx（ECS） | 8C16G | 18 | 1,200 参考 | 21,600 |
| 网关 | 云原生 API 网关 | apigw.large.x2（224 K） | 2 | 12,000 估算 | 24,000 |
| 应用 | 业务 Pod（ECS/ACK） | 2C4G | 1,213 | 320 参考 | 388,160 |
| 数据库 | PolarDB 分片 | 16C64G 主 | 90 | **4,000 官方** | 360,000 |
| 数据库 | PolarDB 分片 | 16C128G 只读 | 90 | **6,400 官方** | 576,000 |
| 数据库 | PolarDB 存储 | ESSD，按 1 TB/分片 | 90 TB | ~1,024 参考 | 92,160 |
| 缓存 | Redis 集群 | 16 GB 分片主备 | 20 | 1,900 参考 | 38,000 |
| 搜索 | Elasticsearch 数据节点 | 8C32G | 20 | 3,500 参考 | 70,000 |
| 搜索 | Elasticsearch 协调节点 | 4C16G | 23 | 1,600 参考 | 36,800 |
| 消息 | RocketMQ Broker | 8C32G | 30（15 主 + 15 从） | 5,000 参考 | 150,000 |
| 注册配置 | Nacos（MSE） | 4C8G | 3 | **844 官方折算** | 2,532 |
| 网络 | ALB + NAT + EIP | — | — | — | ~10,000 |
| **合计** | | | | | **≈ 177 万/月** |

#### 费用结构与三个采购方案

**占比排序（目录价，未含折扣/CDN/SLS/备份）**：

```text
PolarDB 计算  936,000  52.9%   ← 一半以上的钱花在数据库
应用 Pod      388,160  21.9%
RocketMQ      150,000   8.5%
Elasticsearch 106,800   6.0%
PolarDB 存储   92,160   5.2%
Redis          38,000   2.1%
API 网关       24,000   1.4%
nginx          21,600   1.2%   ← 18 台 nginx 只占 1.2%
网络/ALB       10,000   0.6%
Nacos           2,532   0.1%
```

这组占比就是本文的主结论：**纠结 nginx 选型是本末倒置，钱在数据库里**。

| 方案 | 做法 | 月成本 |
|------|------|--------|
| A 全量常驻 | 按峰值规格包年包月 | **≈ 177 万/月**（年化 2,124 万） |
| B 日常基线 + 大促弹性（推荐） | 日常按 1/8 规格包月，大促当天把差额按量扩 8 小时 | **≈ 23 万/月** + 2 万/次大促 |
| C 纯按量跑峰值 | 不买包月，峰值时全按量开 | ≈ 5,400 元/小时 × 2 小时（含提前拉起）≈ 1.1 万元/次 |

A 与 B 差 **7~8 倍**：双 11 的 58.3 万笔/秒只持续几十秒到一两分钟，把峰值当常态买是最贵的错。B 的弹性窗口之所以要 8 小时，是因为扩缩容、预热（JVM / 连接池 / 缓存）和大促后的回缩都不是瞬时的。

#### 容易被预算漏计的成本

| 项 | 量级 | 说明 |
|----|------|------|
| CDN 流量 | 0.2 元/GB 量级 | 出向 18.6 Gbps 跑 1 小时 ≈ 8.4 TB（约 1,700 元）；日常月流量才是大头 |
| 公网带宽 | 80~100 元/Mbps/月 | 需买共享带宽包，单 EIP 有 5 Gbps 总额限制 |
| 日志 SLS | 按写入量计费 | 1,213 Pod 全量 access log 很可能超过计算资源本身 |
| PolarDB 备份存储 | 超出免费额度后按量 | 保留 7 天全量备份很容易到数十万 GB |
| ES 快照 / OSS | 按存储量 | 历史索引不清理会持续付费 |
| DDoS / WAF | 按保底带宽/请求数 | 大促期间是最容易被攻击的窗口 |

#### 省钱手段（按性价比排序）

1. **弹性而不是常驻**：MSE 弹性节点按小时计费（2C4G 约 2.2 元/h），包月折算约 0.6 元/h，只在高峰期开；
2. **预留实例 / 节省计划**：企业客户目录价能打到 3~7 折，长期基线才买；
3. **存储包 / 计算包**：PolarDB 计算包与存储包比按量便宜 30% 以上；
4. **缓存命中率**：70% → 90% 可以直接砍掉一半只读节点（见 5.7）；
5. **Serverless**：APIG Serverless、PolarDB Serverless 都适合“常态低、大促高”的业务。

> 以上金额均为**华东 1 地域、包年包月目录价**，且已按 3 年/1 年最常见的折扣前口径给出。标「官方」的是帮助文档直接公布的单价，标「参考/估算」的误差约 ±30%，云产品价格随活动变化，下单前请用阿里云价格计算器核实。

**注意两点**：

1. 以上是「单集群一把打」口径，真实双 11 按**单元化**切成 N 个单元，每个单元只需 1/N，DB/Redis 也随之拆；
2. 三个变量控制整套盘子大小：**写放大（每单几个事务）、SQL/命令扇出（每请求几条）、缓存命中率**。把命中率从 70% 拉到 90%，DB 只读节点就能省一半。

### 5.8 不同量级的对照答案

| 场景 | 峰值 QPS | 需要的 nginx |
|------|----------|--------------|
| 个人博客（日 PV 1 万，静态 + CDN） | < 1 | 0 台（托管 / CDN 代劳） |
| 企业官网（日 PV 100 万） | ~46 | 2 台 4C8G（为高可用，不为容量） |
| 中型电商日常 | 5,000 | 2 台 8C16G |
| 中型电商大促（日常 10 倍） | 50,000 | 4~6 台 8C16G + CDN |
| 双 11 级（46.6 万动态 QPS） | 466,000 | 18 台 8C16G（3 AZ × 6）+ 单元化 + CDN |

### 5.9 大促前必做清单

1. **压测单机，不要推算**：用自己的报文（真实响应大小 + 真实的 access_log 配置）压出单机 QPS，替换 5.3 的估算值；
2. **定时扩容而不是等 HPA**：零点前 30 分钟扩到位，HPA 按 QPS / 连接数触发（CPU 反应太慢）；
3. **限流与降级**：入口按用户 / 接口限流、后端排队，比扩容便宜且有效；
4. **CDN 命中率 > 95%**，页面静态化，开启 Brotli；
5. **内核参数**：`ulimit -n`、`net.core.somaxconn`、`net.ipv4.tcp_tw_reuse`、`nf_conntrack_max`（大促最常见翻车点是 conntrack 表打满导致丢包）；
6. **故障演练**：单 AZ 下线、单实例 kill 后 QPS 是否仍达标（5.4 最后一行就是标准）；
7. **关日志或异步落盘**：仅 `access_log` 一项就能吃掉 40% 吞吐能力；
8. **中间件逐个压到顶**：数据库看写 TPS 与只读延迟、Redis 看热点分片 CPU、ES 看 merge 与 GC、MQ 看堆积、Nacos 看推送耗时；
9. **连接数先算再上**：`Pod 数 × 连接池大小` 一旦超过单库上限，扩 Pod 只会把数据库打挂（见 5.7 连接数总账）；
10. **把限流阈值写进中间件前面**：数据库 / Redis 的 QPS 上限应作为入口限流的依据，而不是等他们自己限。

---

## 六、常见误区

| 误区 | 事实 |
|------|------|
| "nginx 能跑 100 万 QPS，所以我的站能扛 100 万" | 那是 32 核裸金属跑 1 KB 静态文件、关日志的结果；容器 + TLS + 转发 + 业务逻辑后剩 1%~5% |
| 只比 QPS，不比延迟 | 高 QPS 常以牺牲尾延迟换来；Kong 144 K 时 P99 已 4.5 ms |
| 忽略短连接 | 相同组件 CPS 只有 RPS 的 1/5~1/40（nginx 1 核：74 K RPS vs 34 K CPS；HTTPS 只有 428 CPS） |
| 忽略 `access_log` | 关掉访问日志可让吞吐成倍提升，官方基准全部默认关闭 |
| 用平均值评估容量 | 按峰值 QPS（平均的 3~5 倍）设计，并留 30% 余量 |
| 忘记内核参数 | `ulimit -n`、`net.core.somaxconn`、`tcp_tw_reuse`、`backlog` 没调，上千 QPS 就丢包/超时 |

---

## Reference

[Envoy - Performance（event loop 统计与调优）](https://www.envoyproxy.io/docs/envoy/latest/operations/performance)

[Envoy FAQ - How fast is Envoy?（为什么没有单一 QPS 数值）](https://www.envoyproxy.io/docs/envoy/latest/faq/performance/how_fast_is_envoy)

[Istio - Performance and Scalability（1.24 基准：70,000 RPS、0.20 vCPU/1000 RPS）](https://istio.io/latest/docs/ops/deployment/performance-and-scalability/)

[NGINX Blog - Testing the Performance of NGINX and NGINX Plus Web Servers](https://blog.nginx.org/blog/testing-the-performance-of-nginx-and-nginx-plus-web-servers)

[NGINX Blog - Testing the Performance of NGINX Ingress Controller for Kubernetes](https://blog.nginx.org/blog/testing-performance-nginx-ingress-controller-kubernetes)

[Kong Gateway - Performance testing benchmarks](https://developer.konghq.com/gateway/performance/benchmarks/)

[Kong - kong-gateway-performance-benchmark（公开压测套件）](https://github.com/Kong/kong-gateway-performance-benchmark)

[HAProxy - Forwards over 2 million HTTP requests per second on a single AWS ARM instance](https://www.haproxy.com/blog/haproxy-forwards-over-2-million-http-requests-per-second-on-a-single-aws-arm-instance)

[Apache APISIX - Benchmark](https://apisix.apache.org/docs/apisix/benchmark/)

[GitHub Docs - GitHub Pages limits（100 GB/月 带宽、429 限流）](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)

[Linkerd - Design Principles（单 proxy 可代理万级 RPS，占用约 1/4 核，p99 < 1 ms）](https://linkerd.io/design-principles/)

[阿里云客户案例 - 双十一购物狂欢节（2020 年峰值 58.3 万笔/秒）](https://www.alibabacloud.com/zh/customers/double-11)

[阿里云 - 性能保障型实例 FAQ（CLB 规格表：连接数 / CPS / QPS）](https://help.aliyun.com/zh/slb/faq-about-high-performance-clb-instances)

[阿里云 - 什么是应用型负载均衡 ALB（实例性能指标）](https://help.aliyun.com/zh/slb/application-load-balancer/what-is-alb)

[阿里云 - 云原生 API 网关容量说明（专享 / Serverless 实例 QPS 参考）](https://help.aliyun.com/zh/api-gateway/cloud-native-api-gateway/product-overview/capacity-description)

[阿里云 - 云原生网关普通实例能力评估（按节点规格的 QPS 参考）](https://help.aliyun.com/zh/mse/product-overview/capacity-description)

[阿里云 - PolarDB MySQL 8.0 集群版 OLTP 性能测试结果（只读 QPS / 读写 TPS / 纯写 TPS）](https://www.alibabacloud.com/help/zh/polardb/polardb-for-mysql/performance-test-results-of-polardb-for-mysql-8-0-1-cluster-edition)

[阿里云 - Tair（兼容 Redis）实例规格概览（标准 10 万 / 读写分离 60 万 QPS）](https://help.aliyun.com/zh/redis/product-overview/overview-4)

[阿里云 - PolarDB 计算节点规格与计费价格（16C64G = 4,000 元/月，16C128G = 6,400 元/月）](https://help.aliyun.com/zh/polardb/polardb-for-mysql/compute-nodes)

[阿里云 - ECS 计费与价格（8C16G / 2C4G 包年包月参考价）](https://help.aliyun.com/zh/ecs/product-overview/pricing)

[阿里云 - Tair（兼容 Redis）计费项（内存容量按量 / 包年包月单价）](https://help.aliyun.com/zh/redis/product-overview/billable-items-1)

[阿里云 - 云消息队列 RocketMQ 版计费概述（实例规格与按量单价）](https://help.aliyun.com/zh/apsaramq-for-rocketmq/cloud-message-queue-rocketmq-5-x/product-overview/billing-overview)

[阿里云 - MSE 云原生网关如何计费（2C4G 0.84 元/h、422 元/月；弹性节点 2.20 元/h）](https://help.aliyun.com/zh/mse/product-overview/billing-overview-2)

[TechEmpower Framework Benchmarks（跨语言框架基准）](https://www.techempower.com/benchmarks/)

[HttpArena - 47 个框架的 HTTP 基准集（actix-web 深度解读）](https://dev.to/fbio_reis_355b87b508598e/actix-web-1-in-15-out-of-22-tests-dissecting-the-benchmark-king-httparena-deep-dive-114g)
