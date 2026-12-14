# IMU 底层解耦与 Builder 配置重构规划

2026-12-14 ｜ 设计规划 ｜ 范围：`zephyr_user` 框架侧（暂不涉及用户区）

## 1. 重构目标与核心原则

当前 `framework/modules/imu/` 中，具体芯片驱动（`icm42688p`、`bmi088`）与上层应用管理（`ImuManager`）、校准持久化（Flash 读写）、自动注册机制深度耦合。本次重构聚焦于**框架侧代码解耦**，核心原则如下：

1. **底层只干底层的活**：
   - 芯片驱动只负责：SPI/总线初始化与读写、器件复位与 ID 校验、寄存器配置、原始数据读取（`ReadRaw`）以及基于当前量程的物理量换算（`ConvertAccel` / `ConvertGyro` / `ConvertTemperature`）。
   - **严禁底层出现**：`EXEC_FLASH_READ` / `EXEC_FLASH_WRITE`、`partition.hpp`、`w25q128.hpp`、`LateInit()`、零偏/比例校准（`ImuOffsetData`、`ImuScaleData`、`Calibrate()`、`SetOffset()`）、`REGISTER_IMU` 以及反向 `#include "imu.hpp"`。
2. **消除硬编码，引入 Builder 模式配置**：
   - 不再在驱动内部硬编码 `DT_ALIAS(imu_spi)` / `DT_ALIAS(bmi088_accel)` 或固定死 `constexpr RegConfig kInitConfig[]`（如固定 1000Hz / 800Hz ODR、固定量程）。
   - 通过 **Builder 模式** 允许调用方按需配置 SPI 设备、采样率（ODR）、量程（Range）、滤波器等参数；未显式配置的项保留合理默认值。
   - 物理量换算灵敏度（如 `kSens16g`、`kSens2000Dps`）需与 Builder 配置的量程联动，避免改了量程寄存器但换算系数仍写死的问题。
3. **上层职责归位**：
   - `CalibSource`（零偏校准、比例修正、Flash 读写）、`LateInit()`、`REGISTER_IMU` 以及 `ImuManager` 全部留在 `framework/modules/imu/`，通过**组合（持有底层驱动实例）**而非**继承**的方式复用底层能力。

---

## 2. 现状耦合点梳理

| 文件 | 当前问题 | 解耦后去向 |
|---|---|---|
| `framework/modules/imu/devices/imu_device_layer.hpp` | `Source` 与 `CalibSource` 混杂了 `LateInit()`、`Calibrate()`、`SetOffset()` 以及 `EXEC_FLASH_WRITE`、`partition.hpp`、`w25q128.hpp` | 保留在 `modules/imu/` 作为默认应用层的校准与数据源抽象；底层驱动不再包含或继承它 |
| `framework/modules/imu/devices/icm42688p/icm42688p.{hpp,cpp}` | 继承 `CalibSource`，反向 `#include "imu.hpp"` 并执行 `REGISTER_IMU`；`Init()` 硬编码 `DT_ALIAS(imu_spi)` 与 `kInitConfig[]`；换算系数写死 | 纯驱动迁至 `framework/drivers/device/imu/icm42688p/`，提供 `Config` + `Builder`；注册与校准留在 `modules/imu/` 适配层 |
| `framework/modules/imu/devices/bmi088/bmi088.{hpp,cpp}` | 继承 `CalibSource`，反向 `#include "imu.hpp"`、包含 `partition.hpp`/`w25q128.hpp`；构造函数硬编码 `DT_ALIAS(bmi088_accel/gyro)` 与 `kAccelConfig[]`/`kGyroConfig[]` | 纯驱动迁至 `framework/drivers/device/imu/bmi088/`，提供 `Config` + `Builder`；注册与校准留在 `modules/imu/` 适配层 |
| `framework/modules/Kconfig` & `CMakeLists.txt` | 选芯片即强制依赖完整 IMU 模块与默认注册 | 拆分为“底层驱动选项”与“默认 IMU 模块注册选项” |

---

## 3. 目标目录结构与依赖方向

