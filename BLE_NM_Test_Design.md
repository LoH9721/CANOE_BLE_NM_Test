# BLE_NM_Test.can 第一版设计评审文档

## 1. 文档目的

本文档用于评审独立CAPL测试程序 `BLE_NM_Test.can` 的第一版设计。

当前阶段仅进行架构和测试逻辑设计：

- 不创建 `BLE_NM_Test.can`
- 不修改 `VIU_Sim.can`
- 不修改 `VIU_Sim.vsysvar`
- 不修改DBC、CANoe CFG或CBF
- 不要求在当前环境执行CANoe CAPL编译

## 2. 当前工程REVIEW结论

### 2.1 工程角色

最终目标结构：

```text
VIU_B
└── VIU_Sim.can

CAPL Prog
└── BLE_NM_Test.can
```

- `VIU_Sim.can`是唯一的VIU peer 0x421发送源。
- `BLE_NM_Test.can`不得直接构造或周期发送0x421。
- `BLE_NM_Test.can`只通过现有System Variable控制`VIU_Sim.can`。
- `BLE_NM_Test.can`以只读方式统一监听0x421和真实BLE DUT的0x424并完成触发、统计和判定。
- 对0x421只允许接收、解析和记录，禁止`output(0x421)`，禁止建立第二套peer NM timer。

### 2.2 已确认的Test Mode行为

- Test Mode下CANoe启动不发送0x421。
- `peerNmEnable=1`时立即发送首帧0x421，随后按`peerNmCycleMs`周期发送。
- `peerNmEnable=0`时停止周期发送。
- `peerSendOnceCmd=1`时发送一帧0x421，并由`VIU_Sim.can`自动清零。
- `peerResetCmd=1`会停止周期发送、恢复500ms周期、清除RMR/AWB和发送计数。
- Test Mode下收到0x424只记录，不自动改变VIU NM状态，也不回复0x421。
- `viuNmSentCount`已手工验证正常。

### 2.3 重复CAPL实例风险

CANoe CFG中存在两个历史`VIU_Sim`程序引用。额外CAPL Prog已在Simulation Setup中Block，双帧问题已确认是重复CAPL实例导致，不是NM timer代码问题。

后续将额外CAPL Prog用于测试模块时，必须确认它加载的是`BLE_NM_Test.can`，不能继续加载`VIU_Sim.can`。

### 2.4 0x424模拟报文风险

`VIU_Sim.can`仍保留按键`b`模拟发送0x424的联调功能。真实DUT测试期间禁止按`b`，否则测试模块无法仅根据CAN ID区分模拟0x424和真实BLE 0x424。

## 3. 测试基线

### 3.1 BLE DUT

| 项目 | 定义 |
|---|---|
| CAN ID | `0x424` |
| Source Node ID | `0x24` |
| Byte0 | Source Node ID |
| Byte1 Bit0 | RMR |
| Byte1 Bit4 | AWB |
| Byte1 Bit3 | Reserved，必须为0 |
| Byte2 Bit0 | RepeatSts |
| DLC | 8 |
| WUS / Wake Reason | 第一版不参与PASS/FAIL |

### 3.2 VIU Peer

| 项目 | 定义 |
|---|---|
| CAN ID | `0x421` |
| Source Node ID | `0x21` |
| 发送实现 | 仅由`VIU_Sim.can`负责 |

测试模块允许使用的System Variable：

- `nm::nmTestMode`
- `nm::peerNmEnable`
- `nm::peerNmCycleMs`
- `nm::peerSendOnceCmd`
- `nm::peerRmr`
- `nm::peerAwb`
- `nm::peerResetCmd`

### 3.3 NM时间参数

| 参数 | 数值/判定范围 |
|---|---|
| Immediate NM Frames | 10帧 |
| Immediate NM Cycle | 20ms |
| Immediate自动判定范围 | 18～22ms |
| Repeat Message State | 1500ms |
| Normal NM Cycle | 500ms |
| Normal自动判定建议范围 | 450～550ms |
| NM Timeout | 3000ms |
| Wait Bus Sleep | 2000ms |

