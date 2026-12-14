# Remote 模块解耦与 Services 分层规划

2026-12-14 ｜ 设计规划 ｜ 范围：`zephyr_user` 框架侧（对齐 IMU 三层架构）

## 1. 对齐 IMU 的三层目标架构

参考已完成重构的 IMU 架构，将当前混杂在 `framework/modules/remotes/` 中的“纯协议解析”与“成品接收服务”拆分为两层：

```text
framework/
├── modules/
│   └── remotes/                   # 纯协议模块层（只关心帧格式、校验与字段解码）
│       ├── remote_types.hpp       # 纯协议公共类型：Channel、Mouse、Keyboard、归一化工具
│       ├── dr16/                  # Dr16 纯协议解码（OutputData、ValidateFrame、DecodeFrame）
│       ├── sbus/                  # Sbus 纯协议解码
│       ├── vt12/                  # Vt12 纯协议解码
│       └── vt13/                  # Vt13 纯协议解码
└── services/
    └── remotes/                   # 成品服务层（DUST_SVC_REMOTE）
        ├── remote.hpp / remote.cpp # Remote 服务（UART 收帧、自动探测、映射、KeyboardState、zbus 发布）
        └── mappers/               # 默认映射规则（OutputData → topic::remote_to::Message）
```

**核心边界**：
- **`modules/remotes/`**：零依赖 `topic/remote_to.hpp`、`UartDma`、`Thread`、`Remote` 以及 `.remote` 链接段注册。用户只选 `DUST_MOD_DEV_REMOTE_DR16` 时，传入一帧字节即可直接拿到 `dr16::OutputData`。
- **`services/remotes/`**：成品服务类 `remote::Remote`，负责串口收帧、协议探测/锁定/掉线恢复、`KeyboardState`、默认映射与 `topic/remote_to` 发布。**不在服务层用 `REGISTER_REMOTE` 隐式绑死协议，改由用户区显式注入需要的协议实例。**

---

## 2. 现状耦合点梳理

| 文件 | 当前问题 | 解耦后去向 |
|---|---|---|
| `modules/remotes/protocol_base.hpp` | `#include "remote_to.hpp"`；混杂了纯协议类型（`Mouse`、`Keyboard`、`normChannel`）与上层映射状态（`KeyboardState`） | 纯类型与归一化工具迁至 `modules/remotes/remote_types.hpp`（去掉 `remote_to.hpp`）；`KeyboardState` 移入 `services/remotes/` |
| `modules/remotes/{dr16,sbus,vt12,vt13}/*.hpp` | `OutputData` 直接使用 `topic::remote_to::Channel`；声明了 `FillOutputData(..., topic::remote_to::Message&)` | `OutputData` 改用 `remote_types.hpp` 的纯协议 `Channel`；移除 `remote_to.hpp` 与 `FillOutputData` 依赖 |
| `modules/remotes/{dr16,sbus,vt12,vt13}/*.cpp` | `#include "remote.hpp"`、继承 `RemoteProtocol`、调用 `REGISTER_REMOTE`、在 `Decode()` 内直接执行默认映射+弱符号覆盖+填入 `topic::remote_to::Message` | 纯解析逻辑留在 `modules/remotes/<proto>/`；默认映射与协议适配移入 `services/remotes/` |
| `modules/remotes/remote.{hpp,cpp}` | `Remote` 成品类放在 `modules/`；依赖 `.remote` linker section（`__remote_start` / `__remote_end`）隐式遍历协议 | 迁至 `framework/services/remotes/`；移除 `.remote` 链接段，改为外部显式注入协议列表（支持单协议与 AUTO 多协议探测） |
| `modules/Kconfig` & `CMakeLists.txt` | 选协议依赖 `DUST_MOD_DEV_REMOTE`（连带拉入 `UART_DMA` 和 `topic`） | `modules/Kconfig` 只保留纯协议开关 `DUST_MOD_DEV_REMOTE_{DR16,SBUS,VT12,VT13}`；`services/Kconfig` 新增 `DUST_SVC_REMOTE` |

---

## 3. 具体代码拆分方案

### 3.1 `modules/remotes/remote_types.hpp`

剥离 `remote_to.hpp`，只保留跨协议共用的纯数据结构与底层辅助：
- `struct Channel { float lx, ly, rx, ry, dial; }`（纯归一化摇杆值，与 `topic::remote_to::Channel` 解耦）
- `struct Mouse`、`union Keyboard`
- `normChannel()`、`normChannelInv()`
- 最小协议后端接口 `remote_dev::Protocol`（类似 `imu_dev::Source`）：
  ```cpp
  namespace remote_dev {
  class Protocol {
  public:
      virtual ~Protocol() = default;
      virtual const char* Name() const = 0;
      virtual uint16_t FrameSize() const = 0;
      virtual const uart_config& LineConfig() const = 0;
      virtual bool Validate(const uint8_t* buf, uint8_t len) const = 0;
      virtual bool Decode(const uint8_t* buf, uint8_t len) = 0; // 或输出到统一/各自快照
  };
  }
  ```

### 3.2 纯协议模块（以 DR16 为例）

- 提供独立的 `dr16::Dr16`（或静态纯函数 `ValidateFrame(buf, len)` / `DecodeFrame(buf, len, OutputData&)`）：
  - 不依赖 `UartDma`、`Thread`、`topic`、`KeyboardState`。
  - 只负责字节解包、符号扩展、开关合法范围检查与通道归一化，输出 `dr16::OutputData`。
  - 状态型协议（如带跨帧状态的协议）状态保存在协议实例自身成员中，不使用全局/静态变量。

### 3.3 `services/remotes/`（`DUST_SVC_REMOTE`）

- 将 `remote.hpp` / `remote.cpp` 迁入 `framework/services/remotes/`，同时把 `KeyboardState` 从 `protocol_base.hpp` 移过来。
- **去除 `REGISTER_REMOTE` 与 `.remote` 链接段**：
  - `Remote` 提供显式注入接口（例如 `AddProtocol(const ProtocolEntry&)` 或 `SetProtocols(span)`），由用户区决定参与工作的协议与探测优先级。
  - `Remote` 内部继续负责：UART DMA 接收、帧同步、AUTO 探测/锁定/超时解锁、调用默认映射（`DefaultFillOutputData`）+ 用户自定义覆盖（`Hook` 或映射回调）、发布 `topic::remote_to::Message`。
- **映射逻辑归位**：
  - 原先散落在 `dr16.cpp`、`sbus.cpp`、`vt12.cpp`、`vt13.cpp` 里的 `DefaultFillOutputData`、`FillOutputData`、`ValidateOutput` 全部迁到 `services/remotes/` 中，与底层帧解析彻底隔离。

---

## 4. Kconfig 与 CMake 拆分

1. **`framework/modules/Kconfig` & `CMakeLists.txt`**：
   - `DUST_MOD_DEV_REMOTE_DR16` / `SBUS` / `VT12` / `VT13`：独立编译对应协议 `.cpp`，**不 `select` `UART_DMA` 或 `DUST_TPC_REMOTE_TO`**，也不依赖 `DUST_SVC_REMOTE`。
2. **`framework/services/Kconfig` & `CMakeLists.txt`**：
   - `DUST_SVC_REMOTE`：`select DUST_COM_UART_DMA`、`select DUST_TPC_REMOTE_TO`，编译 `services/remotes/` 下的 `Remote` 与默认映射适配，**不强制 `select` 具体协议**（由用户工程按需选用）。

---

## 5. 建议实施顺序

1. **提取 `remote_types.hpp`**：剥离 `remote_to.hpp` 和 `KeyboardState`，消除头文件反向依赖。
2. **先拆 DR16 为样板**：将 `dr16` 改为纯协议解码（独立 `OutputData` + `ValidateFrame`/`DecodeFrame`），验证脱离 `Remote` 和 `topic` 可独立使用。
3. **迁移其余协议**：按同样方式剥离 `sbus`、`vt12`、`vt13` 中的 `RemoteProtocol`、`REGISTER_REMOTE` 和默认映射。
4. **建立 `services/remotes/`**：迁入 `Remote`、`KeyboardState` 与各协议默认映射，移除 `.remote` 链接段，改为外部显式注入。
5. **拆分 Kconfig / CMake 并同步 `framework/project`**：验证只开 `DUST_MOD_DEV_REMOTE_DR16` 独立可用，以及 `TRD_REMOTE` 开启 `DUST_SVC_REMOTE` 编译通过。
