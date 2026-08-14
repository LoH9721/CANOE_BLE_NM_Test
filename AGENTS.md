# 仓库协作规则

当前进度、验证结论和继续点以 `PROJECT_HANDOFF.md` 为入口。

## 需求输入

- `00_Input/`是项目需求输入目录；其中原始规范和通信矩阵原则上只读，不随意修改。
- 测试需求必须同时考虑原始规范、项目通信矩阵和`00_Input/BLE_NM_Project_Rules.md`中的人工确认规则。
- `BLE_NM_Project_Rules.md`只保存项目确认后的解释、裁剪和输入约束；不得把项目规则冒充规范或矩阵原文。
- `BLE_NM_Test_Design.md`是TC01～TC05的测试设计基线，但TC01～TC05不代表完整BLE AUTOSAR NM测试范围。
- 后续完整测试范围必须重新从`00_Input/`梳理；不得仅从现有代码反推，也不得自行发明、编号或实现未确认的测试需求。

## 稳定边界

- 本工程目标环境为 CANoe 12；CAPL 应使用普通 Program Node 可兼容的基础语法，并保留 `/*@!Encoding:65001*/` 编码声明。
- `VIU_Sim.can` 是唯一的 0x421 发送源。`BLE_NM_Test.can` 只能只读观察 0x421/0x424，并通过现有 `nm::peer*` System Variable 控制 VIU。
- 不得在测试程序中新增第二套 peer NM 发送 timer、报文对象或状态机。
- 不随意新增 System Variable；确有需要时先说明用途、影响范围及 CFG/VSYSVAR 同步要求并获得确认。
- 不修改 DBC、CFG、CBF 或非目标业务功能，除非任务明确授权。

## 修改与验证

- 修改前检查 `git status` 和相关 diff，识别并保留用户已有改动。
- 优先采用满足目标的最小修改，避免无关重构和格式化。
- 修改后复查实际 diff，并执行可用的静态检查。
- 只有在 CANoe 中实际调用 CAPL Compiler 且成功时，才能声明编译通过；否则明确说明未经过 CANoe CAPL 编译验证。
