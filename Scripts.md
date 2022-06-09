---

These are scripts which can be used to enhance neural-style-pt's capabilities.

---

[neural-dream](https://github.com/ProGamerGov/neural-dream)

- A PyTorch implementation of the DeepDream algorithm, based on neural-style-pt.

---

[neural_style_tile.py](https://gist.github.com/ProGamerGov/89693fc33e813ae9f63862f1d01b9369)

- Implements seamless tiling.

- See the included README for more info on the new parameters and how to use them.

---

[neural_style_hooks.py](https://gist.github.com/ProGamerGov/87ffdefc91afbca5a8f4e10a7b1f7b82)

- Use the `-use_hooks` parameter to use [forward hooks](https://pytorch.org/tutorials/beginner/former_torchies/nnft_tutorial.html#forward-and-backward-function-hooks) instead of layers to compute content and style loss. Everything else is exactly the same as the original.

- This version of neural-style-pt is meant more as a proof of concept to show that hooks can be used instead of layers.

---

[neural_style_hist_loss](https://gist.github.com/ProGamerGov/30e95ac9ff42f3e09288ae07dc012a76)

- Implements histogram loss layers using custom CUDA code as a separate layer type alongside content and style loss layers.

- See the included README for more info on the new parameters and how to use them.

---

[neural_style_mean.py](https://gist.github.com/ProGamerGov/9c2aa72f21f0f22c64d0a6ee7294cf3c)

- Implements mean loss layers as a separate layer type alongside content and style loss layers. Also implements optional histogram matching preprocessing.

- See the included README for more info on the new parameters and how to use them.


---

[neural_style_hist_loss.py](https://gist.github.com/ProGamerGov/30e95ac9ff42f3e09288ae07dc012a76)

- Implements histogram loss layers as a separate layer type alongside content and style loss layers.


- See the included README for more info on the new parameters and how to use them.

---

[neural_style_test_loss.py](https://gist.github.com/ProGamerGov/bc5c1a1277ae7286495f62b09bc2778a)

* This version of neural-style-pt comes with an easily modifiable loss module based on the content/style loss modules, that can be used to experiment.

* This script won't do anything new unless you create the loss function for the test loss module. It's meant for modders, researchers, and those looking to experiment with new loss functions.

---

[genekogan](https://github.com/genekogan)'s [neural-style-pt](https://github.com/genekogan/neural-style-pt)

* A PyTorch translation of: [neural_style_seg.lua](https://gist.github.com/ProGamerGov/bcbd27a3d2e431adb73ef158d9990d93)

* More info for [neural_style_seg.lua](https://gist.github.com/ProGamerGov/bcbd27a3d2e431adb73ef158d9990d93): https://github.com/jcjohnson/neural-style/wiki/Scripts#new-parameters

* There's a [histogram loss](https://github.com/genekogan/neural-style-pt/tree/histogram-loss) branch that implements histogram losses.

* There's also a [continuous masking](https://github.com/genekogan/neural-style-pt/tree/continuous-masking) branch.

---

[Python_Style_Transfer_GUI](https://github.com/spot92/Python_Style_Transfer_GUI)

* A GUI version of spot92's neural-style-pt.


---

spot92's [neural-style-pt](https://github.com/spot92/neural-style-pt)

* Changes the way image sizing works, based on: https://github.com/bmaltais/neural-style

---

[neural_style_deepdream.py](https://gist.github.com/ProGamerGov/a9f49e2a68d8d0bdb78e266c3ff20208)

* Adds `-deepdream_layers`, `-deepdream_weight`, `-deepdream_channels`, `-deepdream_channel_mode` parameters. 

- Unless `-deepdream_channels` is used, the entire chosen layer will be used for deepdream. 

- `-deepdream_channel_mode` will attempt to automatically select the strongest channels of the first value given to `-deepdream_channels`, while ignoring the other values.

- Allows for simultaneous DeepDream and style transfer.

---

[neural_style_time.py](https://gist.github.com/ProGamerGov/863a7128aaa27c2372b4e47d682870a9)

- Allows for accurate timing of how long neural-style-pt takes to run. 

- Elapsed time is printed every `-print_iter` times, and after the script has finished.

---

[neural_style_c.py](https://gist.github.com/ProGamerGov/e356bdcba4ceb9dbb08244f5191815ef)

* Implements `-content_channels`, `-style_channels`, `-content_channel_mode`, `-style_channel_mode`, and `-specific_content_channels` parameters. The content and style channel parameters let you pick how many channels you are going to strengthen or weaken. The channel model parameters let you choose between weakening channels, and strengthening channels. The specific content channels parameter lets you select specific content channels by their id, for strengthening or weakening.

* Implements the features of [`neural_bestchannels.lua`](https://gist.github.com/htoyryla/b7940d31d329ee6ffb67b3185f414b8e) and more. More info on this script can be found [here](https://github.com/jcjohnson/neural-style/wiki/Scripts).

---

[neural_style_labels.py](https://gist.github.com/ProGamerGov/8eb4cd6ba54e1c8273a754b665275bdd)

* A modified version of neural_style.py that prints what it thinks the content image contains, and then what it thinks the image being stylized is. 

* Every time the loss values are printed to the terminal, what it thinks the current image being stylized is.

* Label file is included in gist for default VGG-16, and VGG-19 models.

---

[Multiscale-Resolution-Scripts](https://github.com/ProGamerGov/Multiscale-Resolution-Scripts)

* A set of multires/multiscale resolution scripts which can easily be used with neural-style-pt and neural-style.


---


[Neural-Zoom](https://github.com/ProGamerGov/Neural-Zoom)

* The successor to the original Neural-Zoom. 

* Neural-Zoom let's you create an "infinite zoom" effect with Neural-Style, and other style transfer projects. 


---

[pytorch-convis
](https://github.com/ProGamerGov/pytorch-convis)


* A tool to visualize convolutional layer activations on an input image. 

---

[Neural-Tools](https://github.com/ProGamerGov/Neural-Tools)

* This project currently implements Scale Control, and Color Control (Luminance-Only style transfer, and color matching with histogram matching) in Neural-Style using external Python scripts. The external scripts allow for the features to be used on pretty much any other style transfer system. 

* The features come from the [Controlling Perceptual Factors in Neural Style Transfer](https://arxiv.org/abs/1611.07865) research paper.

* The Neural-Tools wiki (includes extensive usage information and results for comparison with normal style transfer), can be found [here](https://github.com/ProGamerGov/Neural-Tools).

---

[captum-tutorials](https://github.com/ProGamerGov/captum-tutorials)

* This project features implementations of neural style transfer written for PyTorch's Captum library.

---