# Resources
* [arXiv](https://arxiv.org/abs/1506.02640)
* [Youtube, TensorFlow KR 논문읽기 모임](https://www.youtube.com/watch?v=eTDcoeqj1_w&t=396s&list=PLlMkM4tgfjnJhhd4wn5aj8fVTYJwIpWkS&index=18)

# Abstract
#### 기존 Object detection 구조의 한계:
> Prior work on object detection **repurposes classifiers** to perform detection.

> Prior works are not **real-time object detection**.

#### 논문에서 제시하는 해결 방법:
> Instead, we frame object detection as **regression problem** to spatially separated bounding boxes and associated class probabilities.

> A single neural network predicts bounding boxes and class probabilities directly from full images in one evaluation..

# Introduction
#### 기존 시스템의 방법론과 단점:
> Curnent detection sytems repurpose classifiers perform detection.

> To detect an object...,

> 1) propose region of interest by using region proposal network.

> 2) run classifier on these proposed boxes.

> 3) refine the bounding box, eliminate duplicate detections and rescore the box based on other objects in the scene.

> These complex pipelines are **slow and hard to optimize** because each individual componet must be trained separately.(R-CNN)

> \* Fast R-CNN, Faster R-CNN은 첨부자료 참고.

#### YOLO의 차별성
> We reframe object detection as a single regression problem, straght from image pixels to bounding box coordinates and class probabilities.

> ... simultaneously predicts multiple bounding boxex and class probabilities .......

> ... trains full images and directly optimizes detection performance. 

#### 이로 인한 장점 세가지.

> First, YOLO is extremely fast.

> Base network runs at **45 fps** and Fast version runs at more than 150 fps.

> Second, YOLO reasons globally about the image when making predictions.

> ... sees the entire image during training and test time so it encodes **contextual information** about classes as well as their appearance.

> Third, YOLO learns **genealizable representations** of objects.
...

# Detail
#### Unified Detection

1) divides the input image in to S x S grid  
![](https://raw.githubusercontent.com/Deepest-Project/Greedy-Survey/master/Papers/Deformable%20Convolutional%20Networks/6.jpg)  
![](https://raw.githubusercontent.com/Deepest-Project/Greedy-Survey/master/Papers/Deformable%20Convolutional%20Networks/7.jpg)  
where R defines the 3 by 3 grid, w is the filter weight matrix, and x is the input feature map.


Then we add an extra offset parameter to change this to deformable convolution:  
![](https://raw.githubusercontent.com/Deepest-Project/Greedy-Survey/master/Papers/Deformable%20Convolutional%20Networks/8.jpg)  

This offset parameter is learned through a second convolutional network. The N on the following figure is 3 * 3 = 9 for the 3 by 3 deformable convolution case.
![](https://raw.githubusercontent.com/Deepest-Project/Greedy-Survey/master/Papers/Deformable%20Convolutional%20Networks/2.jpg)  

### Deformable RoI Pooling
As in the case of deformable convolutions, from the following vallina RoI pooling,  
![](https://raw.githubusercontent.com/Deepest-Project/Greedy-Survey/master/Papers/Deformable%20Convolutional%20Networks/9.jpg)  
we add an extra offset parameter to change this to deformable RoI pooling:  
![](https://raw.githubusercontent.com/Deepest-Project/Greedy-Survey/master/Papers/Deformable%20Convolutional%20Networks/10.jpg)  

This offset parameter is learned through a fully connected layer.  

### Deformable Position-Sensitive RoI Pooling
We obtain PS-RoI pooling from the RoI pooling equation by changing the x to x_{i,j}.  
In this case, the offset parameters are learned from a second convolutional network, following the spirit of Fast R-CNN.  
![](https://raw.githubusercontent.com/Deepest-Project/Greedy-Survey/master/Papers/Deformable%20Convolutional%20Networks/4.jpg)  

# Deformable Convolutional Networks
Both deformable convolutional layers and deformable RoI pooling layers have the same input and output dimensions as their vanilla versions. Thus, they can readily replace their vanilla counterparts. The resulting CNNs are called deformable ConvNets.
The main effect of adding these deformable layers is that the receptive field is adaptively adjusted according to the objects' scale and shape.  
![](https://raw.githubusercontent.com/Deepest-Project/Greedy-Survey/master/Papers/Deformable%20Convolutional%20Networks/5.jpg)  

# Experiments and Results
이 부분은 논문으로 대체합니다.

# Discussion
Parameter 개수가 많이 늘지는 않아 모델의 측면에서는 lightweight이지만, 구현이 상당히 귀찮은데 비해 성능 향상은 그리 높지는 않은 것 같습니다. Default convolution grid + offset으로 이원화하여 각각을 convolution layer로 나눠 학습하기 보다는 이 둘을 합쳐서 하나로 만들어보고 싶습니다.