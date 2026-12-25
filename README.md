# Cudy TR3600 v1 OpenWrt 固件

## 版本

- 基底：OpenWrt 正式发布 tag `v25.12.x`（构建时取软件源对应的最新 25.12.x，Linux 6.12）
- 设备支持：PR #24596，固定提交 `046aec0d`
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
| PPPoE | 拨号（默认 DHCP 直连，需 PPPoE 在 LuCI 改协议） |
| USB 热点 | `luci-app-usb-tethering`，选手机网卡一键配置 DHCP 接口与防火墙，默认关闭 |
| 硬件管家 | `luci-app-tr3600-manager`，灯光开关、风扇档位、散热保护 |
| USB 存储 | ext4 / exfat / ntfs3 + 挂载管理 |
| 终端与工具 | ttyd、htop、nano |
| 网络调试 | tcpdump、nmap-full（含 NSE 脚本）、avahi-browse/avahi-resolve（含 daemon） |
| 流量统计 | nlbwmon，按主机统计上传/下载（数据库在 `/etc/nlbwmon`，限 3000 条 / 4 代、压缩） |
| 主题 | Vantage（默认）、MaoFan（可切换，含家庭网络仪表盘） |

## 默认配置

首次启动自动写入（保留配置升级不覆盖）：

- WAN：DHCP 双栈直连（`device eth0`）；要 PPPoE 自行在 LuCI 改
- LAN：192.168.10.1/24，DHCP 100-250
- IPv6：relay 模式，LAN 沿用上游前缀
- 时区 Asia/Shanghai
- NTP 服务器 ntp.aliyun.com / ntp.tencent.com / cn.pool.ntp.org（域名解析，WAN DNS 就绪后才同步）
- LuCI 登录会话 7 天
- 软件源：腾讯云镜像
- 无 RTC：启动时恢复上次关机时间或构建时间

- 无线：只开 5G AP，SSID `OpenWrt-5G`，**无密码**，`country=CN`（2.4G 保持关闭）
- 流量统计：nlbwmon 数据库放 `/etc/nlbwmon`

USB 共享不预配置：刷机后到 LuCI「网络 → USB 热点」选手机网卡启用。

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

## 已知事项

- 仅支持 TR3600 v1（MT7987B + MT7990AN）
- kmod 类包与本固件内核 ABI 不一致时装不上属正常
- 断电重启会回落到构建时间（拿到 WAN DNS 后 NTP 自动校正）
- 硬件管家的风扇档位走内核 cooling device，与 DTS 温控共用同一个接口，手动设置会被温度阈值再次覆盖
- 默认 WiFi 是开放网络（无密码），确认能用后立刻在 LuCI 里加密码或关闭无线
- 默认国家码 `CN`，在其他地区要改（`uci set wireless.radioX.country=XX`），否则当地允许的信道与 5G 高段可能起不来
- 256MB NAND 双镜像，单槽可用约 100-110MB
- MaoFan 的 `luci-app-maofan` 会覆盖 LuCI 首页为它的概览页；默认主题仍是 Vantage，需到 LuCI 里切换；其采集进程每 3 秒采样一次（`/etc/config/maofan` 的 `interval` 可调大）
