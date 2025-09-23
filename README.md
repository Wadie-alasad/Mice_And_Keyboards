# Mice_And_Keyboards
# 🖱️⌨️ Mice and Keyboards Segmentation with YOLOv8

This project trains a YOLOv8 segmentation model to detect and segment **mice** and **keyboards**.

---
## 📂 Folder Structure

mice_and_keyboards/
├── train/
│ ├── images/ # training images
│ └── labels/ # YOLO segmentation labels (.txt)
├── valid/
│ ├── images/ # validation images
│ └── labels/
├── test/
│ ├── images/ # test images
│ └── labels/
├── data.yaml # dataset config file
├── mice_and_keyboards_segmentation.ipynb # notebook
├── requirements.txt # dependencies
└── README.md # project documentation

---

## ⚡ Features
- Instance segmentation using YOLOv8.
- Custom dataset with 2 classes: **mouse** and **keyboard**.
- Training, validation, and inference scripts.

---

## 🚀 How to Use
### 1. Clone the repo
```bash
git clone https://github.com/<your-username>/mice_and_keyboards.git
cd mice_and_keyboards


2. Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate   # Linux/Mac
.\venv\Scripts\activate    # Windows


3. Install dependencies
pip install -r requirements.txt

4. Train the model
5. Validate the model
6. Run inference on test images
**
# ✅ Step 3: Upload to GitHub**
1. Go to [GitHub](https://github.com).  
2. Create a **new repository** → name it `mice_and_keyboards`.  
3. In Cursor terminal:
```bash
git init
git add .
git commit -m "Initial commit: YOLOv8 mice & keyboards segmentation"
git branch -M main
git remote add origin https://github.com/<your-username>/mice_and_keyboards.git
git push -u origin main