Immediate发送阶段和1500ms RMS总持续时间必须分别统计，不允许把Immediate结束当成RMS结束。

## 4. A - 总体架构

```mermaid
flowchart LR
    T["BLE_NM_Test.can<br/>状态机/统计/判定"] -->|"peer* System Variables"| V["VIU_Sim.can<br/>唯一0x421发送源"]
    V -->|"0x421 / Node ID 0x21"| B["真实BLE DUT"]
    V -.->|"0x421只读观察"| T
    B -->|"0x424 / Node ID 0x24"| T
```

建议划分为五个逻辑模块：

### 4.1 Test Runner

- 接收TC启动命令。
- 保证一次只运行一个TC。
- 管理公共初始化、硬超时、判定和清理。
- 建议使用键盘`1`至`5`启动TC01至TC05，使用`x`中止当前TC。
- `TC03`可使用单独按键记录人工外部刺激参考点。

### 4.2 Peer Control Adapter

- 只写允许使用的System Variable。
- 不调用`output()`发送0x421。
- 不建立0x421周期发送timer或第二套peer NM状态机。
- 由`VIU_Sim.can`真正执行0x421发送。

### 4.3 Bus Observer

Bus Observer包含两个唯一的只读报文入口，不在各TC中复制handler：

- `on message 0x421`
  - 观察VIU peer真实上总线的NM帧。
  - 记录timestamp、SourceNodeID、RMR、AWB和接收计数。
  - 为TC02提供实际peer刺激参考点。
  - 为TC05提供实际RMR=1触发点。
- `on message 0x424`
  - 统一解析BLE NM字段。
  - 记录时间戳和相邻间隔。
  - 完成字段、Immediate、Normal和Quiet判断。
  - 将事件分发给当前运行的TC状态。

监听0x421不代表测试程序发送0x421。测试程序对0x421始终是只读Observer。

### 4.4 NM Timing Analyzer

- Immediate帧计数及间隔检查。
- Normal周期统计。
- RMS外部可见行为统计。
- 第10帧后的第11帧保护检查。

### 4.5 Verdict/Logger

- 输出TC名称、START和关键步骤。
- 每个判定输出Expected和Actual。
- 保存首个失败原因以及对应的帧号、时间或字段值。
- PASS、FAIL和ABORT都先清理peer，再结束TC。

普通CAPL Program Node可以实现上述逻辑，但第一版输出位于Write Window，不自动生成CANoe Test Feature Set格式的测试报告。

## 5. B - 状态机设计

### 5.1 公共状态机

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> TC_INIT: 启动TC01~TC05
    TC_INIT --> RESET_WAIT: 设置Test Mode并请求peerReset
    RESET_WAIT --> TC_PREPARE: 确认peer恢复安全状态
    TC_PREPARE --> QUIET_BASE: TC02/TC03静默准备
    QUIET_BASE --> QUIET_GUARD: 基础等待完成且0x424已停止
    QUIET_GUARD --> TC_WAIT: guard内无0x424
    TC_PREPARE --> TC_WAIT: 其它TC进入专用流程
    TC_WAIT --> TC_OBSERVE: 收到预期事件
    TC_OBSERVE --> TC_JUDGE: 数据采集完成
    TC_JUDGE --> TC_CLEANUP: 生成待提交判定
    TC_WAIT --> TC_CLEANUP: 字段错误或超时
    TC_OBSERVE --> TC_CLEANUP: 周期错误或超时
    TC_CLEANUP --> IDLE: 清理完成并输出最终结果
