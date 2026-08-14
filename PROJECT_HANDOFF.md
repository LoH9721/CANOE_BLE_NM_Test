# BLE NM 项目交接

更新时间：2026-08-14

## 当前继续点

当前停在 **TC02 静默前置条件问题**：停止 VIU peer NM 后，真实 BLE DUT 仍持续发送 0x424。先等待 DUT/BLE 侧修复本地网络需求或释放行为；修复后从 TC02 重新执行。不得缩短、放宽或绕过 Quiet 条件来获得 PASS。

## Git 与工程状态

- 仓库：`D:\canTest\CANOE_V9`
- 当前分支：`feat/ble-nm-test`
- 上游：`origin/feat/ble-nm-test`，REVIEW 开始时与上游一致。
- 最近提交：
  - `42d4fa8` `test: refine BLE NM runner logs and mode handling`
  - `6a23d4d` `chore: add Git line ending rules`
  - `870808c` `baseline: CANoe BLE NM project`，tag `baseline-ble-nm-v1`

当前 `CANOE_test.cfg` 标识为 CANoe 12.0.75 Build 75，加载 `test_car.dbc`，并各引用一次 `VIU_Sim.can` 和 `BLE_NM_Test.can`。当前 CFG 中没有 `VIU_Sim2` 源文件引用。CBF、备份和 `07.Report/` 由 `.gitignore` 排除。

## 输入与测试范围

### 原始需求输入

`00_Input/`是正式需求源入口：

1. `AUTOSAR网络管理需求规范_V1.1_20260605.pdf`
2. `V9_CAKY_Matrix_BDCAN_BLE_V0.2_20260809.xlsx`
3. `BLE_NM_Project_Rules.md`

前两项是只读原始输入；第三项保存人工确认后的项目解释、裁剪和待确认项。测试需求必须综合三者，不能把项目规则写成规范原文，也不能只从当前代码或DBC反推完整需求。

### 范围层级

| 层级 | 当前状态 |
|---|---|
| 原始需求输入 | PDF规范与BLE通信矩阵已纳入`00_Input/`，两者存在需项目处置的字段映射差异 |
| 当前已经设计的测试 | `BLE_NM_Test_Design.md`中的TC01～TC05 |
| 当前已经实现的测试 | `BLE_NM_Test.can`中的TC01～TC05异步Runner |
| 当前已经实际验证的测试 | TC01实测PASS；TC02在Quiet前置条件处阻塞；TC03/TC04/TC05尚未完成实际验证 |

TC01～TC05完成不等于整个BLE AUTOSAR NM测试完成。后续必须重新基于`00_Input/`梳理完整NM测试范围；目前不要自行编号或实现TC06及之后的测试。

### 输入解释边界

- 规范把Byte1.Bit3定义为Reserved并要求未使用位为0；矩阵在同一位置定义`BLE_CBVCS / NM Coordinator Sleep`。当前按项目人工规则将该位作为Reserved并要求BLE发送0。
- 规范表7把WUS放在PDU Byte2、RepeatSts放在PDU Byte3.Bit0；矩阵把`BLE_RMS`放在PDU Byte2.Bit0，把`BLE_WR / Wake Up Reason`放在PDU Byte3。当前实现遵循项目确认的RepeatSts位置；WUS/Wake Reason按项目规则不参与PASS/FAIL，源输入差异仍待项目确认。
- “当前不参与PASS/FAIL”不是对规范要求的否定。

## 当前实现

### 节点与报文边界

| 角色 | CAN ID | Source Node ID | 实现责任 |
|---|---:|---:|---|
| VIU peer | `0x421` | `0x21` | 仅由 `VIU_Sim.can` 发送 |
| BLE DUT | `0x424` | `0x24` | 真实 DUT 发送，测试程序只读监听 |

`BLE_NM_Test.can` 没有 CAN 发送对象、`output()` 或 peer NM 发送 timer。它只通过现有的 `nm::nmTestMode`、`peerNmEnable`、`peerNmCycleMs`、`peerSendOnceCmd`、`peerRmr`、`peerAwb`、`peerResetCmd` 控制 VIU，并通过统一的 `on message 0x421` / `on message 0x424` 观察实际总线事件。

