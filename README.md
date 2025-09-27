Multi-Task Affect Recognition (Expressions + Valence/Arousal)

Assignment: A1 – Multi-Task Learning

This project trains image models to jointly:

classify 8 facial expressions, and

regress Valence and Arousal scores in [-1, 1].

We compare two ImageNet-pretrained backbones (shared feature extractor + dual heads):

ResNet-18

EfficientNet-B0

Outputs include training curves, a confusion matrix, validation metrics, and best checkpoints (kept locally by default).