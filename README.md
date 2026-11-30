# Cudy TR3600 v1 OpenWrt 固件

## 版本

- 基底：OpenWrt **25.12**（Linux 6.12）
- 设备支持：PR #24596，**固定提交** `046aec0d`，不受上游分支漂移影响
- 修复补丁：hyqhyq3 的真机修复（LED 颜色、风扇 PWM 与温控档位、WiFi MAC 布局）
- 官方尚未支持该设备，`openwrt-25.12` 与 snapshot 均无 `cudy_tr3600-v1` 目标

## 仓库结构

```
config.seed                  # 全部包选择，构建时直接当 .config
uci-defaults/                # 首启脚本，逐个文件对应一件事
files/                       # 其他文件覆盖（init.d、apk 源与公钥）
packages/                    # 本地第三方插件源码
.github/workflows/           # 构建流水线
```

## 应用

| 应用 | 说明 |
|---|---|
| PPPoE | 拨号（账号密码留空，刷机后在 LuCI 填） |
| USB 热点 | `luci-app-usb-tethering`，选手机网卡一键配置 DHCP 接口与防火墙，默认关闭 |
| 硬件管家 | `luci-app-tr3600-manager`，灯光开关、风扇档位、散热保护 |
| Tailscale | 组网 / 子网路由 / 出口节点 |
| OpenVPN | 客户端与服务端 |
| USB 存储 | ext4 / exfat / ntfs3 + 挂载管理 |
| 终端与工具 | ttyd、htop、nano |
| 流量统计 | nlbwmon，按主机统计上传/下载（数据库在 `/etc/nlbwmon`，限 3000 条 / 4 代、压缩） |
| 主题 | Vantage |
| Nikki | 仅预置软件源，未预装 |

## 默认配置

首次启动自动写入（保留配置升级不覆盖）：

- WAN：PPPoE 双栈，MTU 1492
- LAN：192.168.10.1/24，DHCP 100-250
- IPv6：relay 模式，LAN 沿用上游前缀
- NTP 服务器用 IP（223.5.5.5 / 119.29.29.29），不依赖 DNS
- LuCI 登录会话 7 天
- U-Boot 环境指向 UBI 卷 `u-boot-env`
- 软件源：腾讯云镜像 `releases/25.12.6`
- 无 RTC：启动时恢复上次关机时间或构建时间

- 无线：只开 5G AP，SSID `openwrt`，**无密码**，`country=CN`（2.4G 保持关闭）
- 流量统计：nlbwmon 数据库放 `/etc/nlbwmon`

USB 共享不预配置：刷机后到 LuCI「网络 → USB 热点」选手机网卡启用。Tailscale、OpenVPN、Nikki 只装包，不做任何配置。

## 刷机

```sh
# 1. 原厂后台 192.168.10.1（默认密码 admin），上传 Cudy 中间固件
#    （Develop_files_for_TR3600.zip 内的 sysupgrade 镜像）
#    刷完变成 OpenWrt 样式的中转系统，地址 192.168.1.1

# 2. 上传固件
scp -O openwrt-mediatek-filogic-cudy_tr3600-v1-squashfs-sysupgrade.bin \
  root@192.168.1.1:/tmp/fw.bin

# 3. 首次刷入，不保留原厂配置
ssh root@192.168.1.1 'sysupgrade -n -v /tmp/fw.bin'
```

保留配置升级（只换系统与包）：

```sh
# 192.168.10.1 是本固件的默认 LAN 地址
scp -O openwrt-mediatek-filogic-cudy_tr3600-v1-squashfs-sysupgrade.bin \
  root@192.168.10.1:/tmp/fw.bin

ssh root@192.168.10.1 'sysupgrade -v /tmp/fw.bin'
```

## 救砖

按代价从低到高试，前一步不通再走下一步。

### 1. 还能进系统：failsafe

```sh
# 断电，按住 reset 上电，等 LED 快闪进入 failsafe
# 电脑静态 IP 192.168.1.2/24，网线接 LAN 口，浏览器打开 http://192.168.1.1
ssh root@192.168.1.1 'firstboot -y && reboot'   # 清掉配置重启
```

### 2. 刷回 Cudy 官方固件（不需要串口）

```sh
# Cudy 下载页取 m_upgrade_TR3600-R126-*.zip，解出的镜像改名 recovery.bin
sudo cp m_upgrade_TR3600-R126-*.bin /srv/tftp/recovery.bin

# 电脑静态 IP 192.168.1.88/24，网线接 LAN 口，起 TFTP 服务
sudo systemctl start tftpd-hpa

# 断电，按住 reset 上电；U-Boot 会自己从 192.168.1.88 拉 recovery.bin
# 看 TFTP 日志出现下载记录即开始，等它刷完重启
```

回到原厂后再按上面「刷机」一节重来。

## 刷机后

```sh
# 填 PPPoE 账号（等效 LuCI → 网络 → 接口 → WAN）
uci set network.wan.username='宽带账号'
uci set network.wan.password='宽带密码'
uci commit network && /etc/init.d/network reload

# 启用 Vantage 主题（等效 LuCI → 系统 → 语言和界面）
uci set luci.main.mediaurlbase='/luci-static/vantage'
uci commit luci

# USB 共享：LuCI → 网络 → USB 热点，选手机网卡后启用

# 装 Nikki（需先联网）
apk update
apk add nikki luci-app-nikki luci-i18n-nikki-zh-cn

# 确认 U-Boot 环境可读，别急着 fw_setenv
fw_printenv | head

# 确认时间恢复脚本已注册（应出现 S01lasttime / K89lasttime）
ls /etc/rc.d/ | grep lasttime

# 确认软件源可用
head -3 /etc/apk/repositories.d/distfeeds.list
apk update
```

## 构建

```sh
# 手动触发（需 gh 已登录）
gh workflow run build-tr3600-v1.yml

# 看最近几次运行
gh run list --workflow=build-tr3600-v1.yml --limit 5

# 下载产物
gh run download <run-number> --name openwrt-tr3600-v1-<run-number>
```

或在仓库 Actions 页面点 `Build OpenWrt for Cudy TR3600 v1` → Run workflow。

构建成功后会自动创建 Release `build-<运行编号>`，附件包含 sysupgrade、initramfs、包清单和校验和，正文写入构建来源。

## 已知事项

- 仅支持 TR3600 v1（MT7987B + MT7990AN）
- 软件源版本固定为 25.12.6，上游发新版需改 `config.seed` 里的 `CONFIG_VERSION_REPO`；kmod 类包与本固件内核 ABI 不一致时装不上属正常
- 断电重启会回落到构建时间（NTP 起来后自动校正）
- 硬件管家的风扇档位走内核 cooling device，与 DTS 温控共用同一个接口，手动设置会被温度阈值再次覆盖
- 默认 WiFi 是开放网络（无密码），确认能用后立刻在 LuCI 里加密码或关闭无线
- 默认国家码 `CN`，在其他地区要改（`uci set wireless.radioX.country=XX`），否则当地允许的信道与 5G 高段可能起不来
- 256MB NAND 双镜像，单槽可用约 100-110MB
