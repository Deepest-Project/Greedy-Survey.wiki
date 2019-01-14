# Resources

[arxiv](https://arxiv.org/abs/1501.00092)
[Youtube, TensorFlow KR 논문읽기 모임](https://www.youtube.com/watch?v=1jGr_OFyfa0)

# Abstract



# Introduction

## Prior Knowledge

**PSNR**: Peak Signal-to-noise ratio

(image1)

통상적으로 신호 대 잡음 비의 의미를 가지고 있지만, Image Restoration에서는 다른 의미를 가진다.
분모 부분의 MSE가 {원본 이미지 - 복원 이미지}의 L2 Loss로 들어가며, Loss(분모)가 작으면 PSNR이 커지기 때문에 PSNR은 Image Restoration의 품질을 측정하는 척도 중 하나이다.

**Bicubic Interpolation**

Image Upsampling(이미지 사이즈 키우기)를 할 때 쓰이는 방법 중 하나. [Wikipedia](https://en.wikipedia.org/wiki/Bicubic_interpolation)  
SRCNN, VDSR 등 pre-upsampling 기반의 SISR 기법에서 주로 사용되었으나, Interpolation은 그 비용이 적지 않고, 기존의 이미지에 대한 추가적인 정보를 전혀 제공하지 않는다는 지적 때문에 ESPCN 등의 post-upsampling SISR 기법들이 나오기도 하였다.

# Experiments and Results

## Experiments 

(image2)
**1. Patch Extraction**
Input Image를 같은 Size(논문에서는 33 * 33)의 Patch로 조각낸다.

**2. Patch Representation**
Conv1 - Relu1 Layer를 거쳐 두께 n_1의 feature map을 생성한다.

**3. Non-linear Mapping**
Conv2 - Relu2 Layer를 거쳐 두께 n_2의 feature map을 생성하며, 이는 모델에 nonlinearity를 모델에 부여하는 역할을 한다.

**4. Reconstruction**


## Results

# Discussion

## Sparse-Coding Based Method와의 비교