```text
framework/
├── drivers/
│   └── device/
│       └── imu/
│           ├── imu_types.hpp          # 纯底层公共类型：RawSample、ImuSample（无校准/无dt/无Flash）
│           ├── icm42688p/
│           │   ├── icm42688p.hpp      # Icm42688p 类、Config、Builder
│           │   ├── icm42688p.cpp
│           │   └── icm42688p_reg.hpp
│           └── bmi088/
│               ├── bmi088.hpp         # Bmi088 类、Config、Builder
│               ├── bmi088.cpp
│               └── bmi088_reg.hpp
└── modules/
    └── imu/
        ├── imu_device_layer.hpp       # Source、CalibSource（含 SetOffset / Calibrate / Flash 读写）
        ├── adapters/                  # 默认应用适配层（组合底层驱动 + 继承 CalibSource + REGISTER_IMU）
        │   ├── icm42688p_source.cpp
        │   └── bmi088_source.cpp
        └── drivers/
            ├── imu.hpp / imu.cpp      # ImuManager（保持现有上层行为）
            ├── heater.hpp / heater.cpp
            └── processor.hpp / processor.cpp
```

**依赖方向（单向）**：
- `drivers/device/imu/*` $\rightarrow$ 仅依赖 `spi.hpp`、`log.hpp`、Zephyr 内核/SPI 驱动。**零依赖** `modules/imu/`、`partition.hpp`、`w25q128.hpp`、`topic/`。
- `modules/imu/adapters/*` $\rightarrow$ 依赖 `drivers/device/imu/*` + `imu_device_layer.hpp` + `imu.hpp`。

---

## 4. 底层驱动与 Builder 配置设计

### 4.1 公共底层数据类型（`imu_types.hpp`）

底层只输出未经过上层零偏/比例修正的原始计数或纯物理量：

```cpp
namespace imu_dev {

struct RawSample {
    int16_t accel[3] = {0, 0, 0};
    int16_t gyro[3]  = {0, 0, 0};
    int16_t temp     = 0;
};

struct PhysicalSample {
    float gyro[3]  = {0.0f, 0.0f, 0.0f};   // rad/s
    float accel[3] = {0.0f, 0.0f, 0.0f};   // m/s^2
    float temp     = 0.0f;                 // degC
};

} // namespace imu_dev
```

### 4.2 ICM42688P Builder 设计示例

将原本写死的 `kInitConfig[]` 拆解为“固定基础配置”与“可配参数（ODR、量程、滤波、SPI）”，由 `Builder` 组装 `Config`：

```cpp
namespace icm42688p {

enum class AccelRange : uint8_t { G2, G4, G8, G16 };
enum class GyroRange  : uint8_t { Dps250, Dps500, Dps1000, Dps2000 };
enum class Odr        : uint8_t { Hz12_5, Hz25, Hz50, Hz100, Hz200, Hz500, Hz1000, Hz2000, Hz4000, Hz8000 };

struct Config {
    const struct spi_dt_spec* spi = nullptr;
    AccelRange accel_range = AccelRange::G16;
    GyroRange  gyro_range  = GyroRange::Dps2000;
    Odr        accel_odr   = Odr::Hz1000;
    Odr        gyro_odr    = Odr::Hz1000;
    // 可按需扩展 LPF/HPF 等配置
};

class Icm42688p {
public:
    class Builder {
    public:
        Builder& Spi(const struct spi_dt_spec* spi) { cfg_.spi = spi; return *this; }
        Builder& AccelRange(icm42688p::AccelRange r) { cfg_.accel_range = r; return *this; }
        Builder& GyroRange(icm42688p::GyroRange r)   { cfg_.gyro_range  = r; return *this; }
        Builder& AccelOdr(Odr odr)                   { cfg_.accel_odr   = odr; return *this; }
        Builder& GyroOdr(Odr odr)                    { cfg_.gyro_odr    = odr; return *this; }
        Icm42688p Build() const { return Icm42688p(cfg_); }
    private:
        Config cfg_{};
    };

    explicit Icm42688p(const Config& cfg);

    bool Init();
    bool ReadRaw(imu_dev::RawSample& raw);
    bool Read(imu_dev::PhysicalSample& sample);
    Error LastError() const { return last_error_; }
};

} // namespace icm42688p
```

**关键实现细节**：
- `Init()` 中根据 `cfg_.accel_range`、`cfg_.gyro_range`、`cfg_.accel_odr`、`cfg_.gyro_odr` 映射为对应寄存器值写入芯片，不再依赖全局 `constexpr kInitConfig[]`。
- 构造函数或 `Init()` 根据 `cfg_.accel_range` / `cfg_.gyro_range` 计算并缓存 `accel_sens_` 与 `gyro_sens_`，`Read(PhysicalSample&)` 直接使用缓存的灵敏度换算。
- 如果 `cfg_.spi == nullptr`，`Init()` 直接返回 `false` 并置 `Error::DeviceNotReady`，不再在底层偷偷调用 `DT_ALIAS(imu_spi)`。

### 4.3 BMI088 Builder 设计示例

