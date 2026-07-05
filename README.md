# EIR-Robot 模型库


## 机器人模型列表

<table>
<tr>
  <th width="18%">类型</th>
  <th width="14%">名称</th>
  <th width="48%">描述</th>
  <th width="20%">图片</th>
</tr>
<tr>
  <td>人形/多关节机器人</td>
  <td><b>AIQ01</b></td>
  <td>48自由度爱湫人形机器人模型资源包，搭载3自由度腰部、双臂各5关节、3自由度颈部及仿生耳朵关节，双腿各6关节（含腿部多级连杆机构），包含URDF/MJCF/USD完整模型描述与网格资源文件，搭载IMU传感器，支持完整版与简化版两种模型配置，适配MuJoCo、Isaac Sim仿真平台。</td>
  <td><img src="images/aiq01_rotate.gif" width="200"/></td>
</tr>
<tr>
  <td>人形/多关节机器人</td>
  <td><b>AIQ11</b></td>
  <td>23自由度运动版人形机器人模型资源包，专为高动态动作优化。轻量化机身设计，搭载3自由度腰部（x方向并联机构）、双臂各4关节、双腿各6关节（膝关节1:2齿轮传动）。头部固定设计，无面部投影。包含URDF/MJCF/USD完整模型描述与网格资源文件，适配MuJoCo、Isaac Sim仿真平台。</td>
  <td><img src="images/aiq11_rotate.gif" width="200"/></td>
</tr>
<tr>
  <td>人形/多关节机器人</td>
  <td><b>AIQ11-Pro</b></td>
  <td>29自由度交互版人形机器人模型资源包，在AIQ11基础上增加3自由度颈部与双臂各3关节。搭载3自由度腰部、双臂各7关节、3自由度颈部、双腿各6关节（含腿部多级连杆机构），配备末端执行器。包含URDF/MJCF完整模型描述与网格资源文件，适配MuJoCo、Isaac Sim仿真平台。</td>
  <td><img src="images/aiq11_pro_rotate.gif" width="200"/></td>
</tr>
<tr>
  <td>四足机器人</td>
  <td><b>EQR11</b></td>
  <td>12自由度定制型四足巡检机器人模型资源包，搭载多组传感器，支持复杂地形仿真与机器人强化学习训练，适配MuJoCo、Isaac Sim仿真平台。</td>
  <td><img src="images/eqr11_rotate.gif" width="200"/></td>
</tr>
<tr>
  <td>四足机器人</td>
  <td><b>EQR11W</b></td>
  <td>EQR11同系列轮式四足机器人模型资源包，搭载轮毂电机与多组传感器，包含URDF/MJCF/USD完整模型描述与网格资源文件，适配MuJoCo、Isaac Sim仿真平台。</td>
  <td><img src="images/eqr11w_rotate.gif" width="200"/></td>
</tr>
</table>


## 机器人模型详解

### AIQ01 (aiq01_description)

**mesh 文件：**

| 目录 | 数量 | 特点 | 用途 |
|------|------|------|------|
| `meshes/`（原始） | 53个 | 原始高精度STL，base_link约9.0MB | 精细可视化 |
| `meshes/`（`*_simplified`） | 53个 | 简化网格，base_link降至245KB | 仿真训练 |
| `meshes/`（`*_convex`） | 53个 | 凸包网格，base_link约144KB | 碰撞检测 |

传感器：IMU（MJCF site）×1、仿生耳朵关节×4

与简化版的区别：完整版含 3 自由度颈部、仿生耳朵及腿部/腰部并联机构虚拟连杆；简化版 MJCF 为 25 自由度，去除颈部与耳朵。另提供 `urdf_light/` 轻量化版本（结构质量约 35.6 kg）。

**urdf 文件：**

| 文件 | 格式 | 用途说明 |
|------|------|---------|
| `aiq01.urdf` | URDF | ROS 标准完整描述，含全部连杆与并联机构 |
| `aiq01_pin.urdf` | URDF | Pinocchio 参考模型，简化碰撞体配置 |
| `aiq01.xml` | MJCF | MuJoCo 完整版仿真描述，含 ENCOS 电机参数 |
| `aiq01_simplified.xml` | MJCF | MuJoCo 简化版，25 自由度，适用于强化学习训练 |
| `urdf_light/` | 目录 | 轻量化版本 URDF/MJCF，文件结构与 `urdf/` 对应 |

---

### AIQ11 (aiq11_description)

**mesh 文件：**

| 目录 | 数量 | 特点 | 用途 |
|------|------|------|------|
| `meshes/`（原始） | 45个 | 原始高精度STL，base_link约8.2MB | 精细可视化 |
| `meshes/`（`*_simplified`） | 46个 | 简化网格 | 仿真训练 |
| `meshes/`（`*_convex`） | 45个 | 凸包网格，base_link约166KB | 碰撞检测 |

传感器：IMU×1

