# G-CPE · 5G CPE 手机管家

## 下载

- [G-CPE v2.6 APK](https://github.com/rothdren-lion/G-CPE/releases/download/v2.6/netmaster.apk)

把一台 Android 手机变成 **5G CPE** 的 App：CPE 蜂窝信息、精确流量统计、短信收发与 Webhook、Wi-Fi 热点频段切换、Magisk 插件（AdGuard Home / Xray / EasyTier）、远程 WebUI，中英双语。

- **G-CPE** 统一安装包 `netmaster.apk` 使用包名 `com.godsun.netmaster`。首次运行在后台检测 Root，未授权时只显示基础功能。授权后开放控制、插件、WebUI 等功能，具体能力取决于设备。Magisk 模块可选。
- `minSdk 26`，适配 Android 8.0+
- 默认 WebUI 密码：`abc123`

## 功能

- **CPE**：运营商、5G NR SA / 4G LTE、频段、ARFCN、信道、PCI/TAC、信号、延迟、蜂窝 IP、蜂窝/公网 IPv6
- **流量**：实时速度、已用流量、时/日/月统计、配额与 80% / 100% 提醒
- **系统信息**：机型、版本、运行时间、电量、温度、SoC、内存、存储、CPU
- **短信 / 通话**：收件箱、已发送、未读、发送、回复、标记已读、通话记录
- **Webhook**：收到短信推送 `sms_received` JSON
- **Wi-Fi** 在「控制」里单独开关热点、选择 2.4 GHz 或 5 GHz、指定信道。5 GHz 优先使用 CH 149，名称和密码保持不变。开机时由前台服务恢复已开启的热点。要持续关闭，请用 App 或 WebUI 的热点开关。
- **蜂窝选频** 在「总览」里点「蜂窝锁频」，查看当前数据卡支持的 5G SA 和 4G LTE 频段。当前位置可见的频段单独标出。锁频可能影响通话和联网，优先选可见频段。未确认数据注册时会尝试回退。选「恢复自动选择」可以撤销，重启也会清除临时限制。仅适配已验证查询能力的 Redmi K30 5G（picasso），需要 Root 授权。
- **插件**：AdGuard Home、Xray、EasyTier（Magisk 模块配置管理）
- **远程控制**：WebUI、屏幕开/关、JSON API
- 中文 / English

## 本月流量校准

打开「流量 → 校准本月流量」，选择用量来源。每次都会先显示预览，确认后才生效。

- **读取手机本月移动流量** 从 Android 获取本月 1 日至今所有 SIM 卡的移动数据统计。普通安装可能需要在系统设置授予使用情况访问权限。统计可能延迟，也可能包含免流数据。
- **粘贴运营商短信** 按运营商说明在「编辑查流量短信」填写服务号码和指令，通过系统短信应用自行发送。将最新回复粘贴到校准页面，选择本月通用流量的已用或剩余值。短信仅在本地解析，不写入校准记录。识别不出时可以手动输入。
- **手动输入** 支持已用和剩余两种口径，默认单位 GB，1 GB 等于 1024 MB。用剩余流量换算时先设置与短信口径相同的月套餐。短信滞后、结转、定向流量和多卡共享可能造成偏差。

WebUI「流量与套餐 → 本月流量校准」也可以直接填入本月已用流量或撤销校准。

校准值按当前用量处理。App 在此基础上继续累计，WebUI、套餐提醒和已开启的超额断网也使用该数值。每日、分时与上行下行记录保留实测值。可在同一菜单撤销本月校准。每月 1 日使用新月份的统计，校准不会沿用。

## USB 共享与 OpenWrt 上行

「控制 → 网络输出方式」提供三种模式：仅 WiFi 热点、仅 USB 共享、两者同时。USB 共享通过 `svc usb setFunctions rndis` 启停 RNDIS 网卡，界面显示接口、地址以及是否检测到 USB 主机。选择会保存，开机后由前台服务恢复。

手机接 OpenWrt 时：OpenWrt 安装 `kmod-usb-net-rndis`（NCM 网卡用 `kmod-usb-net-cdc-ncm`），把新出现的 `usb0` 设为 WAN、协议 DHCP，放入 wan 防火墙区域。手机会给路由分配 192.168.x.x 地址，路由默认网关为手机 RNDIS 地址。此时热点可以关闭，只保留 USB 上行。

流量仍由手机统计：USB 下游的流量走移动数据接口，计入 TrafficStats 移动计数与套餐/校准。热点与 USB 切换会短暂中断下游连接，手机端流量记录不会重置。

## SIM 卡、能力检测与机卡绑定

「控制 → SIM 卡与设备绑定」列出当前插入的 SIM（卡槽、运营商、掩码 ICCID、数据卡）。「设置 → 设备能力检测」显示本机实际能力：Root、SIM 槽位、5G、Wi-Fi 6、USB 主机、使用情况访问、热点控制、基带锁频、WebUI/插件。未满足条件的功能只显示原因，不会出现点不动的入口。

绑定把 SIM 的 ICCID 哈希与设备 IMEI 写入本机配置，界面和配置文件里只保留掩码。换卡、换槽或换机后，前台服务会在约一分钟内检查并提醒一次（通知 + 提醒记录）。

这里只能发现本机上的变化，**不能代替运营商侧的机卡绑定**。物联卡或指定设备卡是否锁 IMEI/IMSI，需要运营商开通或查询；运营商拒绝时，本机无法绕过。运营商侧机卡绑定请用运营商 App、客服或短信指令办理。

## 多卡用量、切卡与断网恢复

每张 SIM 显示本月用量、独立套餐（未设置时使用全局套餐）和百分比。移动流量计数是整机口径，因此每个增量归属到当前数据卡。单卡承载数据时准确；两张卡同时有活动流量时会有偏差，界面按此说明展示。

- **设为数据卡**：调用系统接口切换默认数据卡，等待确认后才提示成功。失败会给出原因，不会谎报。
- **断网或流量用尽自动切卡**（默认关）：需要另一张可用 SIM；5 分钟内最多一次，每天最多 6 次；当前卡用量达到套餐 98% 或断网超过 60 秒时触发。
- **持续断网自动恢复**（默认关）：每 60 秒用 ping 检查互联网；连续 3 次失败且断网超过 2 分钟时重启移动数据，10 分钟内最多一次，并记录提醒。

两个自动开关默认关闭，因为频繁切卡或重启数据会打断热点与 EasyTier。开启前请确认备用卡可用。双 WAN 负载均衡、热点设备限速、找信号模式仍未实现。能力检测按机型真实返回值显示，不支持的项不做假入口。

## Shizuku（无 Root 手机）

同一个 APK 支持三种授权：Magisk Root、Shizuku、未授权。安装并启动 Shizuku 后，打开「设置 → 授权方式 → 请求 Shizuku 授权」，在 Shizuku 弹窗中允许即可。未安装 Shizuku 时按钮不显示。

Shizuku 提供 ADB shell 权限，可用范围：

- 读取手机信息、信号与网络状态
- 移动数据 / Wi-Fi / 飞行模式开关
- 持续断网自动恢复
- WebUI 网页控制台
- 通过 Shizuku 授予「使用情况访问」，用于系统流量校准
- 短信与通话记录仍由 Android 运行时权限控制

仍需 Root、Shizuku 下不可用：热点信道/频段切换、基带锁频、Magisk 插件（AdGuard / Xray / EasyTier 配置）、SIM 自动切卡。这些入口在 Shizuku 模式下会隐藏或提示原因，不会假报成功。

## 权限

未授权时可以使用网速、流量统计、套餐提醒和基础设备信息。没有 `su` 或拒绝授权后，本次进程不会自动反复请求。在「设置」点「重新检测 Root 授权」即可重试。授权期间前台服务约每分钟复查一次，失去权限后会关闭 WebUI，界面回到基础模式。短信和通话记录权限由 Android 单独管理。

原「网络管家」用户可以覆盖安装。旧「网速流量」的包名为 `com.godsun.netspeed`，数据独立。

## 构建

需要 JDK、Android build-tools、Android platform（路径见 `build.ps1` 顶部）：

```powershell
.\build.ps1
.\install.ps1 -Serial <设备序列号>
```

旧命令中的 `-Root` 参数仍可使用，输出同一安装包。构建会从 `tools/WifiBandCli.java` 生成热点助手。`assets/nm-radio` 是随工程提供的 arm64 可执行文件，修改 `tools/radio.c` 后用 Zig 0.13 重新编译。

Build also needs `libs/shizuku-api.jar` and `libs/shizuku-provider.jar` (Shizuku 12.2.0 API and Provider).

```powershell
zig cc -target aarch64-linux-musl -static -Os -s tools/radio.c -o assets/nm-radio
.\tests\run.ps1
.\build.ps1 -Root -Review
```

`-Review` 输出在 `build/review`。如果之前安装过本项目的 EasyTier 热点守护脚本，请使用工程根目录下只维护网络转发的 `hotspot_watchdog.sh`，否则旧脚本会强制重开 2.4 GHz 热点。

Magisk 模块：把 `netmaster.apk` 放到 `magisk/netmaster/system/priv-app/NetMaster/NetMaster.apk`，再打包为 zip。

## 目录

```text
src/        Java 源码
assets/     WebUI / 语言包 / 插件配置种子 / 频段 helper dex
magisk/     Magisk 模块文件（module.prop、service.sh、权限白名单）
tools/      WifiBandCli.java（频段切换 helper 源码）
docs/       博客文章
```

> 二进制未入库：`assets/xray/xray`、`assets/xray/geoip.dat`、`assets/xray/geosite.dat`、`assets/adguard/AdGuardHome`、`assets/adguard/AdGuardHome.yaml`。构建前请自行放入（Xray 与 AdGuard Home 可从各自官方 release 获取；`AdGuardHome.yaml` 请使用自己的配置，不要提交管理员密码哈希）。

## 安全

- `abc123` 只是默认密码，部署后请立即修改
- WebUI 默认是明文 HTTP；公网访问请用 **TLS + 强密码 + VPN / IP allowlist**
- Webhook 会发送完整短信正文，只配置可信地址

## 免责声明

仅供个人设备、学习与研究使用。