```

建议主要状态：

- `ST_IDLE`
- `ST_INIT_TEST_MODE`
- `ST_WAIT_RESET_ACK`
- `ST_WAIT_QUIET_BASE`
- `ST_QUIET_GUARD`
- `ST_WAIT_PEER_421`
- `ST_WAIT_RMR_421`
- `ST_WAIT_FIRST_424`
- `ST_OBSERVE_RMS`
- `ST_WAIT_NORMAL`
- `ST_IMMEDIATE_ARMED`
- `ST_COLLECT_IMMEDIATE`
- `ST_IMMEDIATE_GUARD`
- `ST_OBSERVE_HOLD`
- `ST_OBSERVE_RELEASE`
- `ST_WAIT_MANUAL_WAKE`
- `ST_JUDGE`
- `ST_CLEANUP`
- `ST_WAIT_CLEANUP_ACK`

`g_activeTc`标识当前TC，`g_tcState`标识当前步骤。只要`g_activeTc`不是`TC_NONE`，新的TC启动命令就必须被拒绝。

状态机必须明确区分：

- System Variable命令已经写入，与对应0x421已经在CAN总线上被Observer实际看到。
- 当前收到的RepeatSts=1，与本次有效触发后新出现的RepeatSts从0到1转换。
- Immediate检测已允许启动（Armed），与已经取得有效Immediate Frame #1（Started）。

### 5.2 公共初始化

每个TC开始时：

1. 清空接收计数、Immediate计数、时间戳、间隔数组和失败信息。
2. 确保`nmTestMode=1`。
3. 设置`peerNmEnable=0`。
4. 设置`peerRmr=0`。
5. 设置`peerAwb=0`。
6. 设置`peerNmCycleMs=500`。
7. 触发`peerResetCmd=1`。
8. 使用短timer等待`peerResetCmd`自动恢复0。
9. 验证peer控制变量处于预期初始值。
10. 进入TC专用状态。

不能在写入`peerResetCmd=1`的同一事件处理函数中直接假设复位已经完成。

### 5.3 公共清理

1. 取消全部测试timer。
2. 设置`peerNmEnable=0`。
3. 设置`peerRmr=0`。
4. 设置`peerAwb=0`。
5. 设置`peerNmCycleMs=500`。
6. 设置`peerSendOnceCmd=0`。
7. 触发`peerResetCmd=1`。
8. 等待`peerResetCmd`自动恢复0。
9. 输出最终PASS、FAIL或ABORT。
10. 返回`ST_IDLE`。

Cleanup不把`nmTestMode`恢复为0，避免`VIU_Sim.can`重新进入普通模式并执行主动唤醒。

## 6. C - Timer设计

建议复用公共timer，通过`g_activeTc`和`g_tcState`决定timer到期后的动作。

| Timer | 用途 |
|---|---|
| `g_testTimeoutTimer` | 每个TC的硬超时，防止无限等待 |
| `g_stepTimer` | System Variable复位确认、短暂稳定等待、命令完成轮询 |
| `g_quietTimer` | 两阶段Quiet判定：基础等待以及额外500～1000ms quiet guard |
| `g_observationTimer` | RMS、Normal、保持网络和网络释放观察窗口 |
| `g_manualWakeTimer` | TC03等待人工蓝牙操作，例如60秒 |
| `g_immediateGapTimer` | 等待下一帧Immediate NM和第10帧后的第11帧保护 |
| `g_responseTimer` | 发送peer NM或RMR后等待首帧BLE响应 |

各TC使用建议：

| TC | Timer |
|---|---|
| TC01 | `g_testTimeoutTimer`、`g_responseTimer` |
| TC02 | `g_testTimeoutTimer`、`g_quietTimer`、`g_responseTimer`、`g_observationTimer` |
| TC03 | `g_testTimeoutTimer`、`g_quietTimer`、`g_manualWakeTimer`、`g_immediateGapTimer` |
| TC04 | `g_testTimeoutTimer`、`g_quietTimer`、`g_responseTimer`、`g_observationTimer` |
| TC05 | `g_testTimeoutTimer`、`g_stepTimer`、`g_responseTimer`、`g_immediateGapTimer`、`g_observationTimer` |

NM静默准备时间建议采用：

```text
3000ms NM Timeout + 2000ms Wait Bus Sleep + 500ms guard = 5500ms
```

Quiet Condition按两个阶段执行：

1. `ST_WAIT_QUIET_BASE`
   - 保持`peerNmEnable=0`、`peerRmr=0`、`peerAwb=0`。
   - 等待约5500ms准备时间。
   - 确认BLE 0x424已经停止。
2. `ST_QUIET_GUARD`
   - 再启动500～1000ms额外quiet guard。
   - guard期间收到任何0x424，则Quiet Condition失败；按TC策略重新开始基础等待或FAIL。
   - 只有guard完整到期且没有0x424，才输出`External NM quiet condition satisfied`。

该结论只能表示外部可见NM Tx已经静默，不能证明BLE内部已经精确进入Bus Sleep State。

TC02和TC03执行Quiet准备时，真实测试环境还必须避免手机保持BLE连接，以及其它已知本地唤醒条件持续存在。否则peer停止后，BLE仍可能因本地NetworkRequest继续发送0x424。

## 7. D - 0x421/0x424统一Bus Observer

### 7.1 0x421只读Observer

唯一的`on message 0x421`只负责观察，不执行任何发送操作。

| 数据 | 解析方式/记录项 |
|---|---|
| CAN ID | 事件本身固定为0x421 |
| Timestamp | `last421Timestamp` |
| SourceNodeID | `last421SourceNodeId = this.byte(0)` |
| RMR | `last421Rmr = this.byte(1) & 0x01` |
| AWB | `last421Awb = (this.byte(1) >> 4) & 0x01` |
| 接收计数 | `rx421Count` |

处理职责：

1. 记录0x421实际CAN事件时间戳和字段。
2. TC02处于`ST_WAIT_PEER_421`时，实际看到目标0x421以后，才保存peer刺激参考点并进入等待BLE首帧状态。
3. TC05处于`ST_WAIT_RMR_421`时，只有看到RMR=1的0x421以后，才设置`g_immediateArmed=1`并等待新的RepeatSts 0到1转换。
4. 非当前TC期望的0x421只记录，不改变TC状态。

明确禁止：

- `output(0x421)`
- 测试程序创建0x421周期发送timer
- 测试程序建立第二套peer NM发送状态机

### 7.2 0x424统一监听

唯一的`on message 0x424`负责统一采集：

| 数据 | 解析方式 |
|---|---|
| CAN ID | 事件本身固定为0x424 |
| DLC | `this.dlc` |
| SourceNodeID | `this.byte(0)` |
| RMR | `this.byte(1) & 0x01` |
| Reserved | `(this.byte(1) >> 3) & 0x01` |
| AWB | `(this.byte(1) >> 4) & 0x01` |
| RepeatSts | `this.byte(2) & 0x01` |
| Timestamp | 当前报文事件时间戳 |

建议使用原始字节解析，不依赖DBC信号名，以降低CAPL节点数据库绑定和符号可见性风险。

每次收到0x424时的处理顺序：

1. 获取报文时间戳。
2. 增加总帧计数。
3. 第一帧保存`firstRxTimestamp`。
4. 非第一帧计算与上一帧的时间差。
5. 保存本帧字段快照。
6. 输出关键接收数据。
7. 执行公共字段检查。
8. 将本帧交给当前TC状态处理。
9. 更新上一帧时间戳。

0x424 handler还负责：

- Quiet guard期间收到0x424时使Quiet Condition失败。
- Immediate只在`g_immediateArmed=1`且满足当前TC有效首帧条件时启动。
- TC05必须观察到本次RMR触发后的RepeatSts 0到1转换，不能把触发前残留的RepeatSts=1帧计入新的Immediate序列。

建议使用10μs时间单位进行整数统计：

- 1ms = 100 ticks
- 18ms = 1800 ticks
- 22ms = 2200 ticks
- 500ms = 50000 ticks

输出时用整数拆分为毫秒整数和两位小数，避免依赖复杂浮点格式化。

## 8. E - Immediate 10帧检测算法

### 8.1 Trigger、Armed和Started机制

Immediate检测增加两个逻辑标志或等价状态：

- `g_immediateArmed`：当前TC已经观察到有效触发，允许寻找Immediate首帧。
- `g_immediateStarted`：已经取得本次触发对应的有效Immediate Frame #1。

禁止只要看到任意RepeatSts=1就直接开始Immediate计数。

TC03的Armed条件：

1. External NM Quiet Condition已经满足。
2. 已输出人工连接BLE提示。
3. 设置`g_immediateArmed=1`。
4. 后续第一帧必须同时满足DLC=8、SourceNodeID=0x24、AWB=1、RepeatSts=1、Reserved=0，才能设置Started并定义为Frame #1。

TC05的Armed条件：

1. RMR前已经确认BLE处于正常网络活动，且最近有效RepeatSts=0。
2. 实际监听到0x421且RMR=1。
3. 此时才设置`g_immediateArmed=1`。
4. 后续观察到本次触发后的RepeatSts从0变为1时，第一帧才定义为Frame #1。

### 8.2 计数规则

1. 在`g_immediateArmed=1`时检测到符合当前TC首帧条件的0x424：
   - `immediateCount=1`
   - `g_immediateStarted=1`
   - 保存为Frame #1
   - 第一帧没有帧间隔
2. 收到下一帧后，先计算与上一帧的间隔。
3. 间隔在18～22ms内时，将该帧计为下一帧Immediate。
4. `immediateCount`增加1，并保存间隔。
5. 当`immediateCount < 10`时，启动23ms间隔超时timer。
6. timer到期仍未收到下一帧时，FAIL为Immediate帧数不足。
7. 收到第10帧时，正好保存10帧和9个相邻间隔。
8. 第10帧后进入`ST_IMMEDIATE_GUARD`并启动约23ms保护timer。
9. 保护时间内出现第11帧Immediate时，FAIL为Immediate帧数过多。
10. 保护timer正常到期后，确认Immediate阶段恰好10帧。

### 8.3 Off-by-one防护

- 第一帧明确计为`#1`。
- 10帧只产生9个帧间隔。
- 第10帧到达后不再增加Immediate计数。
- 第11帧使用独立保护状态判断。
- 不采用“发送或接收后先递增，再判断是否超过配置数”的写法。
- Cleanup时必须将Armed和Started都恢复0，避免残留状态影响下一TC。

