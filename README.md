# Standard 机器人 URDF 模型

`bw_std_description` 是一个 ROS 2 URDF 描述包，包根目录即本仓库根目录，用于在 RViz2 中加载和查看 Standard 机器人的不同形态。项目当前提供 std_auto 运行时模型和 std_v1-std_v6 六种显示模型，并通过 `joint_state_publisher_gui` 的滑动条控制模型中可运动的关节。

## v1 整机

本分支默认加载 `urdf/std_v1.urdf`，网格位于 `meshes/v1/`。在仓库根目录用 Bash 运行以下命令，即可在 ROS 2 Humble 中查看模型。

```bash
source /opt/ros/humble/setup.bash
colcon build --packages-select bw_std_description --symlink-install
source install/setup.bash
ros2 launch bw_std_description display.launch.py robot_model:=std_v1
```

整机有 24 个可动关节，其中 22 个可独立调节，另有两个夹爪从动关节。独立关节的名称和顺序见 `config/joint_names_std_v1.yaml`。原有的 `joint_names_std.yaml` 对应 `std_auto`。

| 部位 | v1 约定 |
| --- | --- |
| 底盘 | `base_footprint` 位于轮底平面，`base_link` 高于该平面 0.2235 m。 |
| 升降轴 | `C_joint` 沿 +Z 移动，范围为 −0.45 至 +0.175 m。 |
| 双臂 | 左右臂 J1 至 J7 的局部正轴依次为 +Y、+X、+Z、+Y、+X、+Y、+Z。J2 左侧为 −0.142 至 2.077 rad，右侧为 −2.077 至 0.142 rad。 |
| 头部 | 沿用仓库的轴编号，`H_Degree1_joint` 绕 Z 轴，`H_Degree3_joint` 绕 Y 轴。此型号没有绕 X 轴的头部关节。 |
| 平行夹爪 | 每侧只调节 `Degree8_joint`，`Degree9_joint` 通过 `mimic` 跟随。主动指位置为 0 时开口约 92 mm，增至 0.046 m 时闭合。左右从动关节的倍率分别为 +1 和 −1。 |

## 目录结构

```text
bw_std_description/               # 仓库根目录即 ROS 2 包根目录
├── README.md                     # 项目说明文档
├── CMakeLists.txt                # CMake 构建和资源安装配置
├── package.xml                   # ROS 2 包信息及运行依赖
├── .gitignore                    # Git 忽略规则
├── config/
│   ├── joint_names_std.yaml      # std_auto 关节名称
│   └── joint_names_std_v1.yaml   # v1 独立关节名称
├── rviz/
│   └── std.rviz                  # RViz2 显示配置
├── launch/
│   ├── display.launch.py         # 启动 URDF、关节控制 GUI 和 RViz2
│   └── gazebo.launch.py          # Gazebo 启动文件
├── urdf/
│   ├── std_auto.urdf             # 运行时模型和 v2 的生成源
│   ├── std_v1.urdf               # 单独维护的 v1 整机
│   ├── std_v2.urdf               # v2 双臂形态
│   ├── std_v3.urdf               # v3 巡检形态
│   ├── std_v4.urdf               # v4 工程形态
│   ├── std_v5.urdf               # v5 单臂形态
│   ├── std_v6.urdf               # v6 底盘形态
│   └── std_source.csv            # SolidWorks 导出源表，生成脚本不读取
├── meshes/
│   ├── v1/ ... v6/               # 各形态独立使用的 STL 模型文件
│   └── ...                       # URDF 生成过程中使用的基础 mesh
└── scripts/
    └── generate_std_urdf_variants.py # 生成和更新各形态 URDF/mesh
```

其中，日常使用主要涉及 `urdf/`、`meshes/`、`launch/`、`rviz/` 和 `config/`。当前目录为未编译的源码状态，不包含 `colcon` 编译产物。执行 `colcon build` 后，包根目录会自动生成：

```text
build/                          # colcon 编译中间文件
install/                        # 编译后的安装空间
log/                            # colcon 编译日志
```

## 模型形态

| `robot_model` | 形态 | 说明 |
| --- | --- | --- |
| `std_auto` | 运行时 | 完整运动学契约，供上层控制与硬件形态探测使用 |
| `std_v1` | 整体形态 | 完整机器人模型 |
| `std_v2` | 双臂形态 | 双机械臂形态 |
| `std_v3` | 巡检形态 | 巡检机器人形态 |
| `std_v4` | 工程形态 | 工程机器人形态 |
| `std_v5` | 单臂形态 | 单机械臂形态 |
| `std_v6` | 底盘形态 | 单独的底盘模型 |