`VIU_Sim.can` 保留原工程模式功能，也提供 Test Mode 下唯一的 0x421 周期/单帧发送机制。Test Mode 收到 0x424 时只更新 `nm::bg24Awake` 后返回，不回复 0x421，也不推进 VIU 普通 NM 状态机。

### 模式和操作

- Measurement 启动时，Runner 设置 `nmTestMode=0`，保持原工程模式并显示帮助。
- 按 `1`～`5`会自动进入 Test Mode，再启动对应 TC；无需先按 `0`。
- 按 `0`在空闲时切换原工程模式/Test Mode；TC 运行时禁止切换。
- 按 `x`中止当前 TC；按 `m`记录 TC03 人工 Bluetooth 刺激参考点。
- PASS、FAIL、ABORT 都先 Cleanup；结束后保持 Test Mode，不自动恢复原工程模式。

### 冻结参数

| 参数 | 当前值 |
|---|---:|
| Immediate NM | 10 帧，20 ms；硬判窗口 18～22 ms |
| Repeat Message State | 1500 ms |
| Normal NM | 500 ms |
| NM Timeout | 3000 ms |
| Wait Bus Sleep | 2000 ms |
| Additional Quiet Guard | 1000 ms |
| TC04 hold observation | 3000 ms |
| TC04 release observation | 6500 ms |
| TC03 marker key | `m` |

Immediate 硬判按 10 帧、9 个 interval 统计，并使用独立第 11 帧 guard 防止 off-by-one。TC02 的 Immediate 数据只统计；TC03、TC05执行硬 PASS/FAIL。

## TC01～TC05状态

| TC | 实现状态 | 实际验证状态 |
|---|---|---|
| TC01 基础字段 | 已实现：DLC、Source Node ID、Reserved Bit3 | **CANoe 实测 PASS** |
| TC02 被动网络唤醒 | 已实现：两阶段 Quiet、单帧 peer、实际 0x421 触发参考、BLE 响应与后续行为 | **已执行但未通过前置条件**：应静默时 BLE 仍持续发送 0x424，等待 DUT/BLE 修复 |
| TC03 本地主动唤醒 | 已实现：人工提示、`m`标记、AWB/RepeatSts/Reserved、Immediate 硬判 | 尚未完成实际测试验证 |
| TC04 Peer NM保持网络唤醒 | 已实现：500 ms peer、3000 ms hold、6500 ms release、末尾静默检查 | 尚未完成实际测试验证 |
| TC05 RMR触发Repeat Message | 已实现：Normal 前置、实际 RMR=1 的 0x421 触发、0→1转换、Immediate 硬判 | 尚未完成实际测试验证 |

## 已完成验证

人工确认：

- Runner 已成功启动。
- TC01 已实际 PASS。
- VIU Test Mode 基础控制此前已手工验证：启动不发、周期启停、单发均正常。
- 曾经的双帧现象由重复 CAPL 实例造成；当前 CFG 只引用一个 `VIU_Sim.can` 源节点和一个测试节点。

本次静态 REVIEW 确认：

- 0x421 的工程发送实现只存在于 `VIU_Sim.can`。
- `BLE_NM_Test.can` 对 0x421/0x424 均为只读 Observer。
- DBC 中 `BCM_ASRNM=0x421`、`BLE_ASRNM=0x424`，DLC均为8；其信号位置跟随矩阵。测试代码对Byte1.Bit3按项目规则直接解析为Reserved并要求为0，不采用DBC中的CBVCS语义。
- 测试使用 timer 和状态机异步运行，具有公共初始化、Cleanup 和硬超时。

## 当前问题与风险

