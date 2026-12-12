# 第一年 0 元，让 Claude / Codex 24 小时给你干活（零基础实操手册）

Claude 打不开、Codex 提示地区不支持、长任务合盖就断——这篇一次解决三个问题：**租一台海外小机器当出口，AI 在你自己的机器上干活，你只看结果。**

价格先说透：AWS 新用户**注册就送 $100 抵扣金，再顺手做 5 个小任务又拿 $100**（2.8 节，约 20 分钟）。出口机 $5/月，第一年总共 $60——**抵扣金全额覆盖，第一年一分钱不花**；第二年起每月 36 元。

零基础可跟，全程约 90 分钟。每个阶段都告诉你：**做什么 → 敲什么 → 看到什么算成功**。

> ⚖️ 本文是技术学习笔记，请在遵守当地法律法规与服务商条款的前提下使用，详见文末[免责声明](#免责声明与合规提示)。
>
> 🕐 **最后更新：2026 年 12 月**。价格、免费额度、控制台界面对应此时间点，以 AWS 官网为准。发现问题欢迎提 Issue。

## 先花 30 秒看这里

**你会得到：**

- AI 编程工具跑在稳定的海外网络环境里，不再「地区不支持」
- 合盖睡觉，任务照跑，回来接上看结果
- 自己的电脑完全干净：微信、浏览器、国内服务一点不受影响

**花多少钱**：新用户**第一年 0 元**（$200 抵扣金覆盖，见 2.8），第二年起 **$5/月（约 36 元）**。Tailscale、gost、Orca 全免费。明细见[阶段 10](#阶段-10aws-上到底会花多少钱)。

**不是所有人都要走完全程**，按目标选路线：

| 你的目标 | 链路 | AWS 月成本 |
| --- | --- | --- |
| 只想让海外机器当出口（不跑 agent） | 设备 → 出口机 | $5 |
| 跑 agent，没有闲置机器 | 操作台 → 出口机（agent 跑在出口机上） | $12–24 |
| 跑 agent，有闲置机器（**本文主线**） | 操作台 → 工作机 → 出口机 | $5 |

赶时间的老手直接跳[命令速查表](#命令速查表)；新手按阶段顺序做，**6.5 和 9.1 两个远程验证别跳**。

---

## 目录

- [阶段 0：先花 5 分钟搞懂我们在干嘛](#阶段-0先花-5-分钟搞懂我们在干嘛)
- [阶段 1：准备清单](#阶段-1准备清单)
- [阶段 2：创建出口机（Lightsail）](#阶段-2创建出口机lightsail)
- [阶段 3：第一次登录出口机](#阶段-3第一次登录出口机)
- [阶段 4：装 Tailscale，把三台机器连成一个网](#阶段-4装-tailscale把三台机器连成一个网)
- [阶段 5：在出口机上装出口工具（gost / Magpie）](#阶段-5在出口机上装出口工具gost--magpie)
- [阶段 6：配置 Agent 工作机](#阶段-6配置-agent-工作机)
- [阶段 7：验证整条链路](#阶段-7验证整条链路)
- [阶段 8：在操作台上装 Orca，接上工作机](#阶段-8在操作台上装-orca接上工作机)
- [阶段 9：在 Orca 里真正跑起 agent](#阶段-9在-orca-里真正跑起-agent)
- [阶段 10：AWS 上到底会花多少钱](#阶段-10aws-上到底会花多少钱)
- [常见报错对照表](#常见报错对照表)
- [命令速查表](#命令速查表)
- [免责声明与合规提示](#免责声明与合规提示)

---

## 阶段 0：先花 5 分钟搞懂我们在干嘛

一句话：**AI 工具装在一台一直在线的机器上跑，那台机器的流量从海外出口出去；你的电脑只负责看界面、下命令。**

![全流程路线图](./images/01-路线图.png)

> **本文用韩国举例，不是只能用韩国。** 日本、新加坡、美国都行，做法一样，换地域和 IP 即可。选韩国的原因见 2.5。

### 三台机器，分别干什么

| 名字 | 是什么 | 干什么 |
| --- | --- | --- |
| **操作台** | 你自己的电脑（Mac / Windows / Linux 都行） | 装 Orca，看界面、下命令。**不跑 agent** |
| **Agent 工作机** | 一台一直在线的 Linux 机器 | 跑 Claude / agy / Codex，存代码，编译测试 |
| **出口机** | 海外 Lightsail 服务器（本文用韩国首尔） | 把工作机的流量换成当地 IP 发出去 |

![架构总览](./images/02-架构总览.png)

这么分工的好处：地域问题一处解决；操作台干净；合盖任务不断；主线（gost 方案）不用改 agent 任何配置。

### 五个名词，一句话说清

| 名词 | 大白话 |
| --- | --- |
| **Lightsail** | 亚马逊的便宜云服务器，$5/月起。「租一台放在海外的电脑」，24 小时开着 |
| **Tailscale** | 免费工具，把几台电脑编成虚拟局域网，互相能访问、外网碰不到 |
| **gost** | 几 MB 的小程序，装在出口机上负责转发流量，它就是「出口」 |
| **Orca** | 开源免费桌面软件，在一台电脑上远程指挥另一台电脑里的多个 AI agent |
| **代理（proxy）** | 一种「走法」：请求不直接发出去，先交给代理服务器 |

### 三条路线，选一条再动手

**路线 A：只要一台海外出口机，不跑 agent**——做完阶段 2–5 就结束，阶段 6–9 和 4.4 全跳过。gost 会在出口机虚拟 IP 上开好 `1080`（SOCKS5）和 `8080`（HTTP）两个端口，自己的设备按需接入即可。这条线不涉及 AI agent，本文不再展开细节。

**路线 B：跑 agent、没有闲置机器**——agent 直接跑在出口机上，**阶段 5、6 跳过**，不需要代理变量。三个代价：

- **必须升配**：$12（2GB）起步，0.5GB 会被 OOM 杀掉；要编译上 $24（4GB）
- **代码要有退路**：开自动快照（$0.05/GB·月）或仓库放 Git 远端，实例一删全没
- **攻击面大**：公网机器跑着能执行任意命令的 agent。建议保留 Tailscale（只装出口机和操作台两端，跳过 4.4），阶段 8 的主机地址填**出口机**虚拟 IP

流量倒不用担心：agent 传的是纯文本，吃流量的是拉依赖，而且套餐越大流量额度越多。

**路线 C：agent 跑在自己电脑上、代理到出口机**——不推荐。桌面软件读不到 shell 的代理变量（macOS launchd / Windows 服务机制），改系统级配置很脏；合盖就断；编译吃本机资源。只适合偶尔尝鲜。

**本文主线（完整线）**：工作机是你已有的机器，**边际成本为零**——出口机保持 $5 只做转发，代码在自己手里，合盖照跑。多出来的 Tailscale 和代理变量，是为这层隔离付的「税」。

**你的目标决定拓扑，不是拓扑决定目标。**

---

## 阶段 1：准备清单

- [ ] 一张**本人名下、能付美元的信用卡**（注册和升级账户都要用）
- [ ] 一个邮箱（注册 AWS 和 Tailscale）
- [ ] 想清楚你的 AI 账号是哪个地区的——**机房跟着账号归属地走**，见 2.5
- [ ] 一台自己的电脑（装 Orca）+ 一台一直在线的 Linux 机器当工作机（旧电脑装 Ubuntu、小主机、云服务器都行）
- [ ] 约 1.5 小时不被打断的时间

### 关于文中的占位符

真实 IP、用户名都换成了占位符，照做时换成自己的值，**别直接复制这些地址**：

| 文中写的 | 指什么 | 你的值从哪来 |
| --- | --- | --- |
| `203.0.113.10` | 出口机公网静态 IP | Lightsail 控制台 → Networking |
| `100.64.0.1` | 出口机 Tailscale IP | 出口机上跑 `tailscale ip -4` |
| `100.64.0.2` | 工作机 Tailscale IP | 工作机上跑 `tailscale ip -4` |
| `100.64.0.3` | 操作台 Tailscale IP | 操作台上跑 `tailscale ip -4` |
| `user` | 工作机登录用户名 | 你自己的用户名 |
| `ubuntu` | 出口机登录用户名 | Ubuntu 镜像固定，不用改 |

> `203.0.113.x` 是 RFC 5737 保留的文档示例段，`100.64.x.x` 是 Tailscale 内网段，这里都只是示例。

---

## 阶段 2：创建出口机（Lightsail）

### 2.1 流程概览

![创建四步](./images/03-创建四步.png)

> 图中四步之外，2026 年起多了一个前置动作——**升级账户（2.3）**，老教程都没有。不做这步，首尔选不了。

### 2.2 注册 AWS 账号

打开 `aws.amazon.com` → 「创建 AWS 账户」：填邮箱密码、选**个人账户（Personal）**、绑信用卡（账单地址填**真实地址**，英文或拼音）。会有约 $1 预授权验证，不真扣钱，几天后释放；可能还要手机验证码。注册完成即到账 **$100 抵扣金**，另外 $100 在 2.8 教你拿。

> 最常见的卡点是国内信用卡被拒：换一张本人名下的双币卡。不建议用他人的卡，持卡人与账户人不一致容易触发风控。

### 2.3 升级账户：Free Tier → Paid Plan（不做选不了首尔）

**现象**：刚注册的账号进 Lightsail 创建页，区域下拉框里**只有悉尼**，找不到首尔、东京、新加坡。不是你操作错了，是账户等级不够：

| 账户形态 | 能选的地域 |
| --- | --- |
| **Free Tier**（新注册默认） | 很少，实测只有悉尼 |
| **Paid Plan**（升级后） | 全部开放：首尔、东京、新加坡、悉尼等 |

**升级流程**（约 3 分钟）：

1. 打开 `https://settings.aws.com`（是**账户设置页**，不是 Lightsail 控制台）
2. 左侧 **Billing** → 找到 **Upgrade** → **Get started**
3. 添加付款方式（可能还要填税务信息，没有税号选个人/无需税号）
4. **Upgrade account** → **Continue** → 弹出消费上限就设一个（比如 $10）
5. **Go to console**

**验证**：回 Lightsail 创建页重开区域下拉框，首尔可选即成功。还是灰的就退出重新登录一次（浏览器缓存了旧状态）。

三个要点：**升级不等于立刻扣钱**（开 $5 的机器账单就是 $5）；**Free Tier 满 6 个月或额度用完也会强制升级**，这步早晚要做；**升级必须绑卡**，绕不开。别为了省事用悉尼——它给的是澳大利亚 IP，和你的账号归属地对不上。

> 创建实例报 `403 Incomplete AWS registration` 是身份验证没走完，等几小时到 1 个工作日；超两天去 Support Center 开工单。

### 2.4 进入 Lightsail 控制台

顶部搜「Lightsail」或直达 `lightsail.aws.amazon.com`，点「创建实例 / Create instance」。

### 2.5 填三个选项（最关键的一屏）

![控制台示意](./images/04-控制台.png)

> 示意图，实际界面以官网为准。

| 选项 | 填什么 | 为什么 |
| --- | --- | --- |
| **区域** | `ap-northeast-2` / **首尔** | 跟 AI 账号归属地一致（见下）。**前提：2.3 已升级** |
| **系统镜像** | `Ubuntu 22.04 LTS` | 最通用、教程最多 |
| **套餐** | `$5/月（0.5GB 内存）` | 只当出口，够用 |

起个名字（如 `seoul-exit`），点创建。**路线 B 的读者这里别选 $5**，直接 $12（2GB）或 $24（4GB），原因见 10.2。

> 少数地域升级后也要单独启用（香港、雅加达、圣保罗）；首尔、东京、新加坡、悉尼升级后直接可选。**本文演示统一用首尔**，换地区只改 IP，流程一样。

**为什么用韩国，不用更近的东京**：选区域的第一原则不是「谁快」，而是**账号归属地和 IP 归属地一致**。举例来说，如果账号是韩国区注册的，出口 IP 长期在韩国，两边对得上，风控没什么可问的。账号在韩国、IP 常年东京，反而是「环境不匹配」的信号。**先看账号属于哪个地区，再选那个地区的机房**；没有韩国账号环境的话，东京、新加坡都能跑。

### 2.6 等 1 分钟

状态 `Pending` → `Running` 即成功。

### 2.7 记下两个东西

1. **公网 IP**（形如 `203.0.113.10`）
2. **SSH 密钥**：「Connect」页下载默认密钥，得到 `.pem` 文件——这是登服务器的钥匙，**存好别删**。

### 2.8 顺手把 $200 抵扣金拿满（约 20 分钟，第一年免费的关键）

注册送的 $100 已到账。剩下 $100 藏在控制台首页的 **Explore AWS** 小组件里：

1. 登录 AWS 控制台，首页找到 **Explore AWS** 小组件
2. 筛选 **「赚取 AWS 服务抵扣金 / Earn AWS credits」**
3. 当前共 **7 个任务，任选 5 个完成，每个 $20，上限 $100**：

| 任务 | 做什么 | 难度 |
| --- | --- | --- |
| **AWS Budgets 设预算** | 建一个成本预算 | ⭐ 最简单，而且 10.5 本来就要做，**必选** |
| **EC2 启动实例** | 开一台最小实例再终止 | ⭐ 点几下鼠标 |
| **Bedrock  playground** | 给模型发一句提示词 | ⭐ 打一句话 |
| **DynamoDB 建表** | 建一张 NoSQL 表 | ⭐ 填个表名 |
| **Lambda 建 Web 应用** | 跟引导建一个带 URL 的函数 | ⭐⭐ |
| RDS 建数据库 | 启动一个数据库实例 | ⭐⭐ 稍慢 |
| Amplify 部署全栈应用 | 部署一个带登录的网页应用 | ⭐⭐⭐ 最重 |

**推荐组合**：Budgets + EC2 + Bedrock + DynamoDB + Lambda——全是点鼠标级别，20 分钟拿满 $100。

**四个必须知道的规则**：

- **抵扣 Lightsail 有效**：官方明确 VPS 实例可用抵扣金支付，本文的出口机就在覆盖范围内
- **有效期 12 个月（自注册日起）**：所以它保住的是**第一年**，不是「$200÷$5=40 个月」——别被这种算法忽悠
- **任务要在开户 6 个月内完成**；加入 AWS Organizations 或启用高级功能后就不能再赚，个人用户不受影响
- 任务本身产生的少量费用从抵扣金里扣（EC2 记得做完就终止）；升级 Paid Plan **不影响**参加，官方明确免费/付费计划都能赚；到账可能有半小时延迟，在 Billing → Credits 里查

**算账**：完整线第一年 $60、路线 B 第一年约 $156，都在 $200 以内——**按本文做，第一年现金支出为 0**。抵扣金是全账户共享的，你要是同时玩别的 AWS 服务，额度会消耗得更快。

---

## 阶段 3：第一次登录出口机

### 3.1 密钥权限

macOS / Linux 在自己的电脑上执行（路径换成你的）：

```bash
chmod 600 ~/Downloads/LightsailDefaultKey-ap-northeast-2.pem
```

> Windows 的 OpenSSH 同样检查私钥权限（用 ACL），太松一样报 `bad permissions`，在文件属性里去掉多余账户的访问权即可。

### 3.2 连接

```bash
ssh -i ~/Downloads/LightsailDefaultKey-ap-northeast-2.pem ubuntu@203.0.113.10
```

第一次问 `Are you sure...` 输 `yes`。提示符变成 `ubuntu@ip-10-0-0-226:~$` 就登进去了。默认用户是 `ubuntu` 不是 `root`，管理员命令都要加 `sudo`。

### 3.3 顺手更新系统

```bash
sudo apt update && sudo apt upgrade -y
```

中途弹紫色画面问配置，直接回车选默认。

---

## 阶段 4：装 Tailscale，把三台机器连成一个网

### 4.1 它解决什么

代理端口直接开公网，全世界都能扫到白用。Tailscale 给每台机器发一个 `100.` 开头的虚拟内网 IP，**只有你自己的设备能互相访问**。

![Tailscale 组网](./images/05-组网.png)

### 4.2 注册

`tailscale.com` → Get started，用 Google 或 GitHub 登录。免费版 6 个用户、设备不限量，个人绰绰有余。

### 4.3 出口机上装

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

终端打印授权链接 → 复制到**自己电脑的浏览器**打开 → 点 Connect。回来跑 `tailscale status` 确认在线，记下虚拟 IP（本文假设 `100.64.0.1`）。

### 4.4 工作机上装

同样两条命令，同样浏览器授权。`tailscale status` 应看到两台以上设备，记下工作机 IP（本文假设 `100.64.0.2`）。测连通：

```bash
tailscale ping 100.64.0.1
```

看到 `pong` 就通。显示 `via DERP` 是走中继，能用，只是略慢。

### 4.5 操作台上装

`tailscale.com/download` 下载对应系统版本，登录**同一个账号**。`tailscale status` 三台都列出来，组网完成。

---

## 阶段 5：在出口机上装出口工具（gost / Magpie）

### 5.1 先判断装哪个

| 方案 | 做什么 | agent 能干什么 |
| --- | --- | --- |
| **gost** | 把**整台机器**的流量转出去 | 调模型、拉依赖、登录、联网，全能 |
| **Magpie** | 只把**「调模型」这一路**转出去 | 只能调模型，但不配代理变量 |

- 依赖已装好、登录已完成 → Magpie 就够，直接看 5.6
- agent 要 `npm install`、联网、重新登录 → 必须 gost，从 5.2 开始
- 不确定 → 先 gost，之后嫌代理变量麻烦再补 Magpie，不冲突

**5.2–5.7 的命令在出口机执行**（`ubuntu@ip-10-0-0-226:~$` 窗口）；5.8 在工作机执行。

### 5.2 安装 gost

```bash
sudo apt update
curl -fsSL https://github.com/ginuerzh/gost/releases/download/v2.11.5/gost-linux-amd64-2.11.5.gz | gzip -d > gost
chmod +x gost
sudo mv gost /usr/local/bin/
```

`gost -v` 能出版本号即成功。

### 5.3 创建启动脚本（不能省）

**为什么**：开机时 Tailscale 可能还没就绪，gost 拿不到虚拟 IP 会退而监听公网——等于把代理暴露给全世界。脚本就是让它**等到虚拟 IP 出现再启动**。

```bash
sudo nano /usr/local/bin/gost-ts-start.sh
```

原样粘入：

```bash
#!/bin/bash
set -euo pipefail

# 一直等，直到拿到 Tailscale 虚拟 IP
while ! TS_IP=$(tailscale ip -4 2>/dev/null); do
    sleep 1
done

# 只在虚拟 IP 上开端口，公网碰不到
exec /usr/local/bin/gost \
  -L "socks5://${TS_IP}:1080" \
  -L "http://${TS_IP}:8080"
```

粘贴用右键（SSH 里 Ctrl+V 有时不生效）。**nano 保存三步**：`Ctrl+O` → 回车 → `Ctrl+X`。然后：

```bash
sudo chmod +x /usr/local/bin/gost-ts-start.sh
```

### 5.4 配成开机自启

```bash
sudo nano /etc/systemd/system/gost-proxy.service
```

```ini
[Unit]
Description=Gost Proxy bind Tailscale IP
After=network.target tailscaled.service
Wants=tailscaled.service

[Service]
Type=simple
ExecStart=/usr/local/bin/gost-ts-start.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

保存后：

```bash
sudo systemctl daemon-reload
sudo systemctl enable gost-proxy
sudo systemctl start gost-proxy
sudo systemctl status gost-proxy
```

看到绿色 `Active: active (running)` 即成功，按 `q` 退出。

### 5.5 安全检查（非常重要）

```bash
ps aux | grep gost
```

✅ 必须看到 `socks5://100.64.0.1:1080` 这种**带具体虚拟 IP** 的行。
❌ 看到 `socks5://:1080`（冒号前为空）= 监听在公网，**立即** `sudo systemctl stop gost-proxy`，回 5.3 检查脚本、重做 5.4。

---

### 5.6 方案二：Magpie——只把模型 API 转出去

**代理是「偷偷把包转走」，反代是「明着换一个地址」**：agent 的请求打到出口机上的 Magpie 网关，由它替你去访问模型。

| 对比 | gost + 代理变量 | Magpie 反代 |
| --- | --- | --- |
| 靠什么导向 | `HTTP_PROXY` 环境变量 | `ANTHROPIC_BASE_URL` 等基址变量 |
| 漏配的后果 | 悄悄直连，报「地区不支持」，难排查 | 连不上网关直接报错，一眼看出 |
| 订阅凭据在哪 | 工作机 | 出口机 |

在**出口机**安装并启动：

```bash
curl -fsSL https://usemagpie.ai/install.sh | sh
MAGPIE_ADDR=100.64.0.1:3425 magpie serve
```

`MAGPIE_ADDR` 是关键：默认只听 `127.0.0.1`（仅本机），必须显式绑 Tailscale IP 才能让工作机用上。

> ⚠️ **千万别绑 `0.0.0.0`。** Magpie 默认无鉴权（API key 填任意值都能过，因为它假设你只听本机）。绑公网 = 把订阅挂在互联网上免费送人。

登录订阅：跑 `magpie` 进终端界面（TUI），在 Agent 页选 Claude Code / Codex / Gemini 走 OAuth。**登录发生在出口机的 IP 下**，正好符合 2.5 的「账号地区与 IP 一致」。

### 5.7 Magpie 开机自启

```bash
sudo nano /etc/systemd/system/magpie.service
```

```ini
[Unit]
Description=Magpie gateway (bound to Tailscale IP)
After=network-online.target tailscaled.service
Wants=network-online.target

[Service]
Type=simple
User=ubuntu
Environment=MAGPIE_ADDR=100.64.0.1:3425
ExecStart=/usr/local/bin/magpie serve
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now magpie
sudo systemctl status magpie
```

> 先 `which magpie` 确认实际路径再改 `ExecStart`，systemd 的 PATH 很短，别指望它自己找得到。

### 5.8 让 agent 指向 Magpie

在**工作机**上把基址变量写进 `/etc/environment`（为什么是这个文件，见 6.3）：

```bash
ANTHROPIC_BASE_URL=http://100.64.0.1:3425
OPENAI_BASE_URL=http://100.64.0.1:3425/v1
GOOGLE_GEMINI_BASE_URL=http://100.64.0.1:3425
```

Magpie 同一端口支持四种协议：OpenAI Chat、OpenAI Responses（Codex）、Anthropic Messages（Claude Code）、Gemini。要不要带 `/v1` 取决于客户端怎么拼路径，**报 404 就换另一种写法**。

验证（工作机上执行）：

```bash
curl -s http://100.64.0.1:3425/v1/models
```

能列出模型就通。

### 5.9 Magpie 和 gost 的边界（必看）

| 流量 | 走 Magpie？ | 还要 gost？ |
| --- | --- | --- |
| 调模型 API | ✅ | ❌ |
| OAuth 登录 | ❌ | ✅ |
| `npm/pip install`、拉镜像 | ❌ | ✅ |
| 联网查资料、抓网页 | ❌ | ✅ |

**Magpie 是叠加，不是替换**——只要 agent 要拉依赖、要登录、要联网，gost 就不能撤。

### 5.10 代价和风险

1. **内存**：本体几十 MB，$5 档跑得动；可选的本地模型约 1.6GB，0.5GB 机器开不了，开前先 `free -h`
2. **单点**：出口机一挂所有 agent 同时哑（gost 挂了只是慢，Magpie 挂了直接干不了活），`Restart=always` 别省
3. **凭据集中**：订阅 token 在出口机上，机器被入侵丢的是付费账号
4. **并发照样撞额度**：它是订阅轮转，不是绕限额
5. **条款风险**：反代复用订阅可能违反服务商条款，只给自己的 agent 用，别拼车

### 5.11 两个方案都要做的加固

```bash
ss -tlnp | grep -E '1080|8080|3425'   # 监听地址必须是 100.64.0.1，不能是 0.0.0.0
```

- 所有服务只绑 Tailscale IP
- Lightsail 防火墙只留必要端口，22 限定来源或只走 Tailscale
- SSH 只允许密钥登录
- Tailscale 只授权自己的设备

---

## 阶段 6：配置 Agent 工作机

**以下命令全部在工作机上执行（6.4、6.5 除外）。这是全流程最容易出问题的一段，按顺序做。**

### 6.1 装 agent

以 agy 为例：

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

Claude Code、Codex 按官方方式装。装完通常在 `~/.local/bin/`。

### 6.2 做成系统级软链接（别跳过）

**为什么**：`~/.local/bin` 不在非交互 SSH 的 PATH 里。Orca 远程启动 agent 会报「agent not found」，但你手敲又是好的——极易误判。

```bash
sudo ln -sf ~/.local/bin/agy /usr/local/bin/agy
sudo ln -sf ~/.local/bin/claude /usr/local/bin/claude
sudo ln -sf ~/.local/bin/codex /usr/local/bin/codex
```

装在别处的用 `which <命令>` 查真实路径再链。

### 6.3 代理变量写进 /etc/environment（别跳过）

**为什么不能只写 `~/.bashrc`**：

| SSH 调用方式 | 场景 | 读 `~/.bashrc`？ |
| --- | --- | --- |
| 交互式登录 | 你手动 ssh 进去敲命令 | ✅ |
| **非交互式** | `ssh host '命令'`、**Orca 启动 agent** | ❌（`~/.profile` 也不读） |

只写 `~/.bashrc`，agent 起来时看不到代理变量，会直连出去。`/etc/environment` 由 PAM 在每次会话建立时加载，两种方式全覆盖：

```bash
sudo nano /etc/environment
```

在末尾追加四行（**不写 export、等号两边不留空格、不加引号**）：

```
HTTP_PROXY=http://100.64.0.1:8080
HTTPS_PROXY=http://100.64.0.1:8080
ALL_PROXY=socks5://100.64.0.1:1080
NO_PROXY=localhost,127.0.0.1,::1,192.168.0.0/16,10.0.0.0/8,172.16.0.0/12,100.64.0.0/10,.tailscale.com,tailscale.com,.ts.net,ts.net
```

保存即生效（下次 SSH 连接自动加载），不用重启服务。

**只写这一个地方。** 不要再往 `~/.bashrc`、`~/.profile` 里写一份，看起来是「双保险」，实际是埋雷：登录时 PAM 先读 `/etc/environment`，随后 login shell 又执行 profile 里的 `export`，**后写的把先写的覆盖掉**。以后你在 `/etc/environment` 里加域名会不生效，而 `cat` 文件明明是对的——这个现象能坑掉一整个下午。已在两个文件里写过的，用 `sed` 注释掉，只留 `/etc/environment`：

```bash
sed -i '/^export NO_PROXY=/s/^/# /' ~/.bashrc ~/.profile
```

**⚠️ NO_PROXY 那一长串一段都不能少**：`100.64.0.0/10` 排除虚拟网段（否则自己代理自己）；内网三段避免局域网被绕出去；**最隐蔽的是 `.tailscale.com` / `.ts.net`**——漏了它，Tailscale 连控制服务器的请求会被代理截走，而代理又要靠 Tailscale 隧道才能到达，**循环依赖**。不立刻报错，只是偶尔重连、ping 变慢，极难排查。配完按 7.4 验证 `tailscale netcheck` 输出里没有 `using proxy`。

### 6.4 配 SSH 密钥登录（在操作台执行）

Orca 后台启动 agent 时**没法弹框让你输密码**，必须密钥免密。

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@100.64.0.2
ssh user@100.64.0.2 'echo ok'   # 输出 ok 且不问密码即成功
```

> Windows 没有 `ssh-copy-id`，PowerShell 等价：
> `type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh user@100.64.0.2 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"`

如果提示 `Enter passphrase`（key 设了密码短语），Orca 会卡住。两个选择：

```bash
# A：交给 ssh-agent 记住（macOS 可加 --apple-use-keychain 存钥匙串）
ssh-add ~/.ssh/id_ed25519
# B（更稳）：专门生成一把无密码的给 Orca
ssh-keygen -t ed25519 -f ~/.ssh/id_orca -N ""
ssh-copy-id -i ~/.ssh/id_orca.pub user@100.64.0.2
```

顺手 `chmod 600 ~/.ssh/id_ed25519`，权限太松 ssh 会报 `bad permissions`。

### 6.5 从操作台远程验证（最容易漏）

在**操作台**执行两条：

```bash
ssh 100.64.0.2 'env | grep -i proxy'        # ① 应输出四行代理变量
ssh 100.64.0.2 'agy --version && claude --version'   # ② 应出版本号
```

这两条模拟的就是 Orca 的调用方式：**这里过不了，Orca 一定过不了；这里过了，Orca 基本没问题。**

① 为空 = `/etc/environment` 没生效，可能 sshd 没走 PAM，改用 `~/.ssh/environment`（需服务端 `PermitUserEnvironment yes`）。

### 6.6 放代码仓库

```bash
git --version   # 没有就 sudo apt install -y git
cd ~ && git clone <你的仓库地址>
```

### 6.7 查磁盘

每个任务一个 git worktree，等于多占一份代码。`df -h ~` 保证十几个 G 余量。

---

## 阶段 7：验证整条链路

### 7.1 工作机上对比两条命令

![验证对比](./images/06-验证对比.png)

```bash
curl --noproxy '*' https://httpbin.org/ip   # 不走代理：你家宽带 IP
curl https://httpbin.org/ip                 # 走代理：出口机 IP
```

**两个 IP 不一样，且第二条是你选的地区（本文示例韩国）= 成功。**

### 7.2 确认出口地区

```bash
curl ipinfo.io
```

返回里 `country` 是目标地区（本文示例 `"KR"`，城市 Incheon）就对了。

### 7.3 返回了 IPv6？

偶尔返回 `2001:db8:...` 不是故障，是优先走了 IPv6。需要时 `curl -4` 强制 IPv4。

### 7.4 网络自检清单（换机器换网络时重跑）

```bash
env | grep -i proxy                # ① 代理变量在不在
tailscale netcheck 2>&1 | head -3  # ② 不能出现 "using proxy"（出现了=6.3 的 NO_PROXY 漏了）
tailscale status                   # ③ direct=直连；relay/DERP=中继，能用但慢
curl ipinfo.io                     # ④ country 是目标国家
```

延迟参考，**别看到 200ms 就以为坏了**：

| 链路 | 正常范围 |
| --- | --- |
| 操作台 ↔ 工作机 | 1–3ms（同局域网时） |
| 工作机 ↔ 出口机 | 30–250ms（跨国，看运营商路由） |
| 工作机 → AI 服务商 | 200–300ms |

延迟偏高时：`for i in 1 2 3 4 5; do tailscale ping -c 1 100.64.0.1; done` 连测五次，波动小于 10ms = 固定路由，改配置没用；想看卡在哪一跳用 `mtr -rwc 20 203.0.113.10`（`Loss%` 高多半是路由器限速 ICMP，curl 能通就不是真丢包）。国内访问韩国 200ms 常见原因是运营商绕道美国，只能换线路，改软件无效——而模型推理本身要几秒，这 200ms 不值得折腾。

---

## 阶段 8：在操作台上装 Orca，接上工作机

### 8.1 这个模式是什么

![Orca 远程示意](./images/07-Orca.png)

Orca 的 **SSH Target** 模式：agent 和代码在远程跑，编辑器、diff、界面留在你本地。**不用改 agent 任何配置**，认证、流式输出、工具调用原样工作。

### 8.2 安装

官网 `onorca.dev` 或 GitHub `stablyai/orca` 下载对应平台版本，初始设置随便选个项目文件夹（后面会改）。

### 8.3 配置 SSH 主机

设置 → SSH → 添加主机：**地址填 Tailscale 虚拟 IP `100.64.0.2`，别填公网 IP**（路线 B 填出口机 `100.64.0.1`、用户名 `ubuntu`）；用户名 `user`；认证选密钥指向私钥。点「测试连接」，成功即可。

> 提示 setup-needed 不可选：通常是主机没配好该项目，或缺 git。

### 8.4 配 SSH 别名（强烈建议）

操作台上 `nano ~/.ssh/config`，加入：

```
Host work
    HostName 100.64.0.2
    User user
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 60
```

之后 Orca 里填 `work` 就行，`ServerAliveInterval` 还防空闲断连。

### 8.5 创建工作树

新建任务/工作树：项目选工作机上的仓库，**`Run on` 选 `work`**。侧边栏会标出它跑在远程。

---

## 阶段 9：在 Orca 里真正跑起 agent

### 9.1 连通性自检（全方案最重要的验收点）

在远程工作树的终端里：

```bash
curl ipinfo.io
```

**必须返回出口机所在地的 IP**。不是 = 6.3 的代理没覆盖到 Orca 的调用路径，回去重做。这步过了，后面基本不会有网络问题。

### 9.2 启动

远程终端里直接 `claude` / `codex` / `agy`，或用 Orca 的 agent 选择器。

### 9.3 agy 首次登录

终端打印授权链接 → 用**手机浏览器或常用电脑浏览器**打开（别用 App 内嵌浏览器，回调易出错）→ 登录目标 Google 账号同意授权 → 复制授权码粘回终端。

**账号风险两句话**：浏览器授权是官方标准流程，不违规，通常只是多一道二次验证；但授权后的请求从海外服务器 IP 发出，与登录位置不一致，可能被限制的是 Antigravity 这个服务，不是整个 Google 账号。

降低风险：授权用**平时登录该账号的那台手机**的浏览器（Safari / Chrome）+ 蜂窝流量，不挂代理，保持「人机一致」；提前开两步验证；别一天内在几个国家的 IP 间横跳。遇到 403/地区不支持先怀疑服务商限制，不是网络。

### 9.4 验收：让它真干一件事

> 在这个仓库里新建一个 hello.txt，写一行字，然后告诉我你改了什么。

三样都对 = 远程 agent 正常工作：终端有输出；Orca 出现文件 diff；工作机上真有这个文件（`ssh work 'ls ~/你的仓库'`）。

### 9.5 后续使用

- 一个任务一个工作树，别混用；定期清理旧 worktree（`df -h` 盯着磁盘）
- **别把 `.env` 放进 `.worktreeinclude`**——Orca 默认带权限绕过参数启动 agent，等于把密钥发给每个会话；初始化用 `scripts.setup`
- 并行数量看工作机 CPU 内存，不是无限开

---

## 阶段 10：AWS 上到底会花多少钱

只算 AWS，AI 订阅费不在本文范围。结构很简单：**一个实例 + 一个静态 IP，其余都是「不小心才踩到」的**。新用户的 $200 抵扣金（2.8）能盖住第一年，下面按抵扣金用完后的原价算。

### 10.1 必付项

**每月 $5，没有别的。** 静态 IP 挂在实例上免费；系统盘含在套餐里；gost / Tailscale / Orca 不在 AWS 账单里。按小时计费、不超过月费上限，月中删实例只收实际小时数。

### 10.2 套餐怎么选

| 套餐 | 内存 | 硬盘 | 流量 | 适合 |
| --- | --- | --- | --- | --- |
| **$5** | 0.5GB | 20GB | 1TB | 只当出口（路线 A、完整线） |
| **$7** | 1GB | 40GB | 2TB | 留余量，跑 agent 仍紧 |
| **$12** | 2GB | 60GB | 3TB | 出口机跑 agent 起步档（路线 B） |
| **$24** | 4GB | 80GB | 4TB | 路线 B + 编译 / Docker |

**只转发 $5 够；跑 node 进程和编译 $12 起步**——agent 不烧 CPU 烧内存，常驻 300–800MB，叠加安装编译，0.5GB 直接 OOM。流量不用慌：agent 传纯文本，吃流量的是拉依赖，套餐越大额度越多。

### 10.3 四个「不小心就扣钱」的地方

1. **停机不省钱**：`Stopped` 照样计费，只有**删除**才停。删前先做快照。
2. **静态 IP 解绑超 1 小时收费**：$0.005/小时（约 $3.6/月）。删实例顺手释放 IP。
3. **流量超额只收出站**：入站永远免费；超额亚太约 $0.12–0.14/GB。注意**工作机的 `apt upgrade`、`npm install` 继承了代理变量也走出口机**，挂代理下载大文件很快见底。
4. **快照/块存储按量**：快照 $0.05/GB·月（增量计费），块存储 $0.10/GB·月。**路线 B 快照不是可选项**——实例一删代码全没，每月 $1–2 买保险，值。

### 10.4 总账

| 路线 | 每月 | 一年 |
| --- | --- | --- |
| 仅出口不跑 agent（$5） | $5 | $60（约 430 元） |
| 完整线（$5 + 偶尔快照） | $6–7 | $72–84（约 520–600 元） |
| 路线 B（$12 + 快照） | $13–14 | $156–168（约 1120–1210 元） |
| 路线 B 重载（$24 + 快照） | $25–26 | $300–312（约 2160–2250 元） |

按 $1 ≈ 7.2 元粗算，汇率和境外手续费会略高。Budgets 告警、入站流量、升级账户本身都免费。

**把抵扣金算进来**：第一年 $60（完整线）或 $156（路线 B）都在 $200 额度内，**第一年现金支出 0 元**；抵扣金 12 个月到期，第二年起按上表付费。有闲置机器走完整线，长期也就每月一杯咖啡。

### 10.5 设个账单告警（两分钟）

`console.aws.amazon.com/billing/` → **Budgets** → Create budget → 模板选 **Zero spend budget**（有消费就通知）或 **Monthly cost budget**（填 $10）→ 填邮箱 → Create。**从首页 Explore AWS 的 Budgets 任务入口做这一步，顺手赚 $20（见 2.8）。**账单一动就收邮件，别等月底吓一跳。注册那笔 $1 预授权不是扣费，几天自动释放。

---

## 常见报错对照表

| 现象 | 原因 | 怎么办 |
| --- | --- | --- |
| 区域里只有悉尼 / 首尔是灰的 | 账号还是 Free Tier | 升级 Paid Plan（2.3） |
| 已升级但首尔还是灰的 | 浏览器缓存旧状态 | 退出重新登录（2.3） |
| `403 Incomplete AWS registration` | 身份验证没走完 | 等几小时到 1 个工作日，超两天开工单 |
| Orca 找不到 agent | `~/.local/bin` 不在非交互 PATH | 做软链接（6.2） |
| 改了 `/etc/environment` 却毫无效果，`env` 里还是旧值 | `~/.bashrc` / `~/.profile` 里有重复的 `export NO_PROXY`，登录后覆盖了 PAM 读到的值 | `grep -rn "值里的特征串" /etc /home` 定位，注释掉 profile 里的重复定义（6.3） |
| agent 起来了连不上模型 / `ssh host 'env \| grep proxy'` 为空 | 非交互 shell 没加载代理变量 | 写 `/etc/environment`（6.3），别只改 `~/.bashrc` |
| 远程终端 `curl ipinfo.io` 不是目标地区 | 代理没生效 | 回 6.3 重做 |
| `ps aux \| grep gost` 显示 `socks5://:1080` | 脚本没生效，监听公网 | 立即 stop，查脚本后重启（5.5） |
| `bind: address already in use` | 端口被旧进程占着 | `sudo systemctl stop gost-proxy` |
| 服务一直 `inactive` | 启动失败 | `journalctl -u gost-proxy -n 30` 看报错 |
| 工作机 curl 全断 | Tailscale 没通 | `tailscale ping 100.64.0.1` |
| Orca 连不上远程主机 | 用了公网 IP | 改成 Tailscale IP `100.64.0.2` |
| 返回 `2406:...` / IPv6 | 正常现象 | 需要时 `curl -4` |
| agy 地区不支持 / 403 | 服务商侧限制 | 换账号环境，别死磕网络 |
| 工作机磁盘满 | worktree 累积 | 清理旧工作树 |

---

## 命令速查表

### 出口机上

```bash
sudo systemctl status gost-proxy    # 代理服务状态
sudo systemctl restart gost-proxy   # 重启代理
journalctl -u gost-proxy -f         # 实时日志
ps aux | grep gost                  # 确认监听地址
sudo systemctl status magpie        # Magpie 网关状态
ss -tlnp | grep 3425                # 确认 Magpie 绑虚拟 IP
tailscale status                    # 内网设备列表
```

### Agent 工作机上

```bash
env | grep -i proxy                          # 代理变量
curl --noproxy '*' https://httpbin.org/ip    # 真实 IP
curl https://httpbin.org/ip                  # 代理 IP
curl ipinfo.io                               # 出口国家
df -h ~                                      # 磁盘
tailscale status
```

### 操作台上

```bash
ssh work                            # 别名登录
ssh work 'env | grep -i proxy'      # 模拟 Orca 验证代理
ssh work 'agy --version'            # 验证非交互可用
tailscale status                    # 三台是否都在
```

---

## 免责声明与合规提示

1. **遵守当地法律法规。** 本文是个人技术学习笔记；跨境网络信道的建立与使用须符合当地监管要求，本文不构成任何规避监管的建议。
2. **服务商条款。** 通过代理或反代复用订阅可能违反 AI 服务商条款，导致限流、封号，风险自担。
3. **数据与保密。** 海外服务器上的代码、密钥注意公司保密与数据出境合规，别把单位敏感资产放进个人环境。
4. **时效性。** 价格、界面、免费额度以官方页面为准。
5. **安全自负。** 机器归你管，端口密钥防火墙照 5.11 加固；配置不当的损失作者不承担责任。
