# Refined DOTA-HRRSD Ship Dataset

This repository provides the refined ship detection dataset associated with the following paper:

**Article:**  "Deep Convolutional Neural Networks for Ship Detection Using Refined DOTA and TGRS-HRRSD High-Resolution Image Datasets"  

**Journal:**  Advances in Space Research (Q1, IF:2.8) 

**DOI:**  https://doi.org/10.1016/j.asr.2024.10.028

<p align="left">
  <img src="Article_head.png" width="600">

---

## 🔍 Dataset Overview

The **Refined-DOTA-HRRSD-Ship** dataset is a curated ship detection dataset derived from the publicly available **DOTA** and **TGRS-HRRSD** datasets.

To improve annotation quality and training reliability, a refinement process was applied including:
- Removal of erroneous annotations  
- Correction of bounding box coordinates  
- Filtering ambiguous ship instances  
- Standardization to 1024×1024 pixels image size  

---

## 📊 Dataset Statistics

| Split | Images | Instances |
|------|-------|-----------|
| Train (%80) | 1,709 | 11,161 |
| Validation (%20) | 427 | 2,574 |
| **Total** | **2,136** | **13,735** |


### Image Properties
- Size: 1024 × 1024 pixels  
- Annotation type: Bounding box  
- Class: ship  
- Source datasets: DOTA + TGRS-HRRSD  

<p align="left">
  <img src="Sample_images.jpg" width="800">
</p>
<p align="left"><em>Fig. 1.</em> <em>Sample images from the Refined Ship Dataset.</em></p>
 
---

## 📂 Dataset Structure

```text
Refined_Ship_Dataset/
├── train/
│   ├── images
│   └── _annotations.csv
├── valid/
│   ├── images
│   └── _annotations.csv
└── labelmap.pbtxt
```

---

## 🏷 Annotation Format

Annotations are provided in **CSV format** with the following structure:

- `filename`: image file name  
- `width`, `height`: image dimensions  
- `class`: object category (`ship`)  
- `xmin, ymin, xmax, ymax`: bounding box coordinates 

<p align="left">
  <img src="Sample_annotation.jpg" width="800">
<p align="left"><em>Fig. 2.</em> <em>Annotation example. (a) original image, (b) labeled image, (c) annotation file containing the image size (blue rectangle), object category (red rectangle), and bounding box coordinates (green rectangle).</em></p>

---

## 🔗 Dataset Download

The dataset is accessible upon request. Use the link below to download the Refined Ship Dataset.

**Google Drive link:**  
https://drive.google.com/file/d/1tYbOlJtAuWaVKsIrYprqcQt-ZjN_Tg2r/view?usp=sharing


---

## 🔬 Intended Use

This dataset is intended for:

- Ship detection in high-resolution remotely sensed imagery  
- Benchmarking deep learning models  
- Academic research in remote sensing and computer vision  

Not intended for commercial use.

---

## 📜 License

This dataset follows the usage terms of the original datasets it is derived from.

Users must comply with the licenses and terms of:

- **DOTA dataset**
- **TGRS-HRRSD dataset**

The refined dataset is released for **research and academic use only**.  
Commercial use is not permitted.

---

## 📚 Citation

If you use this dataset, please cite the following papers:

### Refined Dataset Paper
```bibtex
@article{Yildirim2025refinedShips,
  title   = {Deep convolutional neural networks for ship detection using refined DOTA and TGRS-HRRSD high-resolution image datasets},
  author  = {Yildirim, Esra and Kavzoglu, Taskin}
  journal = {Advances in Space Research},
  volume  = {75},
  number  = {2},
  pages   = {1871--1887},
  year    = {2025},
  doi     = {10.1016/j.asr.2024.10.028}
}
```

---

### DOTA Dataset Paper
```bibtex
 @inproceedings{Xia2018dota, 
  title     = {DOTA: A large-scale dataset for object detection in aerial images},
  author    = {Xia, Gui-Song and Bai, Xiang and Ding, Jian and Zhu, Zhen and Belongie, Serge and Luo, Jiebo and Datcu, Mihai and Pelillo, Marcello and Zhang, Liangpei},
  booktitle = {2018 IEEE/CVF Conference on Computer Vision and Pattern Recognition},
  year      = {2018},
  pages     = {3974--3983},
  doi       = {10.1109/CVPR.2018.00418}
}
```

---

### TGRS-HRRSD Dataset Paper
```bibtex
@article{Zhang2019hrrsd,
  title   = {Hierarchical and robust convolutional neural network for very high-resolution remote sensing object detection},
  author  = {Yuanlin Zhang and Yuan Yuan and Yachuang Feng and Xiaoqiang Lu},
  journal = {IEEE Transactions on Geoscience and Remote Sensing},
  volume  = {57},
  number  = {8},
  pages   = {5535--5548},
  year    = {2019},
  doi     = {10.1109/TGRS.2019.2900302}
}
```

---

## 📬 Contact
- For questions about the dataset, please contact:
- ✉️ esrayildirim@gtu.edu.tr
