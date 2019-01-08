# Resources
* [arXiv](https://arxiv.org/abs/1703.06211)
* [Youtube, TensorFlow KR 논문읽기 모임](https://www.youtube.com/watch?v=RRwaz0fBQ0Y&list=PL0oFI08O71gKjGhaWctTPvvM7_cVzsAtK&index=2)
* [RoI Pooling](https://blog.lunit.io/2017/06/01/r-cnns-tutorial)
* [Position-Sensitive RoI Pooling](https://medium.com/@jonathan_hui/understanding-region-based-fully-convolutional-networks-r-fcn-for-object-detection-828316f07c99)
* [Official Code](https://github.com/msracver/Deformable-ConvNets)

# Abstract
기존 CNN 구조의 한계:
> Convolutional neural networks (CNNs) are inherently limited to model geometric transformations due to the fixed geometric structures in their building modules.

논문에서 제시하는 해결 방법:
> In this work, we introduce two new modules ..., **deformable convolution** and **deformable RoI pooling**.

# Introduction
기존 모델의 두 가지 단점:
> First, the geometric transformations are assumed fixed and known. Such prior knowledge is used to augment data, and design the features and algorithms.

> Second, handcrafted design of invariant features and algorithms could be difficult or infeasible for overly complex transformations, even when they are known.

이러한 단점의 원인:
>... a convolution unit samples the input feature map at fixed locations; a pooling palyer reduces the spatial resolution at a fixed ratio; a RoI pooling layer separates a RoI into fixed spatial bins, etc.

> ... all approaches still rely on the primitive bounding box based feature extraction.

Deformable Convolution:
> It adds 2D offsets to the regular grid sampling locations in the standard convolution.

> The offsets are learned from the preceding feature maps, via additional convolutional layers.

![](https://raw.githubusercontent.com/Deepest-Project/Greedy-Survey/master/Papers/Deformable%20Convolutional%20Networks/1.jpg)

Deformable RoI pooling:
