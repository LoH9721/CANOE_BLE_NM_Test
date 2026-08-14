# BLE_NM_Test.can 第一版实现说明

## 1. 实现依据

- 批准基线：`BLE_NM_Test_Design.md`
- Manual stimulus marker key：`m`
- Additional quiet guard：`1000 ms`
- TC04 network hold observation：`3000 ms`
- TC04 release observation：`6500 ms`
- 目标运行环境：CANoe 12.0普通CAPL Program Node

本次实现没有重新设计测试架构。

## 2. A - 新建文件列表

| 文件 | 用途 |
|---|---|
| `BLE_NM_Test.can` | TC01～TC05异步BLE AUTOSAR NM测试程序 |
| `BLE_NM_Test_Implementation.md` | 实现内容、状态/timer和兼容风险说明 |

没有修改：

- `VIU_Sim.can`
- `VIU_Sim.vsysvar`
- `BLE_NM_Test_Design.md`
- DBC
- CANoe CFG
- CBF

## 3. 关键实现约束

- `BLE_NM_Test.can`没有CAN报文发送对象。
- 不调用CAPL CAN报文发送函数。
- 不创建0x421发送timer或第二套peer NM状态机。
- 0x421仅由唯一的`on message 0x421`只读观察。
- 0x424仅由唯一的`on message 0x424`监听、解析和统计。
- 0x421仍由`VIU_Sim.can`通过现有`nm::peer*`System Variable发送。
- 使用键盘`1`～`5`启动TC01～TC05。
- 使用`x`中止当前TC。
- 使用`m`记录TC03外部Bluetooth刺激参考时刻。
- PASS、FAIL和ABORT都先经过公共Cleanup，再输出最终Verdict。
- Test Mode在Cleanup后保持为1，防止VIU恢复普通模式主动唤醒。

## 4. B - 主要函数

| 函数 | 作用 |
|---|---|
| `cancelAllTestTimers()` | 取消测试工作流全部timer |
| `clearImmediateStats()` | 清除Immediate Armed/Started、帧数和间隔 |
| `clearRx424Stats()` | 清除统一0x424接收统计 |
| `clearTestStats()` | 清除当前TC所有运行数据 |
| `writeTcStart()` | 输出TC名称及START |
| `writeFinalVerdict()` | Cleanup完成后输出PASS/FAIL/ABORT |
| `startCleanup()` | 停止timer并异步复位全部peer控制变量 |
| `failTest()` | 输出Reason、Expected、Actual并进入Cleanup |
| `base424IsValid()` | 公共检查DLC、SourceNodeID和Reserved |
| `startTestTimeout()` | 启动每个TC的硬超时 |
| `beginQuietBase()` | 启动约5500ms基础Quiet等待 |
| `beginTcBody()` | Init完成后进入TC专用流程 |
| `startTc()` | 单TC互斥启动及异步peer reset |
| `startHardImmediate()` | 将有效首帧定义为Immediate Frame #1 |
| `processHardImmediate()` | 执行10帧、9个interval和第11帧guard硬判 |
| `triggerTc05Rmr()` | 通过System Variable请求单帧RMR刺激 |

## 5. 主要事件入口

| 事件 | 作用 |
|---|---|
| `on start` | 初始化Runner并输出按键帮助 |
| `on key '1'..'5'` | 启动TC01～TC05 |
| `on key 'x'` | 请求中止，执行Cleanup后输出ABORT |
| `on key 'm'` | 记录TC03人工刺激参考点 |
| `on message 0x421` | 只读观察真实peer NM及RMR触发帧 |
| `on message 0x424` | 统一监听真实BLE NM并分发给当前状态 |

## 6. 主要状态

- `ST_IDLE`
- `ST_WAIT_RESET_ACK`
- `ST_WAIT_QUIET_BASE`
- `ST_QUIET_GUARD`
- `ST_WAIT_PEER_421`
- `ST_WAIT_FIRST_424`
- `ST_OBSERVE_TC02`
- `ST_WAIT_MANUAL_WAKE`
- `ST_WAIT_NORMAL`
- `ST_WAIT_RMR_421`
- `ST_IMMEDIATE_ARMED`
- `ST_COLLECT_IMMEDIATE`
- `ST_IMMEDIATE_GUARD`
- `ST_TC04_HOLD`
- `ST_TC04_RELEASE`
- `ST_WAIT_CLEANUP_ACK`

Runner使用`g_activeTc`保证一次只运行一个TC。

## 7. Timer

| Timer | 用途 |
|---|---|
| `g_testTimeoutTimer` | TC硬超时，防止无限等待 |
| `g_stepTimer` | Init/Cleanup reset确认及TC05 RMR控制分离 |
| `g_quietTimer` | 5500ms基础Quiet及1000ms additional guard |
| `g_observationTimer` | TC02、TC04 hold/release观察窗口 |
| `g_manualWakeTimer` | TC03等待人工Bluetooth唤醒 |
| `g_immediateGapTimer` | Immediate下一帧超时和独立第11帧guard |
| `g_responseTimer` | 等待实际0x421或BLE 0x424响应 |

以上timer全部用于测试控制、超时和统计，没有任何timer发送0x421。

## 8. TC实现摘要

### TC01

- 纯监听BLE NM基础字段。
- 不负责唤醒BLE。
- 检查DLC=8、SourceNodeID=0x24、Reserved=0。
- 没有样本时输出`FAIL / NO SAMPLE`语义，不归类为字段错误。

### TC02

- 完成5500ms基础Quiet和1000ms additional guard。
- 使用`peerSendOnceCmd`请求VIU发送一帧0x421。
- 只有实际观察到0x421后才等待BLE响应。
- 输出实际0x421时间戳、首帧0x424时间戳及二者delta。
- Immediate帧数和间隔完整统计，但不作为第一版硬FAIL条件。

### TC03

- Quiet完成后提示操作者连接手机。
- `m`记录人工外部刺激参考点。
- 有效首帧必须满足DLC=8、Source=0x24、AWB=1、RepeatSts=1、Reserved=0。
- 首帧作为Immediate #1。
- 10帧、9个18～22ms间隔及独立第11帧guard均为硬判。
- 人工刺激delta不宣称为内部`T_WakeUp`或`T_START_NM_TX`。

### TC04

- 通过`peerNmEnable=1`和500ms周期保持外部网络需求。
- Hold观察窗口固定3000ms。
- 停止peer后进行6500ms release观察。
- 只判断外部0x424持续/静默行为，不宣称准确识别RSS、PBSM或BSM。

### TC05

- 先建立RepeatSts=0和450～550ms周期的正常网络活动前置条件。
- 暂停周期peer并请求一帧RMR=1的0x421。
- 只有实际Observer看到RMR=1的0x421后才Armed。
- 等待本次触发后的RepeatSts 0到1转换，转换首帧作为Immediate #1。
- `peerSendOnceCmd`清零后清除RMR，等待10ms再恢复周期peer。
- 10帧、9个18～22ms间隔及独立第11帧guard均为硬判。

## 9. Immediate Off-by-one防护

- 有效首帧直接设置`immediateCount=1`。
- Frame #2～#10只在收到并通过18～22ms检查后递增。
- 10帧对应`immediateIntervalCount=9`。
- Frame #10后进入独立`ST_IMMEDIATE_GUARD`。
- 22ms以内出现下一帧时判为第11帧。
- 约23ms guard正常到期后，确认没有额外Immediate帧。
- TC02使用独立的非硬判观察统计，不调用硬判结束逻辑。

## 10. C - CANoe 12 CAPL编译兼容风险

以下位置需要在用户的CANoe 12环境中实际编译确认：

1. `timeNow()`返回类型和单位
   - 实现按历史CAPL接口的10μs tick处理。
   - 若目标配置的接口表现不同，需要调整时间换算，但不能改变判定窗口含义。

2. 普通CAPL Program Node中的数值报文handler
   - 使用`on message 0x421`和`on message 0x424`。
   - 需要确认额外CAPL Prog已连接到正确BCAN网络并能收到同一CANoe配置内VIU_B发出的0x421。

3. `this.byte()`、`this.dlc`
   - 使用原始字节解析，避免DBC符号可见性问题。
   - 仍需由CAPL Compiler确认当前Program Node上下文支持这些selector。

4. System Variable直接访问
   - 使用`@sysvar::nm::*`语法。
   - 需要确保CANoe CFG已经加载现有`VIU_Sim.vsysvar`中的全部变量。

5. `const long`和整数表达式
   - 时间阈值使用`long`。
   - 需要确认CANoe 12编译器对常量乘法和`write()`参数类型的接受情况。

6. `write()`格式化
   - 使用`%d`、`%02d`和`%02X`。
   - 未使用复杂64位格式符或浮点格式。

7. 中文UTF-8输出
   - 文件首行使用`/*@!Encoding:65001*/`。
   - 仍需确认当前CANoe工程和Write Window的编码显示。

8. 多Program Node消息可见性
   - 测试设计依赖测试Program Node可以观察`VIU_Sim.can`实际发出的0x421。
   - 如果节点连接、通道或消息方向过滤不正确，TC02/TC05会按设计超时FAIL。

9. System Variable事件调度顺序
   - 实现没有在写命令的同一语句序列中假设命令已自动清零。
   - 使用timer轮询确认，但实际调度顺序仍需在CANoe中验证。

10. Timer分辨率和同一时刻事件顺序
    - Immediate guard使用23ms timer验证22ms上限后的额外帧。
    - 边界附近报文与timer的事件先后顺序需要通过实际Trace确认。

11. `return`在CAPL事件处理器中的使用
    - 实现通过早返回保持状态分支互斥。
    - 属于常见CAPL写法，但仍列为编译器实际确认点。

12. 代码规模
    - 第一版集中实现完整异步Runner和详细Write输出。
    - 需要确认目标CANoe 12 CAPL Compiler没有局部资源或程序大小限制。

## 11. 静态检查结果

- 0x421 handler数量：1。
- 0x424 handler数量：1。
- 测试按键：`1`、`2`、`3`、`4`、`5`、`x`、`m`。
- 声明的所有测试timer均有对应handler。
- System Variable引用仅使用批准的7个变量。
- 未创建`BLE_NM_Test.can`之外的CAN发送源。
- 当前不需要新增System Variable。

## 12. D - 编译验证状态

**未经过CANoe CAPL编译验证**。

当前环境没有调用CANoe CAPL Compiler，因此不能声称编译成功。
