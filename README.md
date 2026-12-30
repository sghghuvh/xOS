# xOS

**xOS** 是一个面向 **ARM64** 设备的 Android **GSI**（Generic System Image，通用系统镜像）。
GSI 不绑定具体机型：只要设备符合 Project Treble 规范并通过了 bootloader 解锁，就可以把这个镜像刷进 `system` 分区，覆盖厂商自带的系统。

- 最新版本：**xOS 0.2 ARM64**（`xOS-0.2-arm64.img.xz`）
- 历史版本：**xOS 0.1**（首个 ARM64 GSI 构建，`xOS-0.1-arm64.img.xz`）
- 下载地址：本仓库的 [Releases](https://github.com/sghghuvh/xOS/releases) 页面

> ⚠️ 刷机有风险。刷入 GSI 会**清空设备数据**，操作不当可能导致无法开机。请务必先备份、并确认你能自行恢复原厂系统。

---

## 一、刷机前先确认这三件事

| 检查项 | 命令 | 期望结果 |
| --- | --- | --- |
| 设备支持 Treble | `adb shell getprop ro.treble.enabled` | `true` |
| CPU 架构是 ARM64 | `adb shell getprop ro.product.cpu.abilist` | 包含 `arm64-v8a` |
| 分区类型（A/B 或 A-only） | `adb shell getprop ro.build.ab_update` | `true` 为 A/B，空为 A-only |

补充条件：

1. **bootloader 已解锁**（各厂商方式不同，常见是 `fastboot flashing unlock` 或 `fastboot oem unlock`，部分机型需在开发者选项里先打开「OEM 解锁」）。
2. 电脑上已安装 **platform-tools**（`adb` / `fastboot`），并能正常识别设备。
3. 手机电量 50% 以上，用**数据线**直连电脑（不要用 hub）。

---

## 二、刷入步骤

### 1. 下载并解压

从 Releases 页面下载对应的 `.img.xz`，然后解压出 `.img`：

```bash
# Linux / macOS
xz -dk xOS-0.2-arm64.img.xz

# Windows（PowerShell 7+）
xz -dk .\xOS-0.2-arm64.img.xz
# 或者用 7-Zip 右键解压，得到 xOS-0.2-arm64.img
```

解压后的镜像大小通常是几个 GB，确认磁盘空间足够。

### 2. 进入 bootloader

```bash
adb devices          # 先确认设备已授权连接
adb reboot bootloader
fastboot devices     # 能看到设备序列号才继续
```

### 3. 关闭 verity / verification（多数机型需要）

刷 GSI 到 `system` 分区时，原厂的 dm-verity 校验会导致无法开机。用**原厂**的 vbmeta 镜像关闭校验（如果手上没有原厂 vbmeta，可跳过这一步，失败时再回头处理）：

```bash
fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
```

### 4. 刷入 system

**A-only 设备**（`ro.build.ab_update` 为空）：

```bash
fastboot flash system xOS-0.2-arm64.img
```

**A/B 设备**（`ro.build.ab_update=true`）：需要先进 fastbootd 才能写逻辑分区。

```bash
fastboot reboot fastboot        # 屏幕会进入 fastbootd 界面
fastboot devices                # 确认仍在连接状态
fastboot flash system xOS-0.2-arm64.img
```

> A/B 设备如果只想刷到当前槽位，也可以用 `fastboot flash system_a xOS-0.2-arm64.img`（槽位名以 `fastboot getvar current-slot` 的结果为准）。

如果报错 **`Not enough space to build proposed filesystem`**（逻辑分区空间不够），先删掉用不到的动态分区再刷：

```bash
fastboot delete-logical-partition product_a
fastboot delete-logical-partition product
fastboot flash system xOS-0.2-arm64.img
```

### 5. 清空数据并重启

```bash
fastboot -w                    # 清 userdata（会丢数据，但 GSI 首次启动必须清）
fastboot reboot
```

首次开机会比平时慢（3–10 分钟），属正常现象。

---

## 三、想回到原来的系统

GSI 只是覆盖了 `system` 分区，**原厂系统镜像还在你手上就能回去**：

```bash
fastboot flash system 原厂system.img
# 或者直接用厂商的整包线刷工具 / 官方救砖包恢复
fastboot -w
fastboot reboot
```

建议在刷 xOS 之前，先用厂商工具或 `fastboot` 备份一份原厂 `system.img`。

---

## 四、常见问题

**卡在开机动画 / 无限重启**
检查顺序：设备是否 arm64 → 是否真的支持 Treble → 是否已关闭 verity/verification → 是否执行过 `fastboot -w`。四项都满足仍然起不来，多半是该机型 GSI 兼容性不足，直接刷回原厂。

**`fastboot flash system` 提示 `Partition not found`**
说明设备是 A/B 且当前不在 fastbootd。执行 `fastboot reboot fastboot` 后重试。

**`fastboot devices` 看不到设备**
换 USB 口 / 换线；Windows 下可能需要装厂商 USB 驱动；Linux 下需要配置 udev 规则（`adb` 能看到、`fastboot` 看不到，通常就是驱动或权限问题）。

**刷完没有 Google 服务**
GSI 通常不带 GApps。若要 GApps，需要另外刷入与系统版本匹配的 GApps 包，或改用带 GApps 的 GSI 变体。

**能开机但通话 / 相机 / 指纹不可用**
GSI 只带通用 HAL，部分机型的专有硬件（相机算法、指纹、VoLTE 等）依赖厂商闭源驱动，GSI 上可能不可用，这属于预期限制。

---

## 五、免责声明

本项目按「现状」提供，不附带任何担保。刷机导致的数据丢失、设备损坏、保修失效等后果由使用者自行承担。请仅在**你自己拥有、且已解锁 bootloader** 的设备上操作。