后续约500ms的帧属于Normal周期，单独统计，不能继续增加Immediate计数。

### 8.4 失败输出示例

```text
[BLE_NM_TEST][TC03] FAIL
Reason: Immediate Frame #5 interval = 27.40 ms
Expected: 18.00~22.00 ms
Actual: 27.40 ms
```

## 9. F - TC01～TC05执行流程

### 9.1 TC01 BLE NM Base Fields

前置条件：BLE当前已经处于会发送0x424的网络活动状态，或者由测试人员先人工使BLE处于网络活动状态。TC01自身不负责唤醒BLE。

1. 执行公共初始化和peer清理。
2. 不主动发送peer刺激，不承担BLE唤醒职责。
3. 等待下一帧真实BLE 0x424。
4. 检查DLC=8。
5. 检查SourceNodeID=0x24。
6. 检查Reserved=0。
7. RMR、AWB和RepeatSts仅记录，不参与本TC判定。
8. Timeout内没有取得0x424时输出：
   - `FAIL / NO SAMPLE`
   - `Reason: No BLE NM 0x424 sample received`
   - 不输出`Field check failed`
9. Cleanup。

TC01保持纯监听，只负责NM基础字段检查；TC02负责Passive Network Wakeup，两者职责不能混合。

### 9.2 TC02 Passive Network Wakeup

