1
以下是关于 **BDD100K 自动驾驶数据集（YOLO 格式）** 的详细信息表格，包含您指定的 10 个目标类别，适用于自动驾驶目标识别研究。

---

### 🚗 BDD100K 自动驾驶数据集概览表

| 项目 | 说明 |
|------|------|
| **数据集名称** | BDD100K (Berkeley DeepDrive 100K) |
| **原始来源** | [https://bdd-data.berkeley.edu](https://bdd-data.berkeley.edu) |
| **用途** | 自动驾驶场景下的目标检测、语义理解、行为预测等研究 |
| **图像总数** | 约 100,000 张（本子集为完整标注的训练/验证部分） |
| **图像分辨率** | 1280×720（HD），覆盖白天、夜晚、雨天、雪天等多种天气与光照条件 |
| **标注格式** | YOLO 格式 `.txt` 文件（每行：`class_id x_center y_center width height`，归一化坐标） |
| **适用模型** | YOLOv5 / YOLOv8 / YOLOv11 / YOLOv12 等支持 YOLO 格式的检测框架 |
| **预处理情况** | 已清洗、去重、划分训练集/验证集/测试集，并转换为 YOLO 可读格式 |
| **标签工具** | 使用 `labelImg` 或自定义脚本将原始 JSON 转换为 YOLO 格式 |

---

### 🏷️ 目标检测类别标签表（共 10 类）

| 类别 ID | 类别名称（英文） | 中文含义 | 典型特征与应用场景 |
|--------|------------------|----------|--------------------|
| 0 | `person` | 行人 | 道路安全核心对象，需高精度检测 |
| 1 | `rider` | 骑行者（含自行车、电动车） | 包括骑车人整体，常与非机动车道相关 |
| 2 | `car` | 汽车 | 数量最多的目标，用于交通流分析 |
| 3 | `bus` | 公交车 | 体型大，影响变道和跟车决策 |
| 4 | `truck` | 卡车 | 重型车辆，制动距离长，需提前识别 |
| 5 | `bike` | 自行车 | 小型两轮车，常在非机动车道行驶 |
| 6 | `motor` | 摩托车 | 速度快，灵活性强，安全隐患较高 |
| 7 | `traffic light` | 交通信号灯 | 关键红绿灯状态识别输入 |
| 8 | `traffic sign` | 交通标志 | 包括限速、禁止通行、让行等标志 |
| 9 | `train` | 火车 | 出现在平交道口或高架轨道附近区域 |

> ✅ 注：
> - 所有标注均已归一化到 `[0,1]` 范围。
> - 支持多尺度检测（小至远处行人，大至近处卡车）。
> - 适合用于复杂城市道路环境建模。

---

### 🔍 数据集划分建议（标准比例）

| 子集 | 图像数量 | 占比 | 用途 |
|------|----------|------|------|
| **训练集 (train)** | ~70,000 张 | 70% | 模型参数学习 |
| **验证集 (val)**   | ~20,000 张 | 20% | 超参调优与训练监控 |
| **测试集 (test)**  | ~10,000 张 | 10% | 最终性能评估（mAP@0.5:0.95） |

> 💡 若仅使用子集进行实验（如 10k 图像），可按相同比例划分。

---

### 📁 推荐目录结构（YOLO 兼容）

```bash
bdd100k_yolo/
├── data.yaml                    # 数据配置文件
├── images/
│   ├── train/                   # 训练图像
│   ├── val/                     # 验证图像
│   └── test/                    # 测试图像
└── labels/
    ├── train/                   # 对应 YOLO .txt 标签
    ├── val/
    └── test/
```

---

### 📄 `data.yaml` 示例配置

```yaml
# data.yaml
train: ./images/train
val: ./images/val
test: ./images/test

nc: 10
names: ['person', 'rider', 'car', 'bus', 'truck', 
        'bike', 'motor', 'traffic light', 'traffic sign', 'train']
```

---

✅ **特点总结**：
- 多样性高：涵盖不同天气、时间、地理区域
- 实用性强：包含关键交通参与者与基础设施（信号灯、标志）
- 社区广泛：被大量自动驾驶论文和竞赛采用
- 易于集成：直接支持主流 YOLO 框架训练

如需我提供该数据集的 **YOLO 格式转换脚本** 或 **完整训练代码**，请随时告知！
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/c5484b0700f6487a9bdf76e17cbf7d1e.png)


驾驶员视角无人驾驶道路目标检测数据集 道路车辆行人检测数据集

yolo格式

本数据集整理自BDD100K，用于无人驾驶场景或识别道路中的车辆和行人目标。
数据集标注统一为yolo模型支持的txt格式，yolov5，yolov8，yolo11，yolo12等可以直接训练。
数据集已按7-2-1比例划分好训练集、验证集和测试集。
5000张的数据集
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ff579b3a4ccc4ff28696326542ef90f5.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/2918dd42a32c4cb6b9b840574798fb30.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/01411ad8047146be9e163858c16cac42.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/2b050d4856f14a9780ebf1e6be42461f.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/d7a80aef9e274358b2d2e8dab3e16911.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/84580fdcac3143deb3cb2c4f37fd88e3.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/c4930f50b09a4394a0b97b7d07de0764.png)


