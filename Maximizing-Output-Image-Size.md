---

## Multi-Scale Resolution:

When starting off, you want to maximize quality by using the L-BFGS optimizer and a non-pruned VGG model. After the image size gets too large and runs out of memory, then you start using Adam. After that runs out of memory, then you transition to the channel pruning/NIN models with Adam.

If you want to repeat the multiscale resolution script a few times to enhance output image quality, then you go back to step 1 when L-BFGS and your non-pruned VGG model run out of memory. This helps maximize output image quality.



CNNs like VGG models are biased towards texture: https://arxiv.org/abs/1811.12231
---