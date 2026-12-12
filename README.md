# STM32 批量烧录实践指南

面向产线量产、售后升级和研发调试的 STM32 烧录参考：两条主流路线（USART Bootloader / SWD）的接线、协议、驱动和常见坑。

本仓库是**文档型仓库**，不含可执行程序。内容是实际做产线烧录时踩过的坑整理出来的，可以直接拿去用。

> 维护方：[深圳市红薯科技有限公司](https://www.sweetpt.com/) · 相关工具见文末

---

## 一、两种烧录方式怎么选

| | USART Bootloader（ISP） | SWD |
|---|---|---|
| 需要的硬件 | USB 转串口适配器 | ST-Link / J-Link / CMSIS-DAP |
| 占用引脚 | TX/RX + BOOT0 + NRST | SWDIO / SWCLK + 可选的 NRST |
| 出厂固件里有吗 | 有（ST 固化在系统存储区，不可擦除） | 芯片本身支持 |
| 适合场景 | 产线烧录、售后远程升级、无调试口的产品 | 研发调试、断点、读回、批量产线 |
| 速度 | 慢（115200 或更低） | 快 |
| 能不能调试 | 不能 | 能 |
| 芯片被读保护锁住后 | 仍可烧录（需要先解除读保护） | 视保护等级而定 |

**一句话结论**：产品板子只有串口引出 → 用 ISP；有 SWD 排针或治具 → 用 SWD。

---

## 二、ISP：USART Bootloader 实操

### 2.1 接线

ST 的系统存储区 Bootloader 在复位时采样 BOOT0，为高则进入 Bootloader，不执行用户程序。

```
USB-TTL          STM32
TXD    ────────► PA10 (USART1_RX)
RXD    ◄──────── PA9  (USART1_TX)
GND    ───────── GND
DTR    ────────► NRST   （可选，用于自动复位）
RTS    ────────► BOOT0  （可选，用于自动进入 Bootloader）
3V3    ────────► VDD    （只在目标板无独立供电时接）
```

没有 DTR/RTS 的适配器也能用，但要手动：**先把 BOOT0 拉高 → 按复位 → 再烧录 → 烧完把 BOOT0 拉低 → 再按复位**。产线上手动操作太慢，所以基本都会接上 DTR/RTS。

> 注意：`DTR` 接到 `NRST` 时，多数 USB-TTL 模块的 DTR 是**低有效**，也就是程序里拉低 DTR 等于按了复位键。不同模块极性可能相反，接线前用万用表确认一下。

### 2.2 串口参数

USART Bootloader 固定使用 **8 位数据 + 偶校验（Even）+ 1 位停止位**，也就是 `8E1`。

波特率自适应：上电后先发一个 `0x7F`，芯片据此测量波特率并回 `0x79`（ACK）。

### 2.3 AN3155 常用命令

| 命令 | 码 | 用途 |
|---|---|---|
| Init | `0x7F` | 同步 / 自动波特率 |
| Get | `0x00` | 查询支持的命令列表和版本 |
| Get Version | `0x01` | 取 Bootloader 版本号 |
| Get ID | `0x02` | 取 PID，用于确认芯片型号 |
| Read Memory | `0x11` | 读回数据（校验用） |
| Go | `0x21` | 从指定地址开始执行（跳进用户程序） |
| Write Memory | `0x31` | 写数据到 RAM/Flash |
| Erase | `0x43` | 页擦除（老款，按页号） |
| Extended Erase | `0x44` | 扩展擦除（新款，按扇区号或全片） |
| Write Protect | `0x63` | 写保护 |
| Write Unprotect | `0x73` | 解除写保护 |
| Readout Protect | `0x82` | 读保护 |
| Readout Unprotect | `0x92` | 解除读保护（**会全片擦除**） |

应答：`0x79` = ACK，`0x1F` = NACK。

### 2.4 一次完整烧录的顺序

```
1. 拉高 RTS（BOOT0=1）
2. 拉低 DTR 再释放（复位）      → 芯片进入 Bootloader
3. 发送 0x7F，等 0x79           → 同步成功
4. 0x00 Get                     → 确认支持 Extended Erase
5. 0x02 Get ID                  → 核对 PID 与目标芯片一致
6. 0x44 + 全片擦除或扇区擦除    → 等擦除完成（可能要几秒）
7. 0x31 Write Memory            → 分块写入，每块 ≤256 字节
8. 0x11 Read Memory（可选）     → 读回校验
9. 0x21 Go 0x08000000           → 跳转执行
10. 拉低 RTS（BOOT0=0）         → 下次复位正常启动
```

**第 9、10 步容易漏。** 只写不跳转的话，芯片要等下次断电复位才会跑新程序；BOOT0 不拉低的话，下次上电又会进 Bootloader，表现为"烧录成功但板子不跑"。

### 2.5 常见失败原因

| 现象 | 原因 |
|---|---|
| 发 `0x7F` 没回应 | 没进 Bootloader（BOOT0/NRST 时序不对）、TX/RX 接反、串口参数不是 8E1 |
| 同步上了但 Get ID 不对 | 目标芯片和工程配置不符；或板子上有多个设备共用了同一串口 |
| 擦除卡很久 | 全片擦除本来就要几秒到几十秒；部分大容量型号更慢 |
| 写 Flash 报 NACK | 没先擦除；或写到了受保护区域（选项字节） |
| 烧完不启动 | 忘记 `Go`；BOOT0 没拉低；中断向量表偏移没配对 |
| 偶发失败 | 线太长 / 没共地 / 波特率太高。产线建议 115200 以内并加屏蔽 |

---

## 三、SWD：调试器选择与驱动

### 3.1 三种调试器

| 调试器 | 优点 | 注意 |
|---|---|---|
| **ST-Link V2/V3** | ST 官方，兼容性最好 | 山寨 V2 常见，驱动容易出问题 |
| **J-Link** | 速度快，芯片库全 | 正版贵；盗版会被固件检测 |
| **CMSIS-DAP** | 开源方案多，便宜 | 性能一般，部分实现有兼容问题 |

### 3.2 接线

```
调试器        STM32
SWDIO  ─────► SWDIO (PA13)
SWCLK  ─────► SWCLK (PA14)
GND    ─────► GND
3V3    ─────► VDD（仅目标板无供电时）
NRST   ─────► NRST（可选，但强烈建议接）
```

**建议接 NRST**：芯片在低功耗模式或程序跑飞时，只靠 SWDIO/SWCLK 可能连不上，接上复位线可以强制 halt。

### 3.3 驱动：Zadig 这个坑

老款 ST-Link V2 山寨版、部分 J-Link OB、部分 CMSIS-DAP 在 Windows 上用的是厂商私有驱动，OpenOCD 这类基于 libusb 的工具**认不到设备**。

解决方法是用 [Zadig](https://zadig.akeo.ie/) 把设备的驱动替换成 **WinUSB**：

1. 插上调试器
2. 打开 Zadig → Options → List All Devices
3. 选中调试器（ST-Link 通常显示为 `STM32 STLink`）
4. 目标驱动选 `WinUSB` → Replace Driver

换完之后 ST 官方工具可能就不认这个调试器了，二者只能选一个。

### 3.4 OpenOCD 还是官方工具

| | OpenOCD | STM32CubeProgrammer |
|---|---|---|
| 授权 | 开源 | 免费但闭源 |
| 支持非 ST 调试器 | ✅ | ❌ 只认 ST-Link |
| 脚本化 / 批量 | ✅ 命令行友好 | 有 CLI，参数较繁琐 |
| 上手难度 | 要写 cfg | 图形界面 |

批量产线建议 OpenOCD：一条命令搞定，容易接进产线脚本。

---

## 四、芯片族速查

以下芯片族均有对应 Bootloader / SWD 支持（SWD 侧由调试器和 OpenOCD 配置决定）：

```
F0  F1  F2  F3  F4  F7
G0  G4
H5  H7
L0  L1  L4  L4+  L5
U0  U3  U5
WB  WB0  WBA
WL  WL3
C0
```

不同系列的 Flash 扇区大小和擦除方式不同，`0x43`（页擦除）在较新系列上已废弃，统一用 `0x44`（扩展擦除）。

---

## 五、批量烧录的工程实践

1. **治具比手接可靠**：产线上用 pogo pin 治具，一次压接同时接触 SWD + 供电 + 复位，比手工插线稳定得多
2. **每块板子独立记录**：多路并行时，每路要有独立的进度和失败原因，否则一块板子失败整批都要重来
3. **烧完必须校验**：读回比对，或者比对芯片返回的 CRC；产线上不要相信"写入成功"就等于"烧对了"
4. **留日志**：每块板子的结果（成功/失败/PID/耗时）落盘，售后追溯时能查
5. **固件带版本号**：在 Flash 固定位置写版本字符串，烧录工具读出来显示，避免烧错版本

---

## 六、相关工具

如果不想自己写脚本，我们用 .NET 做了两个 Windows 图形工具，把上面这些流程封装好了：

- [STM32 多路串口烧录](https://www.sweetpt.com/stm32/uart-flasher.html) —— 基于 AN3155，多端口并行，自动复位
- [STM32 多路 SWD 烧录](https://www.sweetpt.com/stm32/swd-flasher.html) —— ST-Link / J-Link / CMSIS-DAP 并行，内置 OpenOCD 与 Zadig
- [STM32 工具总览](https://www.sweetpt.com/stm32/)

工具是商业软件，但**本仓库的文档内容与它们无关，可以独立使用**。

---

## English summary

A practical guide to flashing STM32 in production: the USART bootloader (AN3155) path and the SWD path, including wiring, the command set, driver pitfalls (Zadig/WinUSB for clone debuggers), and batch-flashing practices.

Maintained by [Shenzhen Hongshu Technology](https://www.sweetpt.com/).

---

## License

文档内容采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。转载注明出处即可。