与 ICM42688P 对称，提供 `AccelSpi`、`GyroSpi`、量程与 ODR/带宽配置：

```cpp
namespace bmi088 {

struct Config {
    const struct spi_dt_spec* accel_spi = nullptr;
    const struct spi_dt_spec* gyro_spi  = nullptr;
    // accel_range, gyro_range, accel_odr, gyro_bw 等
};

class Bmi088 {
public:
    class Builder {
    public:
        Builder& AccelSpi(const struct spi_dt_spec* spi) { cfg_.accel_spi = spi; return *this; }
        Builder& GyroSpi(const struct spi_dt_spec* spi)  { cfg_.gyro_spi  = spi; return *this; }
        // 量程、ODR 配置方法...
        Bmi088 Build() const { return Bmi088(cfg_); }
    private:
        Config cfg_{};
    };

    explicit Bmi088(const Config& cfg);
    bool Init();
    bool ReadRaw(imu_dev::RawSample& raw);
    bool Read(imu_dev::PhysicalSample& sample);
    Error LastError() const { return last_error_; }
};

} // namespace bmi088
```

---

## 5. 上层适配层设计（`modules/imu/adapters/`）

为了让现有的 `ImuManager` 和默认工程无缝工作，在 `modules/imu/adapters/` 中提供薄适配类，**组合**底层驱动并**继承** `CalibSource`：

```cpp
// modules/imu/adapters/icm42688p_source.cpp 示意
class Icm42688pSource final : public CalibSource {
public:
    Icm42688pSource()
        : dev_(icm42688p::Icm42688p::Builder()
                   .Spi(&GetDefaultSpiSpec())
                   .AccelOdr(icm42688p::Odr::Hz1000)
                   .GyroOdr(icm42688p::Odr::Hz1000)
                   .Build()) {}

    bool Init() override { return dev_.Init(); }
    bool LateInit() override {
        // 原来的 EXEC_FLASH_READ 与偏置加载逻辑放在这里
        return LoadCalibFromFlash();
    }
    bool ReadRaw(ImuRawSample& raw) override { ... }
    // ConvertAccel / ConvertGyro / ConvertTemperature 委托给 dev_ 或复用物理量输出
};

REGISTER_IMU("icm42688p", &icm42688p_source);
```

这样：
- **默认工程 / `ImuManager`**：行为、Flash 校准读写、`LateInit()`、`.imu` 段注册完全保持不变。
- **独立使用底层**：调用方只需包含 `drivers/device/imu/icm42688p/icm42688p.hpp`，用 `Builder` 传入自己的 SPI 和频率即可直接 `Init()` + `Read()`，完全不引入 `CalibSource`、Flash、`ImuManager` 或 `.imu` 注册段。

---

## 6. Kconfig 与 CMake 拆分方案

1. **底层驱动选项**（位于 `framework/drivers/device/imu/Kconfig` & `CMakeLists.txt`）：
   - `DUST_DEV_IMU_ICM42688P`：仅编译 `drivers/device/imu/icm42688p/icm42688p.cpp`，不依赖 `modules/imu`。
   - `DUST_DEV_IMU_BMI088`：仅编译 `drivers/device/imu/bmi088/bmi088.cpp`，不依赖 `modules/imu`。
2. **默认模块选项**（位于 `framework/modules/Kconfig` & `CMakeLists.txt`）：
   - 保留原 `DUST_MOD_DEV_IMU_ICM42688P` / `DUST_MOD_DEV_IMU_BMI088`，`select` 对应的底层驱动选项，并编译 `modules/imu/adapters/*_source.cpp` 完成 `CalibSource` 适配与 `REGISTER_IMU`。

---

## 7. 实施步骤（仅框架侧）

1. **建立纯底层目录与公共类型**：创建 `framework/drivers/device/imu/imu_types.hpp`。
2. **迁移并改造 `Icm42688p`**：剥离 `CalibSource`、`imu.hpp`、`REGISTER_IMU`、硬编码 `DT_ALIAS` 和固定寄存器表；实现 `Config` 与 `Builder`，联动量程与灵敏度换算。
3. **迁移并改造 `Bmi088`**：按同样方式剥离上层依赖，实现 `Config` 与 `Builder`。
4. **建立 `modules/imu/adapters/`**：将原 `LateInit()`（`EXEC_FLASH_READ`）和 `REGISTER_IMU` 移入适配层，保持 `ImuManager` 兼容。
5. **拆分 Kconfig / CMakeLists.txt**：验证仅开启 `DUST_DEV_IMU_ICM42688P` 时能独立编译且链接产物中不含 `ImuManager`、Flash 分区及 `.imu` 注册段。