1. 公共初始化。
2. 保持`peerNmEnable=0`、`peerRmr=0`、`peerAwb=0`。
3. 执行两阶段External NM Quiet Condition：约5500ms基础等待，加500～1000ms无0x424 quiet guard。
4. 确保手机未保持BLE连接，且不存在其它已知持续本地唤醒条件。
5. 使用`peerSendOnceCmd=1`请求`VIU_Sim.can`发送一帧隔离的0x421。
6. 进入`ST_WAIT_PEER_421`，等待Bus Observer实际监听到0x421。
7. 实际看到0x421后记录：
   - `last421Timestamp`
   - SourceNodeID
   - RMR
   - AWB
8. 以该0x421实际CAN timestamp作为peer刺激参考点，再等待首帧BLE 0x424。
9. 收到首帧后输出：
   - `0x421 actual bus timestamp`
   - `0x424 first response timestamp`
   - `0x421 -> first 0x424 delta`
   - 该delta命名为`Peer NM observed on CAN -> BLE first NM response`，不宣称等于内部`T_WakeUp`或`T_START_NM_TX`
10. 检查：
   - DLC=8
   - SourceNodeID=0x24
   - RepeatSts=1
   - Reserved=0
11. AWB记录；作为被动唤醒建议期望为0。
12. 继续观察RMS阶段0x424：
   - 首帧时间
   - 总帧数
   - 相邻帧间隔
   - RepeatSts变化
   - 后续NM是否存在
