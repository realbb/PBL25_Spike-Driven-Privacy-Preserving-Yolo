# Spike-Driven Privacy-Preserving Object Detection
---
## 1. Project Overview

- **Project name**: Spike-Driven Privacy-Preserving Object Detection  
- **Project period**: 2025-09 – 2025-12  
- **Contributor**: Jeongheum Woo

**Project Goal**  
The goal of this project is to understand and reproduce, at the code level, the CrypTen-based 2-Party Computation (2PC) framework and YOLOv5-based object detection model proposed in the SecureV2X paper, and to experimentally evaluate changes in computation cost and accuracy when combining them with a Spiking Neural Network (SNN).

**Idea**  
FastSec-YOLO wraps a pre-trained YOLOv5 model with CrypTen’s MPC operations,  
then secret-shares the input image and model weights, so that:

- Each party holds only its own share of the image and weights, and  
- They jointly compute Convolution / BatchNorm / activation / Detect head operations in the encrypted (secret-shared) domain.

Since the backbone is a conventional ANN (Convolution + ReLU) structure, this project starts from the question:

> Is there room to replace the backbone with an SNN from the viewpoint of energy efficiency and computational cost?

---

## Key Results and Limitations

- Separated the YOLOv5 backbone and implemented experimental code that applies an SNN-style backbone using SpikingJelly.
- Quantitatively compared ANN vs. SNN backbone in terms of:
  - Changes in detection results (number of detections / confidence drop),
  - Increase in GFLOPs,
  - Increase in the number of layers.

From these experiments, we obtained a negative result:

> In the 2PC + YOLOv5 setting, a simple ANN→SNN replacement (conversion) is not sufficient to achieve the goal of “improving energy efficiency while maintaining performance.”

---

## Failure Analysis

- The backbone was simply replaced with an SNN without any retraining or finetuning,  
  so the YOLO head could not take into account the temporal/spike characteristics of the SNN features at all.
- As the SNN time-step \(T\) increases:
  - GFLOPs increase roughly by a factor of \(T\),
  - While detection performance actually degrades, leading to an unfavorable trade-off.


