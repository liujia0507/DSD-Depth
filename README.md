# DSD-Depth

**Enabling Low-Light Monocular Depth Estimation with Conditional Diffusion and Evolved Self-Distillation for Construction Scenes**

------

## 🔍 Overview

**DSD-Depth** is a monocular depth estimation framework tailored for **low-light and adverse visual conditions in construction scenes**.
 The method integrates:

- A **fine-tuned conditional diffusion model** for controllable adverse-condition image generation
- A **gradually evolved self-distillation strategy** to enhance depth prediction robustness
- A **large-scale construction-site dataset** with paired low-light / adverse images and depth annotations

The framework is designed to improve depth estimation accuracy under **severe illumination degradation and weather-induced distribution shifts**, which are common in real-world construction environments.

------

## ✨ Highlights

- **Conditional diffusion-based data generation**
   A fine-tuned conditional diffusion model is proposed to generate *paired* adverse-condition images (e.g., low-light, rainy) aligned with clear-day inputs.
- **Construction-oriented low-light depth dataset**
   A dedicated dataset comprising construction scenes with low-light images and corresponding depth maps is constructed.
- **Evolved self-distillation framework**
   A gradually evolved self-distillation strategy is introduced to iteratively refine depth estimation under adverse conditions.
- **State-of-the-art performance**
   The proposed method achieves SOTA performance in **relative mean error** and **ordinal (order) accuracy** metrics.

------

## 🧩 Method Visualization

<p align="center">   <img src="assets/image-20260105122902167.png" width="90%"> </p> <p align="center">   <img src="assets/image-20260105123230458.png" width="90%"> </p>

------

## 📦 Dataset Description

### 1. Conditional Diffusion Model Fine-Tuning Dataset

This dataset is used to fine-tune the conditional diffusion model for adverse-condition image synthesis.Download the dataset from [here](https://pan.baidu.com/s/1Xxw-WU-3BrfK_qv2XCo2DQ?pwd=AuN9).

| Scene Type | Training Samples | Validation Samples |
| ---------- | ---------------- | ------------------ |
| Low-light  | 1,544            | 1,476              |
| Rainy      | 1,519            | 1,437              |

------

### 2. Self-Distillation Framework Dataset

This dataset is constructed from **PLCC** and augmented using **ForkGAN** and **ControlNet** to support self-distillation experiments. Download the dataset from [here](https://pan.baidu.com/s/1aXuqoQEcfppy0reF6-oyiQ?pwd=nxrk).

| Subset Purpose               | Scene Type        | Sampling Times | Clear-day Images | Generated Low-light | Generated Rainy |
| ---------------------------- | ----------------- | -------------- | ---------------- | ------------------- | --------------- |
| Framework effectiveness      | Low-light         | 1              | 16,236           | 16,236              | 0               |
| Sample diversity analysis    | Low-light         | 3              | 16,236           | 48,708              | 0               |
| Generalization effectiveness | Low-light + Rainy | 1              | 16,236           | 16,236              | 16,236          |
| ForkGAN-plus (comparative)   | Low-light         | 1              | 16,236           | 16,236              | 0               |

------

## 🧪 Experimental Scope

The provided datasets support the following evaluations:

- Effectiveness of diffusion-based adverse image generation
- Impact of sampling diversity on depth distillation
- Cross-condition generalization (low-light ↔ rainy)
- Comparative analysis with GAN-based augmentation (ForkGAN-plus)

------

## 📌 Code Release Policy

> **Code Availability Notice**

The complete implementation of **DSD-Depth**, including training scripts, model checkpoints, and dataset processing pipelines, **will be released upon acceptance and publication of the corresponding paper**.

This repository currently serves as:

- A technical overview of the proposed method
- A reference for dataset composition and experimental design

------

## 📄 Citation

Citation information will be provided after the paper is officially published.