13. Cleanup。

TC02第一版HARD PASS/FAIL项目：

- 实际监听到peer 0x421
- BLE有0x424响应
- DLC=8
- SourceNodeID=0x24
- RepeatSts=1
- Reserved=0
- 后续仍存在BLE NM

Immediate帧数、Immediate间隔和RMS外部发送行为为观察项，必须完整记录输出，但不因为不是精确10帧@20ms而直接使TC02 FAIL。TC03和TC05继续对10帧和9个18～22ms间隔执行HARD PASS/FAIL。

### 9.3 TC03 Local Active Wakeup

1. 公共初始化。
2. 保持`peerNmEnable=0`、`peerRmr=0`、`peerAwb=0`。
3. 清空统计数据。
4. 确保手机未保持BLE连接，且不存在其它已知持续本地唤醒条件。
5. 执行两阶段External NM Quiet Condition：约5500ms基础等待，加500～1000ms无0x424 quiet guard。
6. 在Write Window输出人工操作提示。
7. 设置`g_immediateArmed=1`、`g_immediateStarted=0`。
8. 进入`ST_IMMEDIATE_ARMED`/`ST_WAIT_MANUAL_WAKE`并启动人工操作超时。
9. 操作者使用手机连接BLE。
10. 收到首帧0x424后检查：
   - DLC=8
   - SourceNodeID=0x24
   - AWB=1
   - RepeatSts=1
   - Reserved=0
11. 只有全部首帧条件满足时，才设置`g_immediateStarted=1`，并把该帧定义为Immediate Frame #1。
12. 收集到Frame #10，检查9个间隔均为18～22ms。
13. 使用保护timer检查不存在第11帧20ms周期Immediate。
14. Cleanup。

CANoe不能自动知道操作者实际点击手机的精确时刻。建议支持一个测试程序内部按键作为外部刺激参考点：

- 操作者开始连接手机时按下参考键。
- 记录为`External stimulus marker -> first NM response time`。
- 该时间仅作信息项，不参与内部`T_WakeUp`或`T_START_NM_TX`判定。

如果操作者没有设置参考点，只能输出`Prompt displayed -> first NM response time`。

### 9.4 TC04 Peer NM Keeps Network Awake

1. 公共初始化并确认测试环境可用。
2. 设置`peerNmCycleMs=500`。
3. 设置`peerNmEnable=1`。
4. 注意现有`VIU_Sim.can`会立即发送首帧0x421，然后启动500ms周期。
5. 等待并观察BLE 0x424。
6. 将前期RMS帧和后期Normal帧分开统计。
7. RepeatSts变为0后，建议至少取得3个450～550ms的Normal间隔。
8. 在固定保持窗口内确认0x424持续存在。
9. 设置`peerNmEnable=0`。
10. 记录peer停止命令时刻和最后一帧BLE 0x424时刻。
11. 继续观察BLE NM Tx逐渐停止并保持静默。
12. 输出：
    - peer停止命令到最后一帧0x424的时间
    - 最后一帧后的持续静默时间
    - 释放阶段收到的全部0x424
13. Cleanup。

TC04只判定外部0x424持续和停止行为，不宣称准确识别BLE内部RSS、PBSM或BSM。

### 9.5 TC05 RMR -> Repeat Message State

1. 公共初始化。
2. 通过`peerNmEnable=1`和500ms周期建立网络活动。
3. 等待BLE满足：
   - RepeatSts=0
   - 0x424持续发送
   - 已取得若干450～550ms Normal周期
