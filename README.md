# 基于数据驱动的交通行为识别系统

**V3.1 | Streamlit**

集成 YOLOv8/YOLOv26 深度学习检测、交通流量分析与信号灯优化的综合交通行为识别平台。

---

## 功能概览

### 检测功能

| 页面 | 说明 |
|------|------|
| 图像检测 | 上传图片，YOLO 物体检测 |
| 视频检测 | 上传视频，逐帧检测并生成标注视频 |
| 轨迹跟踪 | ByteTrack 多目标追踪，绘制运动轨迹并导出数据 |
| 越线计数 | 车辆越线检测计数，监控特定位置的车辆通过量 |

### 数据分析

| 页面 | 说明 |
|------|------|
| 数据可视化 | 追踪数据热力图 + 物体类别统计 |
| 模型对比 | YOLOv8 vs YOLOv26 性能对比 |
| 数据集管理 | 导入轨迹数据，按 Track ID 查看运动轨迹 |

### 交通流量管控

| 页面 | 说明 |
|------|------|
| 时段划分与流量 | K-means 聚类划分时段，XGBoost 流量预测 |
| 信号灯优化 | Webster 公式 + 遗传算法绿波协调控制 |
| 巡游车识别 | 识别巡游车辆，估算临时停车位需求 |
| 管控效果评价 | 对比管控前后数据，量化措施效果 |

---

## 快速开始

### 环境要求

- **Python**: 3.9 ~ 3.12
- **OS**: Windows / macOS / Linux

### 安装

```bash
pip install -r requirements.txt
```

国内镜像：

```bash
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### 启动

```bash
streamlit run app.py
```

浏览器打开 <http://localhost:8501>。

### 默认账号

| 角色 | 用户名 | 密码 |
|------|--------|------|
| 管理员 | admin | admin123 |
| 普通用户 | 首次使用自行注册 | |

---

## 数据文件

交通流量管控模块支持两种数据使用方式：

**方式一：页面上传（推荐）**

在流量管控各个页面上直接上传 CSV 文件即可分析。

**方式二：放入 data 目录**

将 CSV 文件放到 `data/` 目录，系统自动识别。

### 数据格式

| 列名 | 说明 | 示例 |
|------|------|------|
| 方向 | 行驶方向 | 1 / 2 / 3 / 4 或 东→西 |
| 时间 | 经过时间 | 2024-04-03T14:39:08 |
| 车牌号 | 车辆标识 | AF5B7CEM |
| 交叉口 | 交叉口名称 | 经中路-纬中路 |

支持 GBK/UTF-8 编码自动识别，列名中英文均可。

---

## 项目结构

```
bishe/
├── app.py                         # 入口
├── config.py                      # 全局配置
├── requirements.txt               # 依赖
├── .streamlit/config.toml         # Streamlit 服务器配置
├── models/                        # YOLO 模型文件
│   ├── yolov8n.pt                 #   YOLOv8 物体检测
│   ├── yolov8m-obb.pt             #   YOLOv8 旋转框检测
│   ├── yolo26n.pt                 #   YOLOv26 物体检测
│   └── yolo26m-obb.pt             #   YOLOv26 旋转框检测
├── data/
│   └── users.db                   # 用户数据库（自动创建）
├── downloads/                     # 输出文件（运行时生成）
│   ├── yolov8n/                   #   YOLOv8 结果
│   ├── yolo26n/                   #   YOLOv26 结果
│   └── analysis/                  #   分析导出
├── pages/
│   ├── 1_image_detection.py       # 图像检测
│   ├── 2_video_detection.py       # 视频检测
│   ├── 3_object_tracking.py       # 轨迹跟踪
│   ├── 4_data_visualization.py    # 数据可视化
│   ├── 5_model_comparison.py      # 模型对比
│   ├── 6_line_crossing.py         # 越线计数
│   ├── 7_dataset_manager.py       # 数据集管理
│   ├── 8_about.py                 # 关于系统
│   ├── 9_admin.py                 # 用户管理（管理员）
│   ├── 10_time_period.py          # 时段划分与流量
│   ├── 11_signal_optimization.py  # 信号灯优化
│   ├── 12_cruising_car.py         # 巡游车识别
│   └── 13_control_effect.py       # 管控效果评价
└── utils/
    ├── auth.py                    # 用户认证
    ├── login_page.py              # 登录界面
    ├── sidebar.py                 # 侧边栏
    ├── themes.py                  # 主题切换
    ├── model_loader.py            # 模型加载
    ├── detection.py               # 检测推理
    ├── tracking.py                # 轨迹跟踪
    ├── counting.py                # 越线计数
    ├── visualization.py           # 可视化
    ├── export.py                  # 数据导出
    ├── output_saver.py            # 结果保存
    ├── traffic_data.py            # 流量数据加载
    ├── traffic_analysis.py        # 流量分析
    ├── signal_optimization.py     # 信号灯优化算法
    ├── cruising_car.py            # 巡游车识别算法
    ├── control_effect.py          # 管控效果评价
    └── control_measures.py        # 管控措施定义
```

---

## 依赖

| 包 | 版本 | 用途 |
|------|------|------|
| streamlit | >=1.32.0 | Web 界面 |
| torch | >=2.0.0 | 深度学习框架 |
| ultralytics | >=8.2.0 | YOLO 模型 |
| opencv-python-headless | >=4.8.0 | 图像/视频处理 |
| Pillow | >=10.0.0 | 图片处理 |
| numpy | >=1.24.0, <2.0.0 | 数值计算 |
| pandas | >=2.0.0, <3.0.0 | 数据处理 |
| plotly | >=5.18.0 | 交互图表 |
| matplotlib | >=3.7.0 | 可视化 |
| openpyxl | >=3.1.0 | Excel 读写 |
| xgboost | >=2.0.0 | 流量预测 |
| scikit-learn | >=1.3.0 | K-means 聚类 |
| scipy | >=1.10.0 | 科学计算 |

---

## 技术特点

- **双模型支持**：YOLOv8 / YOLOv26，支持标准检测与旋转框检测
- **ByteTrack 跟踪**：稳定多目标跟踪，支持轨迹热力图
- **通用数据加载**：自动识别列名与编码，不绑定特定数据集格式
- **Webster + 遗传算法**：信号灯单点配时与绿波协调优化
- **多主题**：浅色苹果风、深色科技风、科技蓝 三种主题
- **SQLite 认证**：注册、登录、密码找回、用户管理

---

## 常见问题

### 安装太慢

```bash
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### CUDA 版 PyTorch

```bash
pip install torch --index-url https://download.pytorch.org/whl/cu121
```

仅 CPU：

```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
```

### 模型未找到

首次运行自动下载（约 6-40 MB/个）。也可手动放入 `models/` 目录。

### 数据文件找不到

将 CSV 放到 `data/` 目录，或在流量管控页面上传。

### 局域网访问

同一局域网内通过 `http://<本机IP>:8501` 访问。`ipconfig` 可查看本机 IP。

### 停止运行

终端 `Ctrl + C`。
