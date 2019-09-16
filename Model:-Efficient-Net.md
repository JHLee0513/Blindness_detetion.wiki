# EfficientNet: Rethinking model scaling for Convolutional Neural Networks
This project extensively experimented with Google's recent _EfficientNet: Rethinking model scaling for Convolutional Neural Networks_

## Reasoning
When Deep Convolutional Neural Networks are designed, they are often constructed with a relatively small base model with fundamental building blocks. With consideration of more hardware, the base model is then widened, deepend, or increased in input size to scale to improve performance. In this paper, Mingxing et al. propose a compound scaling methodology to increase the model's width, depth, and image size in a linear scaling to improve its performance efficiently. Furthermore, a stronger baseline (EfficientnetB0) via NAS is found to build a family of neural nets called the _EfficientNet_.

## Main Findings

Compound scaling - scale width, depth, and image size with separate coefficients.

EfficientNetB0 - strong baseline model to apply compound scaling. Model found through Neural Architecture Search (NAS). Main building block of the model is the Mobile Inverted Bottleneck.

## Application

Efficient is used as the main feature encoder in this project, with regression (MSE) placed as the last layer.