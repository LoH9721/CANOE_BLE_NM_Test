# BLE NM 项目确认规则

## 1. 文件定位

本文件不是原始规范副本，也不是测试设计或测试用例清单。它只记录经项目人工确认的规则、对通信矩阵的项目解释、项目裁剪以及后续需求输入约束。

需求来源必须明确区分：

- **A - 原始规范要求**：来自 `AUTOSAR网络管理需求规范_V1.1_20260605.pdf`。
- **B - 通信矩阵原始定义**：来自 `V9_CAKY_Matrix_BDCAN_BLE_V0.2_20260809.xlsx`。
- **C - 项目人工确认规则**：项目当前采用的解释或裁剪，不得表述为规范原文或矩阵原文。

发生冲突时不得自行选择或改写原始输入；按本文已确认规则执行，并把尚未取得项目结论的内容保留在“待确认项”。

## 2. A - 原始规范要求

以下仅摘录与当前项目解释直接相关的要求位置，完整要求仍以原始 PDF 为准。

### 2.1 Control Bit Vector

规范第 5.5.3 节、表 6规定：

- Control Bit Vector 位于 NM PDU Byte1。
- Byte1.Bit0 是 Repeat Message Request Bit。
- Byte1.Bit4 是 Active Wakeup Bit。
- Byte1.Bit1、Bit2、Bit3、Bit5、Bit6、Bit7 为保留位，关闭/保留值为 0。
- Control Bit Vector 中未使用的位须置 0。

因此，规范原始要求把 Byte1.Bit3 定义为 Reserved，不是协同睡眠信号。

### 2.2 WUS与RepeatSts

规范第 5.5.4 节、表 7和表 8规定：

- WUS（Wake Up Source）位于 User Data Byte0，即完整 NM PDU 的 Byte2。
- WUS在节点由 Bus-Sleep Mode或Prepare Bus-Sleep Mode进入Repeat Message State时设置为对应编码；网络模式期间编码不允许变化，离开网络模式后清零。
- 通用编码包括：`0x0 defaultValue`、`0x1 wakedUpByNetwork`、`0x2 KL15OnOrPowerModeOn`、`0x3~0xA reserved for future`；`0x10~0xFF`为ECU specific。
- RepeatSts位于User Data Byte1的Bit0，即完整NM PDU的Byte3.Bit0，用于表示节点是否处于Repeat Message State。

“当前阶段不参与PASS/FAIL”不表示规范没有对WUS提出要求。

## 3. B - 通信矩阵原始定义

来源：矩阵工作表 `Matrix`，表头第1行，BLE NM定义第53～59行。

### 3.1 BLE NM报文

| 矩阵字段 | 原始定义 |
|---|---|
| Message Name | `BLE_ASRNM` |
| CAN ID | `0x424` |
| Message Type | `NM` |
| Cycle Time | `500 ms` |
| Message Length | `8 Byte` |
| Sender | `BLE` |

### 3.2 Byte1.Bit3

矩阵在该位置定义了信号，而不是Reserved：

| 矩阵字段 | 原始定义 |
|---|---|
| Signal Name | `BLE_CBVCS` |
| Signal Description | `NM Coordinator Sleep / 协同睡眠` |
| Byte Order | `Motorola LSB` |
| Start Byte | `1` |
| Start Bit | `11`，即Byte1内的Bit3 |
| Bit Length | `1` |
| Initial Value | `0x0` |
| Value Description | `0x0: NoRequest`；`0x1: Request` |

### 3.3 Wake Up Reason

矩阵没有使用信号名`WUS`，而是定义：

| 矩阵字段 | 原始定义 |
|---|---|
| Signal Name | `BLE_WR` |
| Signal Description | `Wake Up Reason / 唤醒原因` |
| Byte Order | `Motorola LSB` |
| Start Byte | `3` |
| Start Bit | `24`，即Byte3.Bit0起始 |
| Bit Length | `8` |
| Initial Value | `0x0` |
| Value Description | 矩阵未填写 |

矩阵还把`BLE_RMS / Repeat Message State`定义在Start Byte 2、Start Bit 16、Bit Length 1，即完整PDU的Byte2.Bit0。

## 4. C - 项目人工确认规则

以下均为项目确认规则，不得写成原始规范或矩阵原文：

| 项目 | 当前确认规则 |
|---|---|
| BLE NM CAN ID | `0x424` |
| BLE Source Node ID | `0x24` |
| Byte1.Bit0 | RMR |
| Byte1.Bit4 | AWB |
| Byte2.Bit0 | RepeatSts |
| Byte1.Bit3 | 当前项目按Reserved处理；BLE发送时必须为0，不实现或判定CBVCS协同睡眠行为 |
| Wake Up Reason / WUS | 当前阶段只记录，不参与PASS/FAIL |

项目裁剪只限定当前测试范围：

- 不判定Wake Up Reason / WUS，不代表规范不要求该字段或其生命周期行为。
- 当前项目不实现CBVCS协同睡眠测试，不代表AUTOSAR或通信矩阵没有定义相关概念。
- TC01～TC05只是当前已经设计、实现的第一组测试，不代表完整BLE AUTOSAR NM测试范围。

## 5. 后续输入与需求约束

`00_Input/`是项目需求源入口。后续梳理NM测试范围时必须综合读取：

1. `AUTOSAR网络管理需求规范_V1.1_20260605.pdf`
2. `V9_CAKY_Matrix_BDCAN_BLE_V0.2_20260809.xlsx`
3. 本文件中经人工确认的项目规则

不得只从`BLE_NM_Test.can`、TC01～TC05或当前DBC反推完整需求。不得自行发明未确认的测试要求、字段语义或后续TC编号。

原始PDF和原始xlsx原则上只读。版本更新时应以新的受控输入替换或新增版本，并重新检查本文件中的项目解释是否仍然成立。

## 6. 待确认项

1. **WUS/RepeatSts字节位置冲突**：规范表7把WUS放在PDU Byte2、RepeatSts放在PDU Byte3.Bit0；矩阵和当前项目规则把RepeatSts放在PDU Byte2.Bit0，并把`BLE_WR`放在PDU Byte3。需要项目方确认这是车型项目接口裁剪、矩阵定制，还是输入错误。
2. **BLE_WR与规范WUS的对应关系**：矩阵未给出`BLE_WR`值定义，不能自行认定其编码完全等同于规范表8的WUS编码。
3. **矩阵CBVCS与项目Reserved规则的处置**：当前执行“Byte1.Bit3必须为0”的项目确认规则；矩阵中的`BLE_CBVCS`定义是否需要在后续受控矩阵版本中修订，由项目方决定，本任务不修改原始矩阵。

