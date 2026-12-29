# OpenONU XG-040G-MD 专用精简编译

对应仓库：`https://github.com/huominghe-dev/OpenONU`

## 文件

把下面两个文件按相同路径放进仓库根目录：

- `.github/workflows/build-xg040gmd.yml` —— 专用工作流，只编译 Nokia XG-040G-MD
- `configs/xg040gmd-slim.config` —— XG-040G-MD 精简配置

## 使用

1. 提交并推送这两个文件到 `huominghe-dev/OpenONU` 的 `main` 分支。
2. 打开 GitHub Actions，选择 **Build OpenONU XG-040G-MD only (Slim, Linux 7.4 .itb)**，点击 **Run workflow**。
3. 构建完成后会自动创建 Release（tag 形如 `xg040gmd-slim-vYYYYMMDD-rN`），Artifact 和 Release 中会包含 4 个 `.itb`：
   - `*-nokia_xg-040g-md-ubi-squashfs-sysupgrade.itb`：**普通未改机 XG-040G-MD 刷这个**
   - `*-nokia_xg-040g-md-ubi-initramfs-recovery.itb`：普通版 recovery
   - `*-nokia_xg-040g-md-ubi-usb-sfp-squashfs-sysupgrade.itb`：仅硬件改机 USB-SFP 版（lan5 2.5G）
   - `*-nokia_xg-040g-md-ubi-usb-sfp-initramfs-recovery.itb`：USB-SFP 版 recovery

## 配置范围

- 平台：`airoha/an7581`，Nokia XG-040G-MD（`nokia_xg-040g-md-ubi` + `nokia_xg-040g-md-ubi-usb-sfp`）
- 内核：Linux 7.4（`KERNEL_PATCHVER:=7.4`）
- 保留：Airoha AN7581 PON/NPU/L2B/PPE 硬件卸载、`luci-app-airoha-npu`、PON 诊断、IPTV 组播代理、FullCone NAT + 硬件 flowtable、TCP BBR + CAKE SQM、zram-swap、OpenONU 主题、USB 3.0 核心
- 精简去掉：其他 Airoha 机型、DAE 透明代理栈（含 Debug/BTF、geo 数据、TPROXY/NFQUEUE/XDP/veth/TUN 相关 kmod）、honk、tailscale、WireGuard、USB 存储/文件系统/Samba 4 NAS、调试工具（iperf3/tcpdump-mini/htop/nano/i2c-tools/curl；`airoha-pon-debug` 依赖的完整版 `tcpdump` 仍会保留）
- 构建前会做三处补丁式调整，避免上游默认值破坏精简目标：
  - 从 `an7581.mk` 的 `DEVICE_PACKAGES` 移除 `$(AIROHA_USB_STORAGE_PACKAGES)`，否则 per-device rootfs 会把 `block-mount`、`kmod-usb-storage`、`kmod-usb-storage-uas`、`kmod-fs-{ext4,vfat,exfat}` 自动选成 `=m` 参与编译（`CONFIG_TARGET_DEVICE_PACKAGES_...` 的负包名只能影响打包，不能阻止它们被编译）
  - 删除 `target/linux/airoha/an7581/config-7.4` 中的 `CONFIG_DEBUG_INFO=y`，否则目标配置文件会覆盖 `# CONFIG_KERNEL_DEBUG_INFO is not set`；`CONFIG_KERNEL_DEBUG_FS=y` 保留供 `luci-app-airoha-npu` 读取 PPE 表
  - 删除 `an7581.mk` 的 U-Boot `ARTIFACT/ARTIFACTS` 行并禁用 u-boot/TFA 包，只产出 `.itb`
- 构建前脚本会硬断言上述精简项；如果上游后续改动导致结构变化，会直接在配置阶段报出具体缺失/多出的 CONFIG
