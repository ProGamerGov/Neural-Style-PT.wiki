---

# Google Collab

---

## Setup

Go to: https://colab.research.google.com and select a new Python3 Notebook.

Collab lets you run terminal commands by adding the `!` character as the first character for the command.


### Github

To enable GPU usage navigate to: "Edit > Notebook settings" or "Runtime > Change runtime type" and select GPU as your Hardware accelerator. Note that you will have to reinstall neural-style-pt if you change your hardware accelerator. 


Create a new code cell, add the following code to it, then click the play button on the left side of the code cell:

```
!git clone https://github.com/ProGamerGov/neural-style-pt

!mv neural-style-pt/* .

!rm -rf neural-style-pt

!python3 models/download_models.py
```

If successful, then you should see an output similar to this:

```
Cloning into 'neural-style-pt'...
remote: Enumerating objects: 428, done.
remote: Total 428 (delta 0), reused 0 (delta 0), pack-reused 428
Receiving objects: 100% (428/428), 36.21 MiB | 45.27 MiB/s, done.
Resolving deltas: 100% (222/222), done.
Downloading the VGG-19 model
Downloading: "https://s3-us-west-2.amazonaws.com/jcjohns-models/vgg19-d01eb7cb.pth" to /root/.cache/torch/checkpoints/vgg19-d01eb7cb.pth
100% 548M/548M [00:16<00:00, 35.4MB/s]
Downloading the VGG-16 model
Downloading: "https://s3-us-west-2.amazonaws.com/jcjohns-models/vgg16-00b39a1b.pth" to /root/.cache/torch/checkpoints/vgg16-00b39a1b.pth
100% 528M/528M [00:16<00:00, 33.0MB/s]
Downloading the NIN model
All models have been successfully downloaded
```

If successfully, remove the commands from the code cell, so that you don't accidentally run them again.

After that's complete, test that your neural-style-pt installation works with the appropriate command based on your chosen hardware:


CPU:

```
!python3 neural_style.py -gpu c -backend mkl -image_size 64
```

GPU:

```
!python3 neural_style.py -gpu 0 -backend cudnn
```

To see what files exist on your Collab instance, click the arrow on the left side and select "Files". You can then choose to download, delete, or rename any of the files that you see.


---

Here's what your Python3 Notebook will look like before you start editing it: 

![](https://user-images.githubusercontent.com/10626398/68532923-1c2e0600-031b-11ea-8263-56a18c4739f3.png)


And zoomed in:

![](https://user-images.githubusercontent.com/10626398/68532925-1d5f3300-031b-11ea-9d1e-3e57f87b70af.png)

---


You can display an image in a code cell with the following code:

```
from IPython.display import Image
# Add any image from the list to inside the brackets after "Image", to display it
Image("out.png")
```

Other useful commands:

```
!ls   # Get list of items in a directory

!rm -rf <filename> # Delete specified file or directory 
```

---