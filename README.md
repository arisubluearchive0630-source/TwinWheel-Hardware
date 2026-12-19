# TwinWheel 双轮车控制母板

嘉立创 EDA 专业版文件夹工程，当前为 **V04 协作草案，暂缓投板**。主控为亚博 MSPM0G3507 核心板，左右电机各用一套 DRV8701E 驱动。

## 模块位置

从元件面看，J1 朝车头，核心板 USB 口朝右。浅绿色文字对应新增的顶层中文丝印。下图按 PCB 坐标绘制，仅用于定位，焊盘外形和字体以 EDA 为准。

![V04 模块位置顶视图](docs/V04-top.png)

J2、J3 接左右编码器，M1、M2 接左右电机。J5 接显示屏，J6 接外部串口，J7 为核心板串口焊接点。U2 左端方焊盘为 1 脚 VCC。

## 打开工程

获得仓库访问权限后，首次使用时克隆整个工程。

```sh
git clone https://github.com/arisubluearchive0630-source/TwinWheel-Hardware.git
cd TwinWheel-Hardware
```

在嘉立创 EDA 专业版中打开根目录的 `TwinWheel_V04.eprj3`，保留 `pcb/` 和 `sch/` 的相对路径。原工程保存版本为 4.1.126。

| 文件 | 用途 |
| --- | --- |
| `pcb/V04.epcb2` | 四层 PCB、封装及布线 |
| `sch/TwinWheel/V04.esch2` | 原理图与内嵌器件数据 |
| `sch/TwinWheel/TwinWheel.ecfg` | 原理图配置 |
| [工程说明](eprj3-intro.md) | 装配方向、供电及上电核验 |

## 团队协作

1. 开工前在团队里说明准备改动的范围。尽量由一人负责同一时间段内的 PCB 布线，其他人可审核原理图、核实器件尺寸或整理文档。
2. 关闭编辑器，确认本地改动已保存并提交。切回 `main` 更新工程，按任务创建分支。下面以检查 IMU 封装为例。

   ```sh
   git switch main
   git pull --ff-only
   git switch -c hardware/imu-fit
   ```

3. 在 EDA 内修改并保存，关闭工程后检查 `git status`。涉及封装时，同时核对原理图与 PCB。只暂存这次任务相关的文件。

   ```sh
   git add -- TwinWheel_V04.eprj3 pcb/V04.epcb2 sch/TwinWheel/V04.esch2 sch/TwinWheel/TwinWheel.ecfg
   git diff --cached --stat
   git commit -m "核对 IMU 排母封装和丝印"
   git push -u origin HEAD
   ```

4. 在 GitHub 发起 Pull Request，说明改动的位号、尺寸、针序和检查结果，附上受影响区域截图。由队友复核后合并。

工程文件保留原始字节格式。两人同时修改同一设计文件时，Git 会提示冲突。请保留双方分支，在最新设计上用 EDA 重做冲突部分，避免手工拼接文件内部记录。

## 本版待核验

- U1 按 15.24 mm 排距设计。用实物试插两根 1×20 排母，检查板下净高和 USB 插拔空间。
- U2 使用 1×8 排母。确认弯针模块竖放、X 轴朝上时，VCC 对准左端的 1 脚方焊盘。
- 投板前在 EDA 重铺铜，复查 ERC、DRC、飞线及实物安装。由同一提交导出 BOM、线序表和制板文件，在发布记录中注明提交号。
