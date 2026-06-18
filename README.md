# 用搬瓦工搭建 WordPress 完整教程：从买 VPS 到网站上线，套餐怎么选？环境怎么装？域名解析和 SSL 证书怎么配？一篇搞定

搬瓦工（BandwagonHost）的 VPS 用来搭 WordPress 博客，是个人建站圈里相当主流的选择。便宜、稳定、KiwiVM 后台好用，最低 $49.99 年付就能拿到一台能跑 WordPress 的 KVM 虚拟机。

这篇文章从头到尾把流程写一遍——套餐选哪个、系统怎么装、LNMP 环境怎么配、WordPress 怎么安装、SSL 证书怎么弄——每一步都是实际走过的，不是搬运的文档。

---

## 搬瓦工是什么？适合用来搭 WordPress 吗？

搬瓦工是加拿大 IT7 Networks 旗下的 VPS 服务商，做了十几年了。对于要用搬瓦工搭建 WordPress 的人来说，它有几个优势值得说清楚：

- KVM 虚拟化，可以装 BBR 加速，对国内访问体验有帮助
- 提供 CN2、CN2 GIA-E、香港 CN2 GIA 等多种线路，按需求和预算选
- KiwiVM 控制面板支持一键重装系统，20+ 个 Linux 发行版可选
- 免费自动备份和快照，跑 WordPress 不用太担心数据丢失
- 新用户 30 天内不满意可以全额退款

一个轻量 WordPress 博客，每天几百到几千 PV，1GB 内存的 VPS 基本够用。如果你是第一次建站，或者想把自己的一个小项目挂出去，搬瓦工的入门套餐性价比在同价位里算扎实的。

