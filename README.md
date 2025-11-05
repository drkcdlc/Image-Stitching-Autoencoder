## 🏞 Improving Image Stitching Quality: Autoencoder-Based Noise Reduction and Color Correction

This project focuses on enhancing the quality of images produced by stitching algorithms. We utilize a **UNet-based Autoencoder** model to mitigate common visual defects such as **stitching artifacts**, **color mismatches**, and **residual noise** without losing structural image integrity.

---

### 🧠 Methodology and Model Architecture

The core enhancement is achieved using an advanced deep learning model:

1.  **UNet Architecture:** Features a UNet structure with **skip connections** for effective low-level feature preservation.
2.  **Attention and Residual Blocks:** The model incorporates **Residual Blocks** and **Multi-Scale Attention Mechanisms** (`multi_scale_attention`) for superior feature learning and performance.
3.  **Custom Loss Function:** A **Combined Color-Edge Loss** (`combined_color_edge_loss`) was developed, merging a novel **Color Calibration Loss** (handling HSV brightness differences) with an Edge-Aware Loss to achieve optimal results in minimizing seams and ensuring color uniformity.

---

### 📁 Project Structure

| File | Description |
| :--- | :--- |
| `m2-sc1.ipynb` | **Main Model Implementation.** Contains the UNet autoencoder, custom loss definitions, training loop, and evaluation metrics (SSIM, PSNR). |
| `simulation-of-stitching.ipynb` | **Data Augmentation/Simulation.** Scripts for pre-processing and simulating stitching defects (e.g., brightness discrepancies) to train the model effectively. |
| `Improving_Image_Stitching_Quality_Through_Autoencoder_Based_Noise_Reduction_and_Color_Correction (9).pdf` | **Research Paper.** Detailed report on the methodology, experiments, and results of the project. |

---

### 🔗 Datasets

The following public Kaggle datasets are used for training and evaluation:

| Dataset Name | Kaggle Link | Usage |
| :--- | :--- | :--- |
| **House Rooms & Streets Image Dataset** | [Link](https://www.kaggle.com/datasets/mikhailma/house-rooms-streets-image-dataset) | Source for high-quality (Ground Truth) street images for training. |
| **StreetImages** | [Link](https://www.kaggle.com/datasets/kutayertrk/streetimages) | Source for noisy/low-quality image inputs. |
| **ESTU Image Stitching** | [Link](https://www.kaggle.com/datasets/kutayertrk/estu-image-stitching) | Used for testing and visualization of input/output image pairs. |

---

### 📊 Performance Highlights

| Metric | Best Result |
| :--- | :--- |
| **SSIM** | 0.9910 |
| **PSNR** | 32.728 |

---

### ⚙️ Technologies Used

* **Python**
* **TensorFlow / Keras**
* **OpenCV**
* **NumPy**

---

### 👨‍💻 Authors

* **Kutay ERTÜRK**
* **Hasan BUDAK**
* **Prof. Ömer Nezih GEREK**

*(Eskişehir Technical University, Department of Electrical and Electronics Engineering)*