1. **TC02 的 DUT 问题**：peer 停止后 BLE 持续发送 0x424，Quiet 无法成立。需要先排查手机连接、本地 NetworkRequest、网络释放调用或 BLE NM 状态机；Runner 不应通过降低判定标准规避。
2. `VIU_Sim.can` 的按键 `b`仍可模拟发送同 ID 的 0x424。真实 DUT 测试时禁止按 `b`，CAN Trace 仅凭 CAN ID 无法区分模拟帧与 DUT 帧。
3. 本地存在被忽略的 `VIU_Sim2.cbf`。它不是当前 CFG 的源节点引用，但后续调整 Simulation Setup 时仍应防止加载第二个 VIU 实例。
4. CFG 内嵌 System Variable 定义；若未来修改 `VIU_Sim.vsysvar`，必须人工确认 CANoe 配置中的变量定义同步，不能仅凭文件存在判断运行时已加载。
5. **输入映射差异**：规范与矩阵对Byte1.Bit3、WUS和RepeatSts的位置/语义不完全一致。当前项目规则可支撑TC01～TC05继续工作，但完整测试范围梳理前必须取得项目处置结论。
6. **TC04硬判偏松**：当前hold阶段只硬判至少收到2帧，Normal interval只统计不作为硬门槛；该问题保留为单独评审项，不在本轮修改。

## 未完成事项与下一步

1. DUT/BLE 侧修复持续发送 0x424 的原因。
2. 修复后保持现有 `5500 ms + 1000 ms` Quiet 规则重跑 TC02，并保存 Write Window 与 CAN Trace 证据。
3. TC02通过后依次执行 TC03、TC04、TC05；每次只运行一个 TC，确认没有模拟 0x424 或重复 CAPL 实例。
4. 对 TC03 记录 `m`标记到首帧 0x424 的外部响应时间，但不得将其等同于 ECU 内部 `T_WakeUp` 或 `T_START_NM_TX`。
5. 实测完成后更新本交接文档中的 TC 状态，并单独安排文档同步，不混入 DUT 判定逻辑修改。
6. 在TC01～TC05当前问题处理之外，另行从`00_Input/`建立完整需求清单和需求到测试的追踪；在评审批准前不新增TC编号或实现。

## 文档与实际代码差异

- `BLE_NM_Test_Design.md` 仍保留“仅设计、不创建测试文件”和“生成前待确认”的阶段性文字；测试文件现已生成，`m`、1000 ms、3000 ms、6500 ms 均已冻结并实现。
- `BLE_NM_Test_Implementation.md` 的按键清单缺少当前已实现的 `0`模式切换，也未记录 `on start`将模式置为原工程模式的行为。
- `BLE_NM_Test_Implementation.md` 的“未修改 VIU/CFG”是初次生成时的历史说明；Git 提交 `42d4fa8` 后，当前版本已包含 VIU 日志降噪/模式日志调整及 CFG 测试节点挂接。
- 设计文档列出的部分状态名是概念设计名，实际代码使用了精简后的状态集合；主要流程语义一致。
- 设计文档建议 TC04取得至少 3 个 Normal interval；当前实现会统计并输出 Normal interval，但硬判主要是 hold 窗口内至少收到 2 帧以及 release 窗口末尾至少静默 1000 ms。若要把 Normal interval 数量升级为硬判，需要另行评审，不能顺手修改。
- 原始规范与矩阵存在字段映射差异：Byte1.Bit3在规范中为Reserved、在矩阵中为`BLE_CBVCS`；规范的WUS/RepeatSts位于PDU Byte2/Byte3.Bit0，而矩阵和当前实现采用`BLE_RMS`在Byte2.Bit0、`BLE_WR`在Byte3。
- 项目规则要求Wake Up Reason/WUS当前阶段只记录、不参与PASS/FAIL；当前`BLE_NM_Test.can`没有对Byte3建立专用解析或Write日志，只能从原始CAN Trace保留该字段。若“记录”要求专用结果输出，需要后续单独确认和设计。
- 当前设计/实现没有覆盖规范全部要求，例如WUS生命周期及编码、完整状态转换和若干唤醒/应用报文时间要求；这属于当前测试集范围有限，不得据此宣称完整NM测试已经完成。

本轮任务没有修改任何CAN/CAPL、DBC、VSYSVAR、CFG、CBF或原始输入文件。
