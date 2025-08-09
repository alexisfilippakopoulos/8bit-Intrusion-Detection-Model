# 8bit-Intrusion-Detection-Model

## Problem Setting

We aim to deploy an intrusion detection neural network on an 8-bit microcontroller (STM32F091RC) for IoT environments. This task presents two main challenges:

- Severe hardware constraints — the MCU has only 128 KB flash and 32 KB SRAM, with no floating-point unit, so the model must be int8 quantized and extremely small.

- Class imbalance in the intrusion detection dataset, where attack types generate different traffic volumes, making training difficult

## Approach
We address these challenges by:

- Using a reduced version of the CICIoT2023 dataset (CICIoT2023-1M) with ≤150k samples per class (≈940k total).

- Treating the problem as an 8-class classification (benign + 7 attack categories).

- Data augmentation for minority classes ("Web" and "BruteForce") using CTGAN synthetic sample generation.

- Data preprocessing with scaling (Quantile Transformer) and PCA to reduce dimensionality from 46 to 29 features, helping both efficiency and MCU deployment.

- Designing a lightweight neural network: two dense hidden layers (32 and 16 neurons, ReLU) + an 8-unit softmax output.

- Training with regularization, learning rate scheduling, and early stopping to maximize performance while minimizing parameters.

- Applying Quantization-Aware Training (QAT) so the model learns to perform well under int8 constraints before final deployment.

## What We Did & How

- Data Preparation
    - Loaded and explored the CICIoT2023-1M dataset.

    - Balanced underrepresented classes with CTGAN synthetic flows.

    - Encoded labels with one-hot encoding.

    - Scaled features to a normal distribution using Quantile Transformer.

    - Reduced feature space to 29 components using PCA.

- Model Development

    - Built a small fully connected network optimized for low parameter count.

    - Used SGD with momentum, Nesterov acceleration, and weight decay for stable convergence.

- Quantization-Aware Training

    - Converted the model to a QAT version to mimic int8 execution during training.

    - Fine-tuned with AdamW optimizer to recover accuracy after quantization effects.

- Evaluation

    - Tracked loss, accuracy, and macro F1-score for both training and validation.

    - Assessed final performance using classification reports.