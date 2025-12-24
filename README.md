# 👗 2D Image Virtual Try-On System

A computer vision–based **2D virtual try-on system** that warps a clothing image onto a person image using pose estimation and geometric transformations.

This project focuses on **image-based garment warping**, not 3D models.

---

## ✨ Features
- 2D image-based virtual try-on
- Human pose estimation using MediaPipe
- Garment warping using geometric / TPS transformation
- Works with static images
- Lightweight and real-time capable

---

## 🧠 Methodology
1. Person image is processed using **pose estimation**
2. Key body landmarks are extracted
3. Garment image is aligned using corresponding anchor points
4. Warping is applied to fit the garment to the body
5. Final garment is blended onto the person image

---

## 🛠️ Tech Stack
- Python
- OpenCV
- MediaPipe
- NumPy
- PIL
- Jupyter Notebook

---

## 📂 Project Structure
