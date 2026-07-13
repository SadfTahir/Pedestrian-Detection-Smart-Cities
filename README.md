<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0EA5E9,50:22D3EE,100:0A0F1E&height=200&section=header&text=Pedestrian%20Detection%20%F0%9F%9A%B6&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=YOLOv8-Based%20Real-Time%20Detection%20for%20Smart%20City%20Surveillance&descAlignY=62&descSize=16" />

<table>
<tr>
<td><img src="https://img.shields.io/badge/✅_Status-Completed-22c55e?style=for-the-badge"/></td>
<td><img src="https://img.shields.io/badge/🧠_Models-YOLOv8n_%7C_YOLOv8s-22D3EE?style=for-the-badge"/></td>
<td><img src="https://img.shields.io/badge/🎯_Best_mAP50-0.606-FBBF24?style=for-the-badge"/></td>
</tr>
</table>

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0EA5E9&height=4&width=1000" width="100%"/>

## 🖼️ Project Poster

<div align="center">
  <img src="./poster.png" alt="Pedestrian Detection in Smart Cities — Project Poster" width="550"/>
</div>

---

## 📖 Overview

**Pedestrian Detection in Smart Cities** is a computer vision project that trains and benchmarks two **YOLOv8** model variants — **YOLOv8n (Nano)** and **YOLOv8s (Small)** — to detect pedestrians in urban surveillance-style footage.

The goal is to evaluate the **accuracy vs. speed/size trade-off** between a lightweight and a mid-sized detection model, in the context of real-time smart-city monitoring systems.

> 🎓 Final Semester Project — submitted by **Maheen Naeem (22F-3145)** and **Sadaf Tahir (22F-3195)**

---

## 🔄 Data Pipeline

1. **Upload & Extract** — Raw dataset (`archive.zip`) uploaded to Colab and extracted to `/content/dataset`, containing `train`, `valid`, and `test` splits with COCO-format annotations (`_annotations.coco.json`).
2. **COCO → YOLO Conversion** — A custom conversion script reads each split's COCO JSON, maps category IDs, computes normalized YOLO-format bounding boxes (`x_center, y_center, width, height`), and writes per-image `.txt` label files alongside copied images into `/content/yolo_dataset`.
3. **`data.yaml` Generation** — Auto-generates the YOLO dataset config, defining `train`, `val`, `test` paths and the detected class list (single class: `Pedestrian`).
4. **Model Training** — Both models trained for **20 epochs** at **640×640** resolution using the `ultralytics` YOLOv8 framework on a Tesla T4 GPU.
5. **Evaluation & Inference** — Both models validated on the held-out set, then run on the test split to generate annotated prediction images.

---

## 📊 Results

| Model | Precision | Recall | mAP50 | mAP50-95 | Params |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **YOLOv8n** | 0.813 | 0.508 | 0.571 | 0.358 | ~3.0M |
| **YOLOv8s** ⭐ | **0.830** | **0.538** | **0.606** | **0.394** | ~11.1M |

**Key takeaway:** YOLOv8s consistently outperforms YOLOv8n across every metric, at the cost of ~3.7× more parameters and higher compute — a classic accuracy vs. efficiency trade-off relevant when choosing a model for edge deployment vs. server-side inference.

---

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Ultralytics YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-0EA5E9?style=for-the-badge)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Google Colab](https://img.shields.io/badge/Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)

</div>

---

## 📂 Repository Structure

```text
Pedestrian-Detection-Smart-Cities/
├── ComputerVision_Project_-_Colab.pdf   # Full notebook export (code + outputs)
├── poster.png                            # Project poster
└── README.md
```

---

## ⚡ How to Reproduce

1. Open the notebook in **Google Colab**.
2. Upload your dataset as a `.zip` in **COCO format** (with `train` / `valid` / `test` folders, each containing `images/` + `_annotations.coco.json`).
3. Run all cells sequentially:
   - Extracts the dataset
   - Installs `ultralytics`
   - Converts COCO → YOLO format
   - Generates `data.yaml`
   - Trains YOLOv8n and YOLOv8s (20 epochs each)
   - Evaluates both models and saves prediction images

---

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0A0F1E,50:22D3EE,100:0EA5E9&height=120&section=footer"/>

**⭐ If you find this project useful, consider giving it a star! ⭐**

**Maheen Naeem · Sadaf Tahir**

</div>
