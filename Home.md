# ESRF-2020 (Hands-on session)
## UNET Semantic Segmentation
Arxiv Link: [U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597)
UNet is a fully convolutional network(FCN) that does image segmentation. Its goal is to predict each pixel's class. UNet is built upon the FCN and modified in a way that it yields better segmentation in medical imaging.
![UNET](https://www.google.com/url?sa=i&url=https%3A%2F%2Ftowardsdatascience.com%2Freview-u-net-biomedical-image-segmentation-d02bf06ca760&psig=AOvVaw3BAbSYpo7Eer8zq6ERsxxm&ust=1580764454989000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCJDCntHks-cCFQAAAAAdAAAAABAO)

## Architecture
UNet Architecture has 3 parts:

* The Contracting / Downsampling Path
* The Expanding / Upsampling Path
* Bottleneck

### Downsampling Path:
It consists of two 3x3 convolutions (unpadded convolutions), each followed by a rectified linear unit (ReLU) and a 2x2 max pooling operation with stride 2 for downsampling. At each downsampling step we double the number of feature channels.

### Upsampling Path:
Every step in the expansive path consists of an upsampling of the feature map followed by a 2x2 convolution (“up-convolution”), a concatenation with the correspondingly feature map from the downsampling path, and two 3x3 convolutions, each followed by a ReLU.

### Skip Connection:
The skip connection from the downsampling path are concatenated with feature map during upsampling path. These skip connection provide local information to global information while upsampling.

### Final Layer:
At the final layer a 1x1 convolution is used to map each feature vector to the desired number of classes.

## Dataset:
Link:[Data Science Bowl 2018 Find the nuclei in divergent images to advance medical discovery](https://www.google.com/url?sa=i&url=https%3A%2F%2Fforums.fast.ai%2Ft%2Fkaggle-data-science-bowl-2018-find-and-segment-nuclei%2F9966&psig=AOvVaw2juK-l8r4ORcOweaW0QEmO&ust=1580764575916000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCOCmpYvls-cCFQAAAAAdAAAAABAD)