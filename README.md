# DMIT 重装系统完整教程：后台一键操作、常见系统选择、SSH密钥重置怎么做？（附 DMIT 最新套餐价格表与优惠码）

买了 DMIT 的 VPS，折腾了一段时间之后，系统搞乱了，或者想换个更熟悉的发行版——这时候就得重装系统了。

**DMIT 重装系统**这个操作本身不复杂，后台有专门的"重建实例"按钮，选好系统点确认就行。但有几个地方容易踩坑：SSH密钥的处理、root密码的开启、以及重装后连接不上的问题，这些坑每隔一段时间就有人掉进去。

这篇文章把整个流程从头到尾捋一遍，顺带说说选哪个系统更省心，以及 DMIT 目前的套餐价格和优惠情况。

---

## DMIT 是什么，适合谁用

简单说一句：DMIT 是 2018 年开始运营的美籍华人 VPS 商家，美国纽约注册，核心卖点是 CN2 GIA、CMIN2 等对国内优化的高端线路，全系 AMD EPYC 处理器，企业级 SSD，不超售。支持支付宝、微信、PayPal 付款，有中文客服。

机房分布在美国洛杉矶（LAX）、中国香港（HKG）、日本东京（TYO）三地。每个机房对应 Premium（CN2 GIA 旗舰）、Eyeball（CMIN2 性价比）、Tier 1（国际线路经济型）三条产品线。

