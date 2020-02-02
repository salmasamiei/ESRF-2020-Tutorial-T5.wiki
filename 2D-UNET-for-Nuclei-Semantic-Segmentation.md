
***
# ESRF-2020 Tutorial T5 (Hands-on session)
## UNET Semantic Segmentation
Arxiv Link: [U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597)


UNet is a fully convolutional network(FCN) for image segmentation. UNet is built upon the FCN and modified in a way that it yields better segmentation in medical imaging.
(![unet](https://miro.medium.com/max/1804/1*O2NbipwBOdTMtj7ThBNTPQ.png))

## Architecture
UNet Architecture has 3 parts:

* The Contracting / Downsampling Path.
* The Expanding / Upsampling Path.
* Bottleneck.

### Downsampling Path:
It consists of **two 3x3 convolutions** (unpadded convolutions), each **followed by a ReLU** (rectified linear unit) and a  **2x2 max pooling operation with stride 2** for downsampling. At each downsampling step, we double the number of feature channels.

### Upsampling Path:
Every step in the expansive path consists of an **upsampling** of the feature map followed by a **2x2 convolution** (“up-convolution” or "Transpose convolution"), a  **concatenation** with the correspondingly feature map from the downsampling path, and **two 3x3 convolutions**, each **followed by a ReLU**.

### Skip Connection:
The skip connection from the downsampling path is concatenated with a feature map during the upsampling path. These skip connections _provide local information to global information while upsampling_.

### Final Layer:
At the final layer, a  **1x1 convolution** is used to map each feature vector to the desired number of classes, followed by a **sigmoid ** function.

## Dataset:
 Data Science Bowl 2018 Find the nuclei in divergent images to advance medical discovery]
(https://www.kaggle.com/c/data-science-bowl-2018#description)
![DATASET](https://forums.fast.ai/uploads/default/original/2X/3/3563b067ce45471369f6d765d7186c1c95913eca.jpg)