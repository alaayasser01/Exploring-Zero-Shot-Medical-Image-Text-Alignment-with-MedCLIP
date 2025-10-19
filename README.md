# Exploring Zero-Shot Medical Image–Text Alignment with MedCLIP

This project explores **zero-shot medical image–text retrieval** using the **MedCLIP** model on **chest X-rays**. The goal is to analyze how pretrained multimodal models align radiology images and reports, and to study differences between **frontal** and **lateral** X-ray projections.

---

## 🧠 Objective
To evaluate MedCLIP’s ability to match medical text and images without additional fine-tuning and to analyze interpretability patterns in its text–image alignment.

---

## 🏗️ Methodology
- **Model:** MedCLIP with Swin Transformer (vision encoder) and BioClinicalBERT (text encoder).  
- **Approach:** Contrastive zero-shot retrieval on X-ray images using text prompts describing radiological findings.  
- **Data:** Chest X-ray examples from the public chest-xrays-indiana-university dataset 
- **Analysis:** Compare retrieval performance and similarity behavior between frontal and lateral projections.

---

## ⚙️ Installation
```bash
pip install torch==2.6.0 torchvision==0.17.0 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cu118
pip install numpy==1.24.4
pip install git+https://github.com/RyanWangZf/MedCLIP.git