👉 [查看 DMIT 最新套餐与价格](https://www.dmit.io/aff.php?aff=18446)

---

## DMIT 重装系统前要做的事

重装会清空硬盘上的全部数据。这一点不需要解释太多。在点那个"重建"按钮之前，把需要保留的东西备份好。

另外，DMIT 默认提供**一个免费快照**名额。如果之前没用过，可以在重装前先建一个快照作为回退点——万一新系统折腾坏了，还有个退路。后台快照功能在服务详情页很显眼，找到就能用。

---

## DMIT 重装系统操作步骤

整个流程非常直接，按下面的步骤来：

1. **登录 DMIT 后台**：打开 DMIT 官网，右上角点"登录"，进入客户中心（Client Area）。
2. **找到你的 VPS 服务**：左边导航栏点"服务"，找到对应的 VPS，点进去。
3. **进入实例管理页**：在 VPS 详情页，找到"重建"或"Rebuild"按钮（有时候叫"重建实例"）。
4. **选择操作系统**：系统列表覆盖比较全——Debian、Ubuntu、CentOS 常见发行版都有，还有一些小众选项。选你熟悉的那个。
5. **确认操作**：系统会提示确认，确认后自动开始重建。整个过程大概几分钟完成。
6. **重新下载 SSH 密钥**：重装完成后，原来的 SSH 密钥失效了。需要在"SSH金钥管理"里重新生成并下载密钥。

就这六步。大鸟博客的测试记录显示，DMIT 的后台系统列表相当全面，常见发行版基本都覆盖了。

---

## 重装后 SSH 连不上怎么办

这是最高频的问题。DMIT **默认只支持 SSH 密钥登录，不支持密码登录**，所以重装后遇到连接失败，通常是这几个原因：

**原因一：旧密钥失效，没重新下载**

重装系统后，后台会重新生成一对密钥。你之前保存的私钥已经不能用了。去后台 → SSH金钥管理 → 重新生成 → 下载，解压后用 `private_key` 文件夹里的 `id_rsa.pem` 文件重新连接。

**原因二：SSH工具记住了旧的主机指纹**

重装后服务器端的公钥变了，SSH 客户端会报错"Host key verification failed"。解决方法：删除本地 `~/.ssh/known_hosts` 里对应的那行记录，或者手动运行：

bash
ssh-keygen -R 你的VPS_IP


然后重新连接即可。

**原因三：想用密码登录，但 SSH 配置没改**

DMIT 提供在后台设置 root 密码的功能，但设置好密码只能用于 VNC 控制台访问，SSH 默认还是拒绝密码登录的。

要开启 SSH 密码登录，先用密钥连上服务器，然后执行：

bash
passwd  # 设置 root 密码
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin yes/g' /etc/ssh/sshd_config
sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/g' /etc/ssh/sshd_config
service sshd restart
reboot


注意：改完 SSH 配置后需要重启服务器，新密码才会在 SSH 登录中生效。

---

## 选什么操作系统

这个问题没有标准答案，但有几个实用建议：

**Debian 12**：最稳定，依赖管理清晰，服务器首选。如果你没有特别偏好，从这里开始。

**Ubuntu 22.04 LTS**：软件包最新，社区资料最多，新手友好。部署一些新框架或服务时，遇到问题更容易搜到解决方案。

**CentOS / AlmaLinux / Rocky Linux**：企业环境常用，如果你有特定的生产需求或者有历史遗留配置依赖 RHEL 系，选这个。但 CentOS 7 已经停止支持，别再装了。

搭梯子、科学上网类需求：Debian 或 Ubuntu 都没问题，脚本兼容性都很好。

---

## 用脚本重装（进阶方法）

如果你想从一个系统切换到官方列表里没有的发行版，或者想安装 Windows，可以用第三方一键重装脚本。常用的是 `bin456789/reinstall` 这个开源项目。

基本用法：

bash
# 先下载脚本
curl -O https://raw.githubusercontent.com/bin456789/reinstall/main/reinstall.sh

# 安装 Linux（以 Debian 12 为例）
bash reinstall.sh debian-12

# 安装 Windows（需要提供 ISO 地址）
bash reinstall.sh windows --iso=https://example.com/windows.iso --image-name='Windows 10 ...'

# 安装完成后重启
reboot


**需要注意的是**：DMIT 的部分套餐用脚本重装后可能出现网络问题，社区有用户反映在 DMIT 上跑 `bin456789/reinstall` 脚本重装 Debian 13 后出现 IPv4 地址丢失的情况。如果遇到脚本重装后连不上网，最保险的处理方式是通过 VNC 控制台检查网络配置，或者直接用后台官方重装功能重来一遍。

**遇到这种情况，优先推荐用后台官方重装**，稳定性更有保障。

---

## 重装后建议做的几件事

装好系统，连上去之后，建议按顺序做这几件事：

1. **立刻做快照**（如果还没用过这个名额）。系统刚装好、还没开始折腾的时候是做快照的最佳时机。
2. **开启 BBR 加速**（可选，推荐）：
   bash
   echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
   echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
   sysctl -p
   
3. **测试网络延迟**：DMIT 洛杉矶 Pro 系列测试 IP 是 `154.17.2.2`，香港可以 ping 对应测试地址看看延迟是否正常。
4. **更新软件包**：
   bash
   # Debian/Ubuntu
   apt update && apt upgrade -y
   # CentOS/AlmaLinux
   yum update -y
   

---

## DMIT 套餐对比表（主要系列）

以下是 DMIT 目前在售的主要套餐，数据参考官网 2026 年 4 月版本，具体以官网实时为准。

### 洛杉矶 LAX — AN4.Pro（CN2 GIA 高端线路）

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|---|
| TINY | 1核 | 2GB | 20GB | 1000GB | 1Gbps | $88.88/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=237) |
| Pocket | 2核 | 2GB | 40GB | 1500GB | 4Gbps | $159.98/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=238) |
| STARTER | 2核 | 2GB | 80GB | 3000GB | 10Gbps | $29.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=239) |
| MINI | 4核 | 4GB | 80GB | 5000GB | 10Gbps | $58.88/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=240) |
| MICRO | 4核 | 4GB | 160GB | 7000GB | 10Gbps | $74.99/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=241) |

### 洛杉矶 LAX — AN4.EB（CMIN2 性价比线路）

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|---|
| TINY | 1核 | 2GB | 20GB | 1500GB | 2Gbps | $88.88/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=245) |
| Pocket | 2核 | 2GB | 40GB | 3000GB | 4Gbps | $159.98/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=246) |
| STARTER | 2核 | 2GB | 80GB | 5000GB | 10Gbps | $29.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=247) |
| MINI | 4核 | 4GB | 80GB | 10000GB | 10Gbps | $58.88/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=248) |

