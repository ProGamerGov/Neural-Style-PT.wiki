---

Currently, the following models are supported in addition to the default models: `VGG16_SOD_finetune`, `fcn32s-heavy-pascal`, `nyud-fcn32s-color-heavy`, `channel_pruning`, `vgg16_places365`, `vgg16_hybrid1365`, `VGG16-Stylized-ImageNet`. 

You can download any of these models that I have converted from Caffe to PyTorch here: https://drive.google.com/open?id=1i_KTrsCm4hr5gKQj-jCDicBERFmpgXmF

* Please note that the `VGG16-Stylized-ImageNet` model requires around a power of 2 increase to both content and style weights in order to achieve good results. 

---

The `fcn32s-heavy-pascal` and `nyud-fcn32s-color-heavy` models come from here: https://github.com/shelhamer/fcn.berkeleyvision.org

The `vgg16_places365` and `vgg16_hybrid1365` models come from here: https://github.com/CSAILVision/places365 

The `VGG16_SOD_finetune` model comes from here: https://www.cs.bu.edu/groups/ivc/Subitizing/model/VGG16/

The `channel_pruning` model comes from here: https://github.com/yihui-he/channel-pruning/

The `VGG16-Stylized-ImageNet` model comes from: https://github.com/rgeirhos/texture-vs-shape, https://github.com/rgeirhos/Stylized-ImageNet

---