---

## 📊 一、无人驾驶数据集总览表

| 项目 | 详细信息 |
|------|----------|
| **数据集名称** | BDD100K Subset for Autonomous Driving Detection |
| **原始来源** | [Berkeley DeepDrive (BDD100K)](https://bdd-data.berkeley.edu/) |
| **图像总数** | 5,000 张（高分辨率街景图像） |
| **标注格式** | YOLO 格式 `.txt` 文件（归一化坐标） |
| **目标类别数** | 6 类 |
| **标注内容** | 车辆、行人等常见交通参与者 |
| **划分比例** | 训练集:70% / 验证集:20% / 测试集:10% |
| **图像尺寸** | 多为 1280×720 或 1920×1080，统一 resize 到 640×640 训练 |
| **预处理情况** | 已裁剪、去重、清洗异常标签，转换为 YOLO 格式 |
| **适用任务** | 自动驾驶感知、道路目标检测、智能交通系统 |
| **支持模型** | YOLOv5 / YOLOv8 / YOLOv11 / YOLOv12（Ultralytics 框架） |

---

## 🏷️ 二、类别标签说明表（共 6 类）

| 类别 ID | 类别名称（英文） | 中文含义 | 典型特征 |
|--------|------------------|-----------|------------|
| 0 | `car` | 汽车 | 数量最多，主要检测对象 |
| 1 | `truck` | 卡车 | 体型较大，行驶较慢 |
| 2 | `bus` | 公交车 | 非常大，常见于城市主干道 |
| 3 | `rider` | 骑行者（含摩托车/自行车） | 与车辆关联性强 |
| 4 | `person` | 行人 | 关键安全目标，需高精度识别 |
| 5 | `train` | 火车 | 出现在特定交叉口或轨道区域 |

> ✅ 注：此子集已从原始 BDD100K 提取并标准化，仅保留上述 6 类常用类别。

---

## 🔍 三、数据集划分表

| 子集 | 图像数量 | 标注文件数 | 占比 | 用途 |
|------|----------|------------|------|------|
| **训练集 (train)** | 3,500 张 | 3,500 个 `.txt` | 70% | 模型学习参数 |
| **验证集 (val)**   | 1,000 张 | 1,000 个 `.txt` | 20% | 超参调优与早停判断 |
| **测试集 (test)**  | 500 张   | 500 个 `.txt`   | 10% | 最终性能评估 |

---

## 📁 四、推荐目录结构

```bash
bdd100k_yolo/
├── data.yaml                    # YOLO配置文件
├── images/
│   ├── train/                   # 3500张训练图像
│   ├── val/                     # 1000张验证图像
│   └── test/                    # 500张测试图像
└── labels/
    ├── train/                   # 对应YOLO标签文件 (*.txt)
    ├── val/
    └── test/
```

---

## 📄 五、`data.yaml` 配置文件

```yaml
# data.yaml
train: ./images/train
val: ./images/val
test: ./images/test

nc: 6
names: ['car', 'truck', 'bus', 'rider', 'person', 'train']
```

> ✅ 使用方式（以 YOLOv8 为例）：
>
> ```bash
> yolo detect train data=data.yaml model=yolov8s.pt epochs=100 imgsz=640
> ```

---

## 🚀 六、完整 YOLOv8 训练代码：`train.py`

```python
# train.py
from ultralytics import YOLO
import torch
import os
from datetime import datetime

# ========================
# 参数设置
# ========================
MODEL_NAME = "yolov8m.pt"              # 推荐 m 版本平衡速度与精度
DATA_CONFIG = "data.yaml"
PROJECT_NAME = "runs/bdd100k_autodrive"
EXPERIMENT_NAME = f"exp_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
EPOCHS = 100                          # 数据量适中，100轮足够收敛
BATCH_SIZE = 32                       # 显存 ≥11GB 可用；否则设为 16
IMG_SIZE = 640                        # 输入尺寸统一
DEVICE = 0 if torch.cuda.is_available() else 'cpu'  # 支持多GPU: [0,1]

# ========================
# 环境检查
# ========================
print("🚗 开始训练无人驾驶道路目标检测模型...")
print(f"🔧 使用预训练模型: {MODEL_NAME}")
print(f"📊 数据集路径: {DATA_CONFIG}")
print(f"🎯 图像尺寸: {IMG_SIZE}, Batch Size: {BATCH_SIZE}, Epochs: {EPOCHS}")
print(f"📍 运行设备: {'GPU' if DEVICE != 'cpu' else 'CPU'}")

# 检查路径是否存在
for path in ["./images/train", "./images/val"]:
    if not os.path.exists(path):
        raise FileNotFoundError(f"❌ 数据路径不存在: {path}")

# 加载模型
model = YOLO(MODEL_NAME)

# ========================
# 开始训练
# ========================
results = model.train(
    data=DATA_CONFIG,
    epochs=EPOCHS,
    batch=BATCH_SIZE,
    imgsz=IMG_SIZE,
    device=DEVICE,
    project=PROJECT_NAME,
    name=EXPERIMENT_NAME,
    save=True,
    save_period=10,
    exist_ok=False,

    # 数据增强（适合街景）
    hsv_h=0.015,
    hsv_s=0.7,
    hsv_v=0.5,
    degrees=10.0,
    translate=0.2,
    scale=0.5,
    shear=2.0,
    flipud=0.0,
    fliplr=0.5,                        # 左右翻转有效（车道对称性）
    mosaic=1.0,
    mixup=0.1,

    # 优化器
    optimizer='AdamW',
    lr0=0.001,
    lrf=0.1,
    momentum=0.937,
    weight_decay=0.0005,

    # 训练策略
    patience=30,                       # 若30轮无提升则停止
    seed=42,
    workers=8,
    close_mosaic=20,
    val=True,
    plots=True,                        # 自动生成损失图、PR曲线等
    verbose=True
)

print("✅ 训练完成！")
best_model = os.path.join(PROJECT_NAME, EXPERIMENT_NAME, "weights", "best.pt")
print(f"🏆 最佳模型保存在: {best_model}")
print(f"📁 所有日志和图表位于: {os.path.join(PROJECT_NAME, EXPERIMENT_NAME)}")
```

---

## 📊 七、模型评估代码：`evaluate.py`

```python
# evaluate.py
from ultralytics import YOLO

# 加载最佳模型
model = YOLO("runs/bdd100k_autodrive/exp*/weights/best.pt")  # 自动匹配最新实验

# 在测试集上评估
metrics = model.val(
    data="data.yaml",
    split="test",
    plots=True,
    save_json=True,
    batch=16,
    imgsz=640,
    device=0 if torch.cuda.is_available() else 'cpu'
)

# 输出关键指标
print("\n📈 模型评估结果:")
print(f"mAP@0.5:      {metrics.box.map:.4f}")       # 目标 > 0.80
print(f"mAP@0.5:0.95: {metrics.box.map50_95:.4f}")  # 更严格标准
print(f"Precision:    {metrics.box.p:.4f}")
print(f"Recall:       {metrics.box.r:.4f}")
print(f"F1-Score:     {metrics.box.f1.mean():.4f}")

# 可视化部分预测结果
metrics.plot(confusion_matrix=True)
```

---

## 🔍 八、推理与检测代码：`detect.py`

```python
# detect.py
from ultralytics import YOLO
import cv2

# 加载训练好的模型
model = YOLO("runs/bdd100k_autodrive/exp*/weights/best.pt")
names = model.names

# 颜色映射
colors = [(0,255,0), (255,0,0), (0,0,255), (255,255,0), (0,255,255), (255,0,255)]
cls_colors = {name: colors[i] for i, name in enumerate(names)}

def draw_boxes(img, results):
    for r in results:
        boxes = r.boxes
        for box in boxes:
            xyxy = box.xyxy[0].cpu().numpy().astype(int)
            cls_id = int(box.cls[0])
            conf = float(box.conf[0])
            cls_name = names[cls_id]
            color = cls_colors[cls_name]

            cv2.rectangle(img, (xyxy[0], xyxy[1]), (xyxy[2], xyxy[3]), color, 2)
            label = f"{cls_name}: {conf:.2f}"
            cv2.putText(img, label, (xyxy[0], xyxy[1]-10),
                        cv2.FONT_HERSHEY_SIMPLEX, 0.6, color, 2)
    return img

def live_detection(source=0):
    cap = cv2.VideoCapture(source)
    while True:
        ret, frame = cap.read()
        if not ret: break
        results = model(frame, conf=0.4)
        annotated = draw_boxes(frame.copy(), results)
        cv2.imshow("Autonomous Driving Detection", annotated)
        if cv2.waitKey(1) & 0xFF == ord('q'): break
    cap.release(); cv2.destroyAllWindows()

def image_inference(image_path, output_path=None):
    results = model(image_path)
    orig_img = results[0].orig_img.copy()
    annotated = draw_boxes(orig_img, results)
    if output_path:
        cv2.imwrite(output_path, annotated)
        print(f"✅ 结果已保存至: {output_path}")
    cv2.imshow("Detection Result", annotated)
    cv2.waitKey(0); cv2.destroyAllWindows()

if __name__ == "__main__":
    # 示例：检测单张图像
    image_inference("test_images/driving_001.jpg", "output/result.jpg")

    # 示例：实时摄像头检测（可连接车载摄像头）
    # live_detection(0)
```

---

## ⚙️ 九、命令行快速训练

```bash
yolo detect train \
  data=data.yaml \
  model=yolov8m.pt \
  epochs=100 \
  batch=32 \
  imgsz=640 \
  device=0 \
  project=runs/bdd100k_autodrive \
  name=exp_v1 \
  optimizer=AdamW \
  lr0=0.001 \
  patience=30
```

---