4. 确认RMR触发前BLE不在RMS。
5. 为保证只有一帧RMR=1：
   - 暂停`peerNmEnable`
   - 设置`peerRmr=1`
   - 设置`peerSendOnceCmd=1`
   - 进入`ST_WAIT_RMR_421`，等待Bus Observer实际看到RMR=1的0x421
   - 记录该0x421实际CAN timestamp
   - 只有实际看到RMR=1的0x421以后，才设置`g_immediateArmed=1`
   - 同时等待`peerSendOnceCmd`自动恢复0
   - 设置`peerRmr=0`
   - 使用`g_stepTimer`等待5～10ms
   - 再恢复`peerNmEnable=1`
6. 5～10ms只属于测试控制的防抖/报文分离时间，不是AUTOSAR NM协议参数，不参与协议PASS/FAIL。
7. 在已经Armed以后，等待BLE RepeatSts从触发前的0变为1。
8. 第一帧满足本次0到1转换的0x424才作为新的Immediate Frame #1，并设置`g_immediateStarted=1`。
9. 禁止把实际RMR=1的0x421出现之前或RMR触发前残留的RepeatSts=1帧计入本次Immediate。
10. 检查：
   - DLC=8
   - SourceNodeID=0x24
   - Reserved=0
   - RepeatSts=1
   - Immediate共10帧
   - 9个间隔均为18～22ms
   - 不存在第11帧Immediate
11. Cleanup。

短暂暂停周期peer只用于保证线上只有一帧RMR=1的0x421，不直接修改BLE内部NM状态。

## 10. G - PASS/FAIL数据结构和输出

为降低普通CAPL Program Node的语法风险，第一版建议使用固定全局变量，而不是复杂嵌套结构体。

逻辑数据包括：

- `g_activeTc`
- `g_tcState`
- `g_pendingVerdict`
- `g_failCode`
- `g_failFrameIndex`
- `g_checkCount`
- `g_failCount`
- `g_rxCount`
- `g_rx421Count`
- `g_last421Timestamp`
- `g_last421SourceNodeId`
- `g_last421Rmr`
- `g_last421Awb`
- `g_immediateCount`
- `g_immediateArmed`
- `g_immediateStarted`
- `g_previousRepeatSts`
- `g_intervalCount`
- `g_firstRxTime`
- `g_lastRxTime`
- `g_externalStimulusTime`
- `g_actualIntervalTicks`
- `g_intervalTicks[16]`
- 当前帧Source、RMR、AWB、Reserved、RepeatSts和DLC

Verdict建议：

- `VERDICT_NOT_RUN`
- `VERDICT_RUNNING`
- `VERDICT_PASS`
- `VERDICT_FAIL`
- `VERDICT_ABORTED`

输出示例：

```text
[BLE_NM_TEST][TC03] START
[BLE_NM_TEST][TC03][STEP] Waiting for local BLE wakeup
[BLE_NM_TEST][TC03][RX#1] DLC=8 Src=0x24 AWB=1 RepeatSts=1 Reserved=0
[BLE_NM_TEST][TC03][INTERVAL] Frame1 -> Frame2 = 20.06 ms
[BLE_NM_TEST][TC03][CHECK][PASS] Immediate frame count = 10
[BLE_NM_TEST][TC03] PASS
```

失败必须包含：

- 失败步骤
- 失败原因
- Expected
- Actual
- 涉及的帧号或时间间隔

即使已经产生FAIL，也必须先进入Cleanup，再输出最终结束状态。

## 11. H - 是否需要新增System Variable

**不需要新增 System Variable。**

现有变量足以完成第一版TC01～TC05。

TC选择可使用CAPL键盘事件；TC03外部刺激参考点也可使用测试程序内部按键记录。只有未来需要面板启动、外部自动化调度或测试结果绑定面板时，才需要考虑测试专用System Variable。

## 12. I - CANoe 12.0 CAPL兼容风险

### 12.1 时间戳接口

建议优先使用CANoe 12兼容性较高的事件时间或`timeNow()`，按10μs单位进行整数统计。第一版不依赖`timeNowNS()`、复杂64位格式化或版本相关API。

### 12.2 普通Program Node和Test Module API不同

