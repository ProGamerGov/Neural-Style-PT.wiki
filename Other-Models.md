---

Currently, the following models are supported in addition to the default models: `VGG16_SOD_finetune`, `fcn32s-heavy-pascal`, `nyud-fcn32s-color-heavy`, `channel_pruning`, `vgg16_places365`, `vgg16_hybrid1365`, `VGG16-Stylized-ImageNet`. 

You can download any of these models that I have converted from Caffe to PyTorch here: https://drive.google.com/open?id=1OGKfoIehp2MiJL2Iq_8VMTy76L6waGC8

* Please note that the `VGG16-Stylized-ImageNet` model requires around a power of 2 increase to both content and style weights in order to achieve good results. 

---

The `fcn32s-heavy-pascal` and `nyud-fcn32s-color-heavy` models come from here: https://github.com/shelhamer/fcn.berkeleyvision.org

The `vgg16_places365` and `vgg16_hybrid1365` models come from here: https://github.com/CSAILVision/places365 

The `VGG16_SOD_finetune` model comes from here: https://www.cs.bu.edu/groups/ivc/Subitizing/model/VGG16/

The `channel_pruning` model comes from here: https://github.com/yihui-he/channel-pruning/

The `VGG16-Stylized-ImageNet` model comes from: https://github.com/rgeirhos/texture-vs-shape, https://github.com/rgeirhos/Stylized-ImageNet


---

**VGG-19** by **VGG team**

The standard caffemodel from the original neural style, this one is installed with the included model download script. Creates good results without tweaking, but uses a high amount of resources even with smaller images.

Model file: vgg19-d01eb7cb.pth

Usable Layers: relu1_1, relu1_2, relu2_1, relu2_2, relu3_1, relu3_2, relu3_3, relu3_4, relu4_1, relu4_2, relu4_3, relu4_4, relu5_1, relu5_2, relu5_3, relu5_4

Basic command:

    python3 neural_style.py -style_image [image1] -content_image [image2] -output_image [outimage] -model_file models/vgg19-d01eb7cb.pth -content_layers relu1_1,relu2_1,relu3_1,relu4_1,relu5_1 -style_layers relu1_1,relu2_1,relu3_1,relu4_1,relu5_1

Source:

---


**CNN Object Proposal Models for Salient Object Detection** by **VGG16_SOD_finetune team**

Similar to VGG-ILSVRC-16, but tends to create more smooth/clean results. Same resource usage as VGG-16. Released in 2016.

Model file: VGG16_SOD_finetune.pth 

Layers used: relu1_1,relu2_1,relu3_1,relu4_1,relu5_1

Basic command:

    python3 neural_style.py -style_image [image1] -content_image [image2] -output_image [outimage] -model_file models/VGG16_SOD_finetune.pth -content_layers relu1_1,relu2_1,relu3_1,relu4_1,relu5_1 -style_layers relu1_1,relu2_1,relu3_1,relu4_1,relu5_1


Source: 

---