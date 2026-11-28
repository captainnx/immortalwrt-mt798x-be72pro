# BE72PRO WEXT 固件

用于锐捷 BE72PRO U-Boot Mod，RTL837x GSW，`ubi-232.5`。系统基于 ImmortalWrt 25.12-SNAPSHOT、Linux 6.12.116。默认开启 2.4 GHz 和 5 GHz，两个频段都不设密码。

## 源码版本

- BE72PRO 移植底包提交为 `5dae849eea`，上游 `25.12-dev-wifi7` 提交为 `dca94685cd73309b9902b1976aab4b2deccf86eb`。
- 旧 MTWiFi 驱动来自锐捷 `mt798x-mt799x-mtwifi_be72pro_be68u` 分支，固定为 `401e2ba1682314e48aabaa1af28d0e161aa58554`。构建时会下载该提交的源代码归档并校验 SHA-256。
- `feeds.lock` 固定 OpenWrt 软件包及 LuCI 的 feeds 提交。目标构建配置位于 `defconfig/low-mem-512m/mt7988-mt7992-be72pro-gsw-wext.config`。

## 编译

在 ARM64 Ubuntu 的 OpenWrt 构建环境中，从仓库根目录执行：

```sh
bash scripts/be72pro-wext/build.sh
```

需要常规 OpenWrt 构建工具，并安装 `python3`、`rsync`、`patch`、`curl` 和 `squashfs-tools`。脚本会按锁定版本准备 feeds，构建带 WEXT 的底包，用同一套内核和工具链编译六个旧版 MTWiFi 模块，再生成最终升级包。可用 `JOBS` 调整 OpenWrt 编译并行度。若已有锁定提交的锐捷源码，可通过 `BE72PRO_VENDOR_TREE` 指定目录。

最终升级包位于 `bin/targets/mediatek/filogic/be72pro-wext/`。该目录中的 `*-wext-wifi-on-sysupgrade.bin` 使用旧版锐捷驱动和 PCI 模式，WARP/WED 关闭。

## GitHub Actions 在线编译

在 GitHub 仓库打开 Actions，选择 **Build BE72PRO firmware**，点击 **Run workflow**。手动运行会编译 `be72pro-25.12-wifi7` 分支，使用 ARM64 GitHub 托管 runner 和原有 WEXT 编译脚本。

编译成功后，在该次运行的 **Artifacts** 下载 `BE72PRO-WEXT-<运行编号>-<尝试次数>`。压缩包里有 `*-sysupgrade.bin` 和 `SHA256SUMS`，保留 14 天。编译失败时也可以在该次运行下载编译日志。

GitHub 需要在默认分支 `25.12` 中有同一路径的工作流文件，才能显示手动运行入口。推送 `be72pro-25.12-wifi7` 分支上的工作流文件改动也会触发一次编译。

## 主要改动

- `target/linux/mediatek/` 下包含 WEXT 配置、SPI NAND 的 WP/HOLD 复用、Wi-Fi 复位极性和 ramoops 设备树修改。
- `package/network/utils/iwinfo/` 下包含锐捷 `mtk` 后端及 6.12 WEXT 数据结构适配。`package/system/rpcd/` 下的补丁增加 `mtk` 的无线设备查询。
- `legacy-root/`、`firmware-map.json` 和 `ruijie-legacy-mtwifi.*` 记录了最终镜像中使用的 DAT、加载参数、厂商射频固件和 netifd 适配。

此前交付的升级包 SHA-256 为 `34f40ca0e63ca29401af8d9b1f3e4687230b1485d8be3840af3be5b00f730470`。重新构建会生成对应的 `SHA256SUMS`。

## 端口 2 自动切换

新安装的 WEXT 固件默认启用端口 2 自动识别。首次启动会将 `switch0` 的物理端口 2 单独放在 VLAN 3（`eth2.3`），由 DHCP 探测 WAN。端口 2 的 WAN 默认 metric 为 `100`，使用原主 WAN 的 DNS。LAN 自动识别信任有效 DHCP 租约记录里的 MAC 或手工登记的 MAC。首次接入且身份未知的设备保持隔离。

保留配置升级时，已有的端口 2 模式会沿用。若保留了自定义 VLAN 3 或绑定 `eth2.3` 的接口，首次启动脚本会让该配置优先。手工配置时，从其他 LAN 口管理路由器，先在「网络 → 交换机」将物理端口 2 单独放入 VLAN 3，端口 2 为 untagged，CPU 端口 0 为 tagged，并从其他 VLAN 移除端口 2。

在 `/etc/config/network` 中添加以下逻辑接口。探测接口只在自动模式使用。

```uci
config interface 'port2_probe'
	option device 'eth2.3'
	option proto 'none'
	option auto '0'

config interface 'port2_wan'
	option device 'eth2.3'
	option proto 'dhcp'
	option auto '0'
	option metric '100'
	option peerdns '0'
```

将 `port2_wan` 加入现有的 `wan` 防火墙区域。保持探测接口独立，`eth2.3` 无需预先加入 `br-lan`。若上联需要 PPPoE，把 `port2_wan` 改为 `pppoe` 并填写拨号凭据。路由 metric 越低越优先，需要以原 WAN 的实际 metric 决定端口 2 的优先级。支持静态地址的固定 WAN 模式。

在 `/etc/config/be72pro_port2` 中把 `mode` 设为 `auto`、`wan` 或 `lan`。自动模式优先用所配置的 WAN 协议做探测。DHCP 需要拿到租约，PPPoE 需要收到 PADO。加一条或多条 `list lan_mac '客户端的实际 MAC 地址'`，服务在未检测到 WAN 时只接受已登记 MAC 或已有有效 DHCP 租约的入站帧作为 LAN 依据。将 `trust_dhcp_leases` 设为 `0` 可只信任手工登记的 MAC。识别不出来时保持隔离并重试。有 MAC 克隆或下游交换机的场景应使用固定角色。

应用网络配置后运行：

```sh
/etc/init.d/be72pro-port2 enable
/etc/init.d/be72pro-port2 restart
logread -e be72pro-port2
cat /var/run/be72pro-port2.state
```

状态为 `isolated`、`wan` 或 `lan`。修改 VLAN、LAN 桥或端口 2 的接口配置前先停止该服务，应用配置后再启动。拔线后服务撤销已有角色，再连接时重新识别。