### 洛杉矶 LAX — AN5.T1 大流量国际线路

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|---|
| V2C2G | 2核 | 2GB | 40GB | 5000GB | 10Gbps | $14.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=169) |
| V2C4G | 2核 | 4GB | 80GB | 10000GB | 10Gbps | $23.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=170) |
| V4C4G | 4核 | 4GB | 120GB | 20000GB | 10Gbps | $36.90/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=171) |

> 套餐实时库存和价格以 DMIT 官网为准。👉 [前往 DMIT 查看全部套餐](https://www.dmit.io/aff.php?aff=18446)

---

## 退款与 IP 更换政策

DMIT 的退款规则：购买后 3 天内、流量使用不超过 30GB，可申请全额退款（扣除支付网关手续费）；购买后 30 天内可申请按剩余价值的部分退款。对于新用户来说，这个 3 天试用窗口还是挺友好的。

IP 被墙怎么处理：Premium 和 Eyeball 系列，如果 IP 确实被墙，每 15 天可以免费更换一次；其他情况换 IP 收费 $5/次。社区反馈来看，这个政策在同类服务商里算比较实在的。

---

## 当前有效优惠码整理

以下优惠码来自 2026 年社区整理，具体有效期以下单时验证为准：

- **LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF**：洛杉矶 EB 系列，季付及以上，8 折循环折扣
- **2025-TYO-T1-HI-GSL-NON-MONTHLY-30OFF**：东京 T1 系列，季付及以上，7 折折扣
- **2025-TYO-T1-HI-GSL-MONTHLY-10OFF**：东京 T1 系列，月付，9 折
- **202510_HKG_TYO_T1_30OFF_RECURRING**：香港 & 东京 T1，季付及以上（不含 WEE），7 折循环
- **HKG-T1-ANNUALLY-45OFF-RECUR**：香港 T1 年付，55 折循环 + 升级配置

使用方法：在结算页面找到 "Promo Code" 输入框，填入优惠码后点"Validate Code"验证即可。

👉 [立即获取 DMIT 最新折扣套餐](https://www.dmit.io/aff.php?aff=18446)

---

## 常见问题 FAQ

**Q：DMIT 重装系统会换 IP 吗？**

不会。重装系统只是重新安装操作系统，IP 地址不变。如果你想更换 IP，需要走 IP 更换流程（满足条件每 15 天免费一次，否则 $5/次）。

**Q：重装系统需要关机吗？**

不需要手动操作。后台发起重建请求后，系统会自动处理关机 → 安装 → 启动的全流程，你不需要提前关机。

**Q：重装后 SSH 密钥还能用吗？**

不能用了，需要重新生成。进入后台 → 找到对应服务 → SSH 金钥管理 → 重新生成 → 下载新密钥，用新密钥的 `id_rsa.pem` 重新连接。

**Q：DMIT VPS 默认用什么用户登录？**

默认使用 root 用户通过 SSH 密钥登录。系统没有单独创建普通用户。

**Q：想在 DMIT 上装 Windows 系统可以吗？**

官方后台不提供 Windows 镜像。理论上可以通过第三方 DD 脚本安装，但 DMIT 的网络配置比较特殊，部分用户反映 DD 后网络不通，需要通过 VNC 手动修复。如果没有明确需求，不建议在 DMIT 上折腾 Windows。

---

## 总结一下

DMIT 的后台重装系统操作本身很简单——几步点击，选好系统，等几分钟。真正需要注意的是重装后的 SSH 密钥更新，以及如果想用密码登录还需要手动改 SSH 配置。按照本文的步骤来，基本不会踩坑。

如果你还没有 DMIT 的 VPS，洛杉矶和香港机房的 CN2 GIA 线路对国内访问速度相当不错，3 天内不满意可以全额退款，风险不大。

👉 [前往 DMIT 领取最新套餐优惠](https://www.dmit.io/aff.php?aff=18446)