## 坐标系与单位规范 (REP 103)

新增或修改模型时, 遵循 [REP 103: Standard Units of Measure and Coordinate Conventions](https://www.ros.org/reps/rep-0103.html). 将以下约定用于模型维护和 ROS 接口接入, 不将本节视为现有模型已逐项通过合规验证的声明.

### 单位与轴向

- 使用 SI 单位: 长度和移动关节位移用 m, 角度和旋转关节位置用 rad, 质量用 kg, 时间用 s; 线速度用 m/s, 角速度用 rad/s, 转动惯量用 kg·m².
- 所有坐标系必须为右手系. 机体参考坐标系采用 X 向前, Y 向左, Z 向上; 左右方向以机器人自身为准, 不以观察者视角为准.
- 区分机体参考坐标系与关节局部坐标系. 局部坐标系随运动链旋转, 不要求每个关节的轴始终与机体轴平行; 左右臂均保持右手系, 不使用负缩放或单轴镜像构造左手系.
- 如接入相机光学坐标系, 使用明确的 `_optical` 后缀, 采用 Z 向前, X 向右, Y 向下, 并通过显式变换连接到机体坐标系.

### 旋转与关节正方向

- roll, pitch, yaw 分别表示绕固定 X, Y, Z 轴的旋转, 正方向均遵循右手定则. 对 X 前/Y 左/Z 上的机体坐标系, 正 yaw 将前方转向左方, 从上方向下看为逆时针.
- 按 URDF 语义解释 `origin xyz/rpy`: 描述关节零位时关节坐标系相对父 link 的位姿; `rpy` 使用 rad 和固定轴 X/Y/Z 顺序. 不将局部旋转误当成机体坐标下的旋转.
- 按关节局部坐标系解释 `axis xyz`, 方向向量保持单位长度. 旋转关节正值表示绕该轴按右手定则旋转, 移动关节正值表示沿该轴移动; 不按世界坐标或关节名称猜测正方向.
- 核对左右同名关节时, 先将局部轴变换到同一参考坐标系再比较. REP 103 不要求左右关节的 `axis` 数值相同; 如项目要求统一 roll/pitch/yaw 语义, 明确记录局部轴, 零位和正方向的对应关系.
- 硬件编码器, CAD 源坐标或上层接口采用不同单位/方向时, 在明确的转换边界记录并处理. 不用未说明的角度负号或额外旋转掩盖模型坐标定义差异.

### 本仓库维护约束

- 维护 `urdf/std_auto.urdf` 与 `std_v1`-`std_v6` 时, 对保留的运动链保持相同的单位和关节方向语义. 裁剪模型或更换父 link 后, 按新父坐标系重新核对 `origin`, 并确认 `axis` 在关节局部坐标系下的方向定义仍然正确.
- 结合 `scripts/generate_std_urdf_variants.py` 核对各形态的实际生成来源和坐标变换, 同步维护源模型与生成逻辑; 不只修改会被重新生成覆盖的 URDF.
- 如经确认需要重定义局部坐标系, 同步核对相邻关节变换, `axis`, `visual/collision/inertial` 的位姿, 惯性张量及控制接口映射. 不仅旋转 mesh 或反转单个轴来获得表面一致的显示效果.

## 编译程序

进入工作区并加载 ROS 2 环境：

```bash
cd bw_std_description
source /opt/ros/humble/setup.zsh
```

编译 `bw_std_description` 功能包：

```bash
colcon build --packages-select bw_std_description --symlink-install
```

编译完成后加载当前工作区环境：

```bash
source ./install/setup.zsh
```

每次打开新的终端，都需要重新执行以下命令：

```bash
source /opt/ros/humble/setup.zsh
source ./install/setup.zsh
```

## 清理编译文件

如需恢复到仅保留源码的状态，在工作区根目录执行：

```bash
rm -rf build install log
```

清理后 `build/`、`install/` 和 `log/` 不可直接恢复，但它们都是可再生成的编译产物。重新执行“编译程序”中的命令即可生成。

## 运行程序

不指定形态时，默认加载 `std_v1` 整体形态：

```bash
ros2 launch bw_std_description display.launch.py
```

指定模型形态时使用 `robot_model` 参数：

```bash
ros2 launch bw_std_description display.launch.py robot_model:=std_v1
ros2 launch bw_std_description display.launch.py robot_model:=std_v2
ros2 launch bw_std_description display.launch.py robot_model:=std_v3
ros2 launch bw_std_description display.launch.py robot_model:=std_v4
ros2 launch bw_std_description display.launch.py robot_model:=std_v5
ros2 launch bw_std_description display.launch.py robot_model:=std_v6
ros2 launch bw_std_description display.launch.py robot_model:=std_auto
```

启动后会打开 RViz2 和关节控制窗口。可以通过关节控制窗口中的滑动条调整当前形态所包含的可运动关节。

## 在 Gazebo 中运行

Gazebo 使用与 RViz2 相同的 `robot_model` 参数。不指定形态时默认加载 `std_v1`：

```bash
ros2 launch bw_std_description gazebo.launch.py
```

指定模型形态时同样使用 `robot_model` 参数，`std_auto` 与 std_v1-std_v6 均可加载：

```bash
ros2 launch bw_std_description gazebo.launch.py robot_model:=std_v1
ros2 launch bw_std_description gazebo.launch.py robot_model:=std_v2
ros2 launch bw_std_description gazebo.launch.py robot_model:=std_v3
ros2 launch bw_std_description gazebo.launch.py robot_model:=std_v4
ros2 launch bw_std_description gazebo.launch.py robot_model:=std_v5
ros2 launch bw_std_description gazebo.launch.py robot_model:=std_v6
ros2 launch bw_std_description gazebo.launch.py robot_model:=std_auto
```

仅启动 Gazebo 服务端、不打开 Gazebo 图形窗口：

```bash
ros2 launch bw_std_description gazebo.launch.py robot_model:=std_v1 gazebo_gui:=false
```

可以通过 `x`、`y`、`z` 和 `yaw` 设置模型的初始位置和方向。例如：

```bash
ros2 launch bw_std_description gazebo.launch.py robot_model:=std_v3 x:=1.0 y:=0.5 z:=0.05 yaw:=1.57
```

Gazebo 默认让模型在地面上方 `0.05 m` 处生成，以避免模型初始状态与地面穿插。

启动文件默认禁用 Gazebo Classic 在线模型库请求，并把 mesh 的 `package://bw_std_description/` 前缀替换为本地绝对路径，避免网络不可用或路径无法解析时界面长时间停留在“无响应”状态。

## 可选启动参数

不启动关节控制 GUI：

```bash
ros2 launch bw_std_description display.launch.py robot_model:=std_v1 gui:=false
```

不启动 RViz2：

```bash
ros2 launch bw_std_description display.launch.py robot_model:=std_v1 use_rviz:=false
```

同时关闭 GUI 和 RViz2，仅启动模型发布节点：

```bash
ros2 launch bw_std_description display.launch.py robot_model:=std_v1 gui:=false use_rviz:=false
```

使用任意绝对路径的 URDF 覆盖 `robot_model` 解析结果，`display.launch.py` 与 `gazebo.launch.py` 都支持：

```bash
ros2 launch bw_std_description display.launch.py model:=/absolute/path/model.urdf
ros2 launch bw_std_description gazebo.launch.py model:=/absolute/path/model.urdf
```

指定其他 RViz2 配置：

```bash
ros2 launch bw_std_description display.launch.py rviz_config:=/absolute/path/config.rviz
```

指定 Gazebo 中的模型实体名（默认 `std_robot`）：

```bash
ros2 launch bw_std_description gazebo.launch.py entity_name:=std_robot_2
```

## 修改模型后重新生成

如修改了模型拆分或 mesh 生成逻辑，可执行：

```bash
python3 scripts/generate_std_urdf_variants.py
colcon build --packages-select bw_std_description --symlink-install
source install/setup.bash
```

生成脚本需要 NumPy，使用 `std_auto` 生成 v2，使用 v4 生成 v5 和 v6。v1 来自独立的整机导出，脚本会跳过它。更新 v1 时请同步维护 `urdf/std_v1.urdf`、`meshes/v1/` 和 `config/joint_names_std_v1.yaml`。

修改 mesh 后建议先完全关闭已运行的 RViz2，再重新启动，避免继续显示缓存中的旧模型。

## 开源协议

本项目使用 MIT License，条款见仓库根目录 `LICENSE`。
