# YOLO 鞋类障碍物检测 Mini Demo

## 1. 项目目标

本项目是一个面向机器人视觉感知场景的小型目标检测 Demo。

目标是跑通一个完整的 YOLO fine tune与推理流程：

```text
开源数据集
→ YOLOv8n 预训练模型 fine-tuning
→ validation 指标查看
→ inference 推理测试
→ 检测结果可视化
→ fine-tuning 前后对比
```

检测类别为：

```text
shoe
```

鞋类目标可以看作常见的家庭障碍物之一。

---

## 2. 数据集

数据集来自 Roboflow Universe，下载格式为 YOLOv8。因为找不到类似扫地机器人视角的数据集，选用更普遍拍照视角，重点在于选择YOLOv8预训练模型中不存在的类别，用新的小数据集对预训练模型进行fine tune，复用预训练模型学到的图像低层特征，并迁移到新的检测目标中。

数据集结构如下：

```text
yolo_training/datasets/shoes/
├── train/
│   ├── images/
│   └── labels/
├── valid/
│   ├── images/
│   └── labels/
├── test/
│   ├── images/
│   └── labels/
└── data.yaml
```

数据集类别：

```yaml
nc: 1
names: ['shoe']
```

YOLO 标签格式：

```text
class_id x_center y_center width height
```

其中 bbox 坐标均归一化到 `[0, 1]`。

---

## 3. 模型选择

本项目使用：

```text
YOLOv8n
```

其中：

- `n` 表示 nano
- 是 YOLOv8 系列中的轻量版本

选择 YOLOv8n 的原因：

- 模型较小
- 训练和推理速度快
- 适合快速完成 Demo
- 便于后续接入 ROS2 image subscriber
- 更贴近扫地机器人端侧部署对实时性和资源占用的要求

本项目使用的 `yolov8n.pt` 是 COCO 预训练模型。

因此本项目并不是从零训练，而是：

```text
COCO 预训练 YOLOv8n
→ 在 shoe 数据集上继续 fine-tuning
→ 得到 task-specific shoe detector
```

---

## 4. 环境配置

本项目使用环境：

```text
- Ubuntu 22.04
- Python 3.10
- PyTorch 2.5.1 (CUDA 12.1)
- Ultralytics YOLOv8
- OpenCV
- NVIDIA GTX 1060 6GB
```

在conda环境中安装 Ultralytics：

```bash
pip install ultralytics
```


---

## 5. 训练

训练命令示例：

```bash
yolo detect train \
  model=yolov8n.pt \
  data=yolo_training/datasets/shoes/data.yaml \
  epochs=20 \
  imgsz=640 \
  batch=8 \
  project=yolo_training/runs \
  name=shoes_yolov8n
```

训练完成后，主要输出文件包括：

```text
weights/best.pt
weights/last.pt
results.png
PR_curve.png
confusion_matrix.png
val_batch0_pred.jpg
```

其中：

- `best.pt`：验证集上表现最好的模型权重
- `last.pt`：最后一个 epoch 的模型权重
- `results.png`：训练和验证过程中的指标曲线
- `PR_curve.png`：Precision-Recall 曲线
- `confusion_matrix.png`：混淆矩阵
- `val_batch0_pred.jpg`：验证集预测结果可视化

---

训练过程中会看到：

```text
box_loss
cls_loss
dfl_loss
Precision
Recall
mAP50
mAP50-95
```

简单理解：

| 指标 | 含义 |
|---|---|
| box_loss | 预测框位置是否准确 |
| cls_loss | 类别预测是否正确 |
| dfl_loss | bbox 边界位置是否精细 |
| Precision | 预测出来的目标中，有多少是真的 |
| Recall | 真实目标中，有多少被检测出来 |
| mAP50 | IoU=0.5 条件下的平均检测精度 |
| mAP50-95 | 多个 IoU 阈值下的综合 mAP，更严格 |

对于扫地机器人障碍物检测：

- Recall 低：容易漏检障碍物，可能导致碰撞或缠绕
- Precision 低：误检较多，可能导致机器人频繁绕行，降低清扫效率

---

## 6. 验证

验证命令示例：

```bash
yolo detect val \
  model=yolo_training/runs/shoes_yolov8n/weights/best.pt \
  data=yolo_training/datasets/shoes/data.yaml \
  imgsz=640
```


<img src="yolo_training/runs/detect/compare/finetune_val_yolov8n/BoxPR_curve.png" width="400">
<img src="yolo_training/runs/detect/compare/finetune_val_yolov8n/confusion_matrix.png" width="400">

这里抽取了PR曲线和confusion matrix作展示，可以看到对于fine tune后的鞋类检测，PR曲线表现良好，confusion matrix则揭示仍有一定程度的误检和漏检。

---

## 7. 推理

使用 fine-tuning 后的 `best.pt` 对测试图片进行推理：

```bash
yolo detect predict \
  model=yolo_training/runs/shoes_yolov8n/weights/best.pt \
  source=yolo_training/datasets/shoes/test/images \
  conf=0.25 \
  iou=0.7 \
  project=yolo_training/runs \
  name=shoes_predict
```

模型输出包括：

- class name
- confidence score
- bounding box

bbox 使用图像坐标系下的 `xyxy` 格式：

```text
[x1, y1, x2, y2]
```

其中：

- `x1, y1`：左上角坐标
- `x2, y2`：右下角坐标


为了验证 fine-tuning 的作用，本项目对比了：

```text
fine-tuning 前：yolov8n.pt
fine-tuning 后：best.pt
```

原始 `yolov8n.pt` 是 COCO 预训练模型。

COCO 类别空间为 80 类，其中并没有专门的 `shoe` 类。

<h3>Before Fine-tuning</h3>
<img src="yolo_training/runs/detect/compare/asset/pretrain1.jpg" width="300">
<img src="yolo_training/runs/detect/compare/asset/pretrain2.jpg" width="300">


<h3>After Fine-tuning</h3>
<img src="yolo_training/runs/detect/compare/asset/finetune1.jpg" width="300">
<img src="yolo_training/runs/detect/compare/asset/finetune2.jpg" width="300">


这说明 fine-tuning 让模型从通用 COCO 检测器适应到了新的 shoe 检测任务。

Fine-tuning 的过程可以理解为：

1. 加载 COCO 预训练权重
2. 读取新的 shoe 数据集
3. 根据 `data.yaml` 调整类别数
4. 使用 shoe 图片和 bbox 标签继续监督训练
5. 通过 `box_loss`、`cls_loss`、`dfl_loss` 计算误差
6. 反向传播更新模型参数
7. 在验证集上计算 Precision、Recall 和 mAP
8. 保存表现最好的 `best.pt`

---


## 8. 与 ROS2 的后续集成计划

本项目后续可以接入 ROS2 Humble，形成一个简单的视觉推理节点。

未来可扩展方向包括：

- ROS2 image subscriber
- 摄像头实时推理
- obstacle topic 发布
- RViz 可视化
- 多类别家庭障碍物检测
- 与导航模块联动

---