与 AIQ01 的区别：运动版轻量化设计，头部固定无颈部/耳朵，双臂各 4 关节；简化版 MJCF 为 23 自由度闭环控制模型。

**urdf 文件：**

| 文件 | 格式 | 用途说明 |
|------|------|---------|
| `aiq11.urdf` | URDF | ROS 标准完整描述，含并联机构虚拟连杆 |
| `aiq11_pin.urdf` | URDF | Pinocchio 参考模型，碰撞体与电机限位校验基准 |
| `aiq11.xml` | MJCF | MuJoCo 完整版仿真描述，含并联机构与 ENCOS 电机参数 |
| `aiq11_simplified.xml` | MJCF | MuJoCo 简化版，23 自由度，适用于强化学习训练 |

---

### AIQ11-Pro (aiq11_pro_description)

**mesh 文件：**

| 目录 | 数量 | 特点 | 用途 |
|------|------|------|------|
| `meshes/`（原始） | 59个 | 原始高精度STL，base_link约8.2MB | 精细可视化 |
| `meshes/`（`*_simplified`） | 59个 | 简化网格，base_link降至833KB（约1/10） | 仿真训练 |
| `meshes/`（`*_convex`） | 59个 | 凸包网格，base_link约166KB | 碰撞检测 |

传感器：IMU×1、Gemini 336L 深度相机×1

与 AIQ11 的区别：新增 3 自由度颈部与双臂腕部（各 7 关节），完整版 URDF/MJCF 含腰部、颈部及脚踝并联机构的虚拟连杆建模；简化版 MJCF 为 32 自由度闭环控制模型。

**urdf 文件：**

| 文件 | 格式 | 用途说明 |
|------|------|---------|
| `aiq11_pro.urdf` | URDF | ROS 标准完整描述，含并联机构虚拟连杆 |
| `aiq11_pro_pin.urdf` | URDF | Pinocchio 参考模型，碰撞体与电机限位校验基准 |
| `aiq11_pro.xml` | MJCF | MuJoCo 完整版仿真描述，含并联机构与 ENCOS 电机参数 |
| `aiq11_pro_simplified.xml` | MJCF | MuJoCo 简化版，32 自由度，适用于强化学习训练 |

---

### EQR11 (eqr11_description)

**mesh 文件：**

| 目录 | 数量 | 特点 | 用途 |
|------|------|------|------|
| `meshes/`（原始） | 23个 | 原始高精度STL，base_link约30MB | 精细可视化 |
| `meshes/`（`*_simplified`） | 23个 | 简化网格，base_link降至3MB（约1/10） | 仿真训练 |
| `meshes/`（`*_convex`） | 23个 | 凸包网格，base_link约54KB | 碰撞检测 |

传感器：激光雷达×2、Gemini 336 双目相机×2、Gemini 335LE×2

**urdf 文件：**

| 文件 | 格式 | 用途说明 |
|------|------|---------|
| `eqr11.urdf` | URDF | ROS标准描述，24个关节，12自由度四足巡检机器人 |
| `eqr11.xml` | MJCF | MuJoCo仿真描述，含EC-A8116/EC-A10020电机参数 |

---

### EQR11W 轮式四足 (eqr11w_description)

**mesh 文件：**

| 目录 | 数量 | 特点 | 用途 |
|------|------|------|------|
| `meshes/`（原始） | 27个 | 原始高精度STL，含轮毂电机(wheel_l0)及足端(foot_l0) | 精细可视化 |
| `meshes/`（`*_simplified`） | 35个 | 简化网格，含四轮足端/轮毂简化模型 | 仿真训练 |
| `meshes/`（`*_convex`） | 27个 | 凸包网格，含leg_l4部件用于轮式版碰撞 | 碰撞检测 |

与EQR11的区别：腿部末端改为轮毂电机驱动（12个行走关节+4个轮式关节），无leg_lee足端

**urdf 文件：**

| 文件 | 格式 | 用途说明 |
|------|------|---------|
| `eqr11w.urdf` | URDF | ROS标准描述，28个关节，轮式四足机器人 |
| `eqr11w.xml` | MJCF | MuJoCo仿真描述，适配轮式驱动物理参数 |
| `eqr11w.csv` | CSV | 参数配置文件 |

---

## 文件结构说明

所有机器人描述资源包均遵循标准 ROS 与仿真平台规范：

- **URDF**：机器人通用统一描述文件，适用于 ROS 生态
- **MJCF (.xml)**：适配 MuJoCo 平台的高精度仿真描述文件
- **meshes/**：STL 网格文件目录，同一 link 通常提供三种后缀变体：
  - 原始网格（无后缀）：SolidWorks 导出，用于精细可视化
  - `*_simplified.STL`：简化网格，面数降低，用于仿真训练
  - `*_convex.STL`：凸包网格，用于碰撞检测
- **package.xml**：资源包配置与依赖说明文件