👉 [查看搬瓦工全部套餐与当前价格](https://bit.ly/BanWaGon)

---

## 套餐怎么选：搬瓦工现有方案对比

搬瓦工目前主要有四条产品线，跑 WordPress 用得上的套餐整理在下面。

### 常规在售套餐

| 套餐系列 | 内存 | SSD | 月流量 | 带宽 | 线路 | 价格 | 购买 |
|---|---|---|---|---|---|---|---|
| KVM 20G（入门） | 1GB | 20GB | 1TB | 1Gbps | 普通线路 | $49.99/年 | [ 选这个方案](https://bwh81.net/aff.php?aff=80238&pid=57) |
| KVM 40G | 1GB | 40GB | 2TB | 1Gbps | 普通线路 | $99.99/年 | [ 选这个方案](https://bwh81.net/aff.php?aff=80238&pid=58) |
| CN2 GIA-E（A） | 2GB | 40GB | 1TB | 2.5Gbps | CN2 GIA 三网优化 | $169.99/年 | [ 选这个方案](https://bwh81.net/aff.php?aff=80238&pid=87) |
| CN2 GIA-E（B） | 4GB | 80GB | 2TB | 2.5Gbps | CN2 GIA 三网优化 | $299.99/年 | [ 选这个方案](https://bwh81.net/aff.php?aff=80238&pid=88) |
| 香港 CN2 GIA（A） | 2GB | 40GB | 500GB | 1Gbps | 香港 CN2 GIA，三网直连 | $89.99/月 | [ 选这个方案](https://bwh81.net/aff.php?aff=80238&pid=104) |
| 香港 CN2 GIA（B） | 4GB | 80GB | 1TB | 1Gbps | 香港 CN2 GIA，三网直连 | $155.99/月 | [ 选这个方案](https://bwh81.net/aff.php?aff=80238&pid=105) |

**备注**：流量 1TB = 1000GB，硬盘均为 SSD，KVM 虚拟化。CN2 GIA-E 套餐支持多达 12 个机房自由迁移，包括美国洛杉矶、日本软银、加拿大等。

**限量版套餐**单独说一句：搬瓦工不定期上线限量版，同配置通常比常规套餐便宜 30-50%，但库存有限，出现了不用犹豫。有没有货随时上官网看。

### 对于 WordPress 建站，怎么选

说实话，单纯为了跑 WordPress 博客，线路这事没那么玄。如果主要读者在国内，CN2 GIA-E $169.99/年的方案已经很好用了，访问速度比 KVM 普通线路明显快，三网回程都走 CN2 GIA，不是只有电信走。

KVM $49.99/年适合的是什么人：测试用途、学生党、或者网站流量真的非常小（每天 100 PV 以内）。这个价位不要对速度有太高期待，能用，但不算快。

香港套餐延迟低到离谱，广东方向实测下来可以 9ms 左右，但月付 $89.99 起步，跑个 WordPress 博客有点溢出。如果你是做面向国内用户的商业站点，才值得考虑。

---

## 准备工作：买 VPS 之前要确认的事

1. **有没有域名**：WordPress 必须绑定域名才能正常使用，VPS 买完之后，要先把域名 A 记录解析到 VPS 的 IP 上，等解析生效（一般几分钟到几小时）才能配 SSL。
2. **SSH 工具**：Windows 用 PuTTY 或者 Windows Terminal + OpenSSH 都行，Mac 直接用系统终端。
3. **记住 root 密码**：搬瓦工购买完成后 KiwiVM 里可以看到 root 密码和 SSH 端口，不是默认 22 端口，要注意。

👉 [立即选择搬瓦工套餐，开始建站](https://bit.ly/BanWaGon)

---

## 第一步：登录 KiwiVM，安装 Debian/Ubuntu 系统

搬瓦工 VPS 默认装的系统一般是 Rocky Linux，但跑 WordPress 更推荐 Debian 12 或者 Ubuntu 22.04，包管理器更友好，LNMP 支持也好。

在 KiwiVM 控制面板里：

1. 点击 **Main controls** → **Stop** 先关闭 VPS
2. 点击 **Install new OS**
3. 在列表里选择 `debian-12-x86_64` 或者 `ubuntu-22.04-x86_64`
4. 勾选确认，点击 **Reload**
5. **记住新的 root 密码和 SSH 端口**，装完系统之后密码会重置

等两分钟，VPS 重装完成后就可以 SSH 进去了。

bash
ssh root@你的VPS_IP -p SSH端口号


---

## 第二步：安装 LNMP 环境（Nginx + MySQL + PHP）

用搬瓦工搭建 WordPress，环境这块推荐 LNMP 而不是 LAMP。原因很简单：Nginx 比 Apache 占内存少，1GB 内存的 VPS 上 Nginx 跑起来更轻松，留给 WordPress 的资源更多。

### 安装 LNMP 一键包

SSH 进 VPS 后，执行以下命令：

bash
# 先更新系统
apt update && apt upgrade -y

# 安装 screen，防止断开连接导致安装中断
apt install screen -y
screen -S lnmp

# 下载并安装 LNMP（安装时间大概 20-40 分钟）
wget http://soft.lnmp.com/lnmp/lnmp2.0.tar.gz
tar zxvf lnmp2.0.tar.gz
cd lnmp2.0
./install.sh lnmp


安装过程中会提示选择 MySQL 版本和 PHP 版本，WordPress 要求 PHP 7.4 以上，选 8.1 或者 8.2 都没问题，MySQL 选 8.0 就好。

中途断开了 SSH 也不用慌，重新连上后执行 `screen -r lnmp` 就能回到安装界面。

安装完成后屏幕会显示 `LNMP Status` 表格，看到 Nginx、MySQL、PHP 都是 running 状态就对了。

---

## 第三步：创建网站和数据库

LNMP 装好之后，执行：

bash
lnmp vhost add


按照提示一步一步填：

1. 输入你的域名（比如 `example.com`），是否添加其他域名选 `n`
2. 网站目录用默认的就行，直接回车
3. 伪静态（Rewrite）选 `y`，规则输入 `wordpress`
4. 是否创建数据库选 `y`，输入数据库名和密码（记住，后面配 WordPress 要用）

建好之后，在 `/home/wwwroot/你的域名/` 目录下就有了网站根目录。

---

## 第四步：下载并配置 WordPress

bash
# 进入网站根目录
cd /home/wwwroot/你的域名

# 下载 WordPress（如果连不上 wordpress.org 可以先下载到本地再传上去）
wget https://wordpress.org/latest.tar.gz

# 解压并移动文件
tar zxvf latest.tar.gz
mv wordpress/* ./
rm -rf wordpress latest.tar.gz

# 设置权限
chmod -R 755 /home/wwwroot
chown -R www /home/wwwroot


然后浏览器打开你的域名，会自动跳出 WordPress 安装向导。填入刚才创建的数据库名、数据库用户名、密码，数据库主机填 `localhost`，直接 Next 就能完成安装。

站点标题和管理员账号密码在这一步设置，**密码记牢，之后登录 `/wp-admin` 要用**。

---

## 第五步：配置 SSL 证书（HTTPS）

没有 SSL 的网站，现代浏览器会直接标"不安全"，搜索引擎也会降权。Let's Encrypt 的免费证书够用，LNMP 内置了申请工具。

**前提**：域名 A 记录已经解析到 VPS 的 IP，并且已经生效。可以用 `ping 你的域名` 确认是不是指向了正确的 IP。

bash
lnmp ssl add


按照提示输入域名，选择用 Let's Encrypt 签发，大概两分钟就配好了，自动续期也是包含的。配完之后访问 `https://你的域名`，绿色小锁出现就是成功了。

---

## 第六步：WordPress 基础优化（搬瓦工上跑站必做）

### 安装缓存插件

在搬瓦工 VPS 上跑 WordPress，不装缓存插件的话，TTFB（首字节响应时间）普遍在 800ms 到 2 秒之间，开了缓存之后能压到 200-400ms，体感差异非常明显。

推荐几个选项：

- **WP Rocket**：$59/年，功能最全，配置简单，新手首选
- **LiteSpeed Cache**：免费，但需要配合 LiteSpeed 服务器（LNMP 用的是 Nginx，兼容性有限制）
- **W3 Total Cache** 或 **WP Super Cache**：免费，配置稍复杂，效果够用

对于大部分个人博客，W3 Total Cache 设置好基础规则就够了。

### 开启 BBR 加速

BBR 是 Google 开发的 TCP 拥塞控制算法，对跨境连接有明显提速效果。搬瓦工的 KVM 套餐支持开启，KiwiVM 面板里有一键安装的选项。

### 防止 `wp-admin` 被暴力破解

WordPress 后台被暴力扫描很常见。最简单的处理方式是安装 **Wordfence** 插件（免费版就够），它会自动限制登录失败次数，IP 黑名单也有。

---

## 常见问题 FAQ

**Q：搬瓦工 1GB 内存能跑几个 WordPress 站？**

一般来说，1-2 个轻量博客没问题。如果每个站流量不大（每天几百到一两千 PV），开了缓存插件之后并发消耗很低。超过两个站或者流量上来了，考虑升级到 CN2 GIA-E 的 2GB 内存方案。

**Q：用搬瓦工搭建 WordPress，选哪个机房？**

面向国内用户，优先选洛杉矶 DC6（CN2 GIA-E）或 DC9（CN2 GIA）。CN2 GIA-E 套餐可以在多个机房之间自由迁移，买完之后可以分别测试延迟再固定下来。香港机房延迟最低但价格高一截，量力而行。

**Q：搬瓦工 VPS 的 IP 被墙了怎么办？**

这是实际使用中会碰到的问题。搬瓦工支持付费更换 IP（收费大概 $8.79），CN2 GIA-E 套餐因为支持机房迁移，也可以通过换机房的方式换 IP。长期来看，如果域名已经有了用户积累，IP 被墙的影响会比较大，建议定期备份网站数据。

**Q：不会命令行可以用搬瓦工搭 WordPress 吗？**

可以，但得多花点时间。宝塔面板是一个选项——图形化界面，建站、数据库、SSL 都能在网页里操作。缺点是宝塔本身占资源，1GB 内存的机器上会比较紧张，建议至少 2GB 再装宝塔。

**Q：WordPress 搭好后，SEO 从哪里开始？**

装 Rank Math 或者 Yoast SEO，前者功能更全且免费版够用。然后去 Google Search Console 提交 sitemap，等 Google 收录。搬瓦工的 CN2 GIA 线路国内访问速度不错，这对 Core Web Vitals 分数有帮助。

---

## 总结：适合用搬瓦工搭 WordPress 的是什么人

用搬瓦工搭建 WordPress 这件事，适合有一点点折腾精神的人。不需要很深的技术背景，但要能看着教程敲命令、遇到报错会搜索。

如果是完全不想碰命令行的，那宝塔面板 + 2GB 以上内存的套餐是条路。如果已经会用 SSH 了，LNMP 一键包安装下来反而更清爽，资源占用更低，出问题也更好排查。

预算方面：KVM $49.99/年适合纯测试和练手；正儿八经要跑博客的，$169.99/年的 CN2 GIA-E 会更踏实，速度和稳定性差距还是有的。

👉 [前往搬瓦工选择最适合你的方案](https://bit.ly/BanWaGon)

30 天内不满意可以全额退，直接去官网下单就行，不用额外操作。