`testStepPass()`、`testWaitForMessage()`等Test Feature Set函数不一定能在普通CAPL Program Node中使用。第一版只使用基础CAPL能力：

- `on start`
- `on key`
- `on message`
- `on timer`
- `setTimer`
- `cancelTimer`
- System Variable读写
- `write`

### 12.3 DBC符号可见性

额外CAPL Prog的节点或数据库绑定可能和VIU_B不同。对0x421和0x424都使用`this.byte()`原始字节解析，可避免DBC信号符号不可见。

### 12.4 System Variable事件调度

写入`peerSendOnceCmd=1`或`peerResetCmd=1`后，不应在同一处理流程中立即假定变量已自动回到0。必须通过短timer确认。

### 12.5 `peerNmEnable=1`立即发送首帧

当前`VIU_Sim.can`会在System Variable事件中立即发送一帧，然后开始周期timer。测试设计不能假设500ms后才出现第一帧peer NM。

### 12.6 多CAPL实例

后续额外CAPL Prog必须加载`BLE_NM_Test.can`，不能继续加载`VIU_Sim.can`，否则会再次形成第二个0x421发送源。

### 12.7 全局按键事件

测试模块应避开`VIU_Sim.can`使用的`b`键。真实DUT测试期间禁止触发`b`键模拟0x424。

### 12.8 编码

后续CAPL文件应声明UTF-8编码，避免中文Write输出乱码。

### 12.9 数组和格式化

使用固定长度数组；避免动态数组、复杂结构体初始化和不确定的64位格式说明符。

### 12.10 多个0x424监听者

`VIU_Sim.can`和测试模块可以各自监听0x424。在Test Mode下，现有VIU监听器只记录，不改变peer状态，因此不破坏测试解耦。

### 12.11 0x421只读Observer

普通CAPL Program Node可以使用`on message 0x421`观察总线报文。该handler不得调用`output()`，也不得配置任何0x421发送timer。TC02和TC05必须以Observer实际看到的0x421为触发参考，而不是仅以System Variable写入时刻为参考。

## 13. J - 纯CAN Trace无法准确判断的内部NM行为

以下内容不能仅凭0x424准确证明：

- BLE内部进入RMS的精确软件时刻。
- `T_WakeUp`。
- `T_START_NM_TX`。
- 手机实际操作到ECU接收到本地唤醒事件的内部延迟。
- BLE进入Ready Sleep State的精确时刻。
- BLE进入Prepare Bus-Sleep State的精确时刻。
- BLE收发器真正进入Bus Sleep的精确时刻。
- NM Timeout内部timer的启动和到期时刻。
- Wait Bus Sleep内部timer的启动和到期时刻。
- BLE内部NetworkRequest或NetworkRelease调用时刻。
- 0x424停止只能证明外部Tx停止，不能独立区分RSS、PBSM和BSM。
- System Variable命令时刻不等于0x421实际CAN事件时刻；TC02和TC05使用0x421只读Observer记录实际总线参考点，但该参考点仍不能代表BLE ECU内部状态转换时刻。
- 仅通过CAN ID无法区分真实BLE 0x424与CANoe内部模拟的同ID报文。

## 14. 评审确认点

生成`BLE_NM_Test.can`前建议确认：

1. TC03人工Bluetooth刺激参考按键的最终键值。
2. TC04保持网络观察窗口和释放观察窗口的最终时长。
3. Additional quiet guard最终采用500ms还是1000ms。
4. TC01无样本结果使用`FAIL / NO SAMPLE`的最终Write格式。
5. 后续将哪个已Block的CAPL Prog替换为`BLE_NM_Test.can`。

已确认的第一版策略：

- TC02的Immediate帧数和间隔为观察项，不作为硬FAIL条件。
- TC03和TC05的Immediate 10帧及9个18～22ms间隔为HARD PASS/FAIL。
- TC01无0x424时输出`FAIL / NO SAMPLE`，不错误归类为字段检查失败。
- TC02和TC05以实际观察到的0x421作为有效触发参考点。
- 当前不需要新增System Variable。

## 15. 编译验证状态

**未经过 CANoe CAPL 编译验证**。
