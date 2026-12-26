# 双轮车引脚分配与装配检查

对应固件 `4985818` 的 `src/main.c`、`src/board.syscfg` 和本地生成的 `ti_msp_dl_config.h`。原有 hardware/GPIO.md 与 pincheck.syscfg 是早期规划。此版保留实测灰度、UART0 和调试脚。扩展功能为硬件规划，尚未在实物联调。

## 接线与启动

- J1 第 1、2 脚为 5 V 和 GND，第 3～10 脚经 U6 对应 QTI1～8。GPIO 侧为 3.3 V 逻辑。按车头朝上、顶视图左到右编号。
- **JP2** 为新增 1×2、2.54 mm 跳帽。1 脚来自 U6.9，2 脚接 U1.15。使用全部八路时合上。PA18 也可能在复位时触发引导程序。首次启动及烧录时拔下 JP2 隔离灰度，启动后再接通。断开时第 5 路无效。自动复位前应分别验证灰度 5 高低电平下能否正常启动。见 [TI 引导程序说明](https://www.ti.com/lit/an/slaae88d/slaae88d.pdf)。
- 当前 `ENABLE_MPU6050_INIT=0`。启用前需将软件 I²C 时钟移至 PA2（PINCM7），保留 PA22 数据线。旧代码在 PA21 驱动 SCL 会与 U6 的 QTI8 输出冲突。已提供[独立补丁](imu-pa2.patch)，可在固件仓库用 git apply 应用，未修改 main.c 或自动启用 IMU。
- UART0 从金手指焊至 J7，PA10 TX、PA11 RX。J6 接收支路 R1 默认不装，使用外部串口接收前核对板载 CH340。OLED 需确认上拉到 3.3 V。
- [TI 校验配置](check.syscfg) 仅用于检查候选管脚复用，不能代替固件正式配置。左、右电流分别用 ADC0.2、ADC0.3，电压用 ADC0.6。OLED 使用 I2C1，PWM 预留 TIMG0。按键、方向、休眠、声光和编码器使用 GPIO。

## 核心板 40 针

|U1 脚号|核心板|旧网络|新网络|
|---|---|---|---|
|1|GND|GND|GND|
|2|GND|GND|GND|
|3|3V3|3V3|3V3|
|4|PA27|ENC_LB|ENC_LB|
|5|PA26|ENC_LA|ENC_LA|
|6|PA25|ENC_RB|SO_L|
|7|PA24|ENC_RA|SO_R|
|8|PA23|K1_N|K1_N|
|9|PB24|SLP_CMD|SLP_CMD|
|10|PB20|BUZ|VBAT_S|
|11|PA22|IMU_SDA|IMU_SDA|
|12|PA21|IMU_SCL|S8|
|13|PB19|SO_R|S7|
|14|PB18|VBAT_S|S6|
|15|PA18|NC|QTI5_BOOT|
|16|PA17|SO_L|S4|
|17|PA16|OLED_SDA|S3|
|18|PA15|OLED_SCL|S2|
|19|PA14|nFAULT|S1|
|20|5V|CORE5|CORE5|
|21|PA0|K4_N|K4_N|
|22|PA1|NC|NC|
|23|PA28|K2_N|K2_N|
|24|NRST|NC|NC|
|25|PA31|K3_N|K3_N|
|26|PA2|S1|IMU_SCL|
|27|PA7|S2|nFAULT|
|28|PB2|S3|OLED_SCL|
|29|PB3|S4|OLED_SDA|
|30|PA8|S5|BUZ|
|31|PA9|S6|NC|
|32|PB6|S7|ENC_RA|
|33|PB7|S8|ENC_RB|
|34|PB8|DIR_L|DIR_L|
|35|PB9|DIR_R|DIR_R|
|36|PA12|PWM_L|PWM_L|
|37|PA13|PWM_R|PWM_R|
|38|5V|CORE5|CORE5|
|39|GND|GND|GND|
|40|3V3|3V3|3V3|
