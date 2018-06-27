## P-Conv
### The implementation of the partial convolution

[![Packagist](https://img.shields.io/badge/Pytorch-0.4.0-red.svg)]()
[![Packagist](https://img.shields.io/badge/Torchvision-0.2.0-red.svg)]()
[![Packagist](https://img.shields.io/badge/Python-3.5.2-blue.svg)]()

![](https://cdn-images-1.medium.com/max/2000/1*HUmj7An3CvGrJiTZAgiHBw.png)


Abstraction
---
This project is trying to re-produce the concept of the Nvidia's paper - [Image Inpainting for Irregular Holes Using Partial Convolutions](https://arxiv.org/abs/1804.07723). **You should notice that it's not the official implementation. Besides, this project doesn't re-produce the full result in the paper!** The next section will introduce the detail of this project.    

Introduction
---
**You should notice the difference of the dataset!!** In this repo, we try to use **Places365-Standard (not ImageNet)** to train the model from scratch since we don't have extra secondary storage to store whole ImageNet training data, and we do the pre-training for 20 epochs. The Place365-Standard dataset contains 1.8 millions images. Second, we use **MS-COCO 2014 training dataset** and **Pascal VOC 2007** to fine tune the model. The number of epoch in MS-COCO 2014 training is 200 and the number of epoch in Pascal VOC 2007 is 400.    

According to the concept of partial convolution, it's no influence to do the zero padding toward both image and mask. By this idea, we try to fine tune and measure the performance with size of 224 * 224. We also provide the traditional U-Net to evaluate the performance at the same time.        

For the last ,another points you should notice is that it's hard to re-produce the perfect result by using the hyper-parameters which paper had mentioned. Thus, we adopt two-stage training idea. In the first stage, the weight of style loss is set to 1 for 10 epoch. Next, the weight of style loss will be recovered as 120 for another 10 epoch which might avoid Fish Scale Artifacts.     

Usage
---
Two stage training:
```
$ python3 train.py --epoch 20 --batch_size 4 --image_folder ../ext/Place365_dataset/result --model_path pconv.pth --model_type pconv --record_time 100 --record_path pconv_1to20.csv --freeze False --lr 0.001 --lambda_style 1 
$ python3 train.py --model_type pconv --model_path pconv.pth --epoch 1000 --lr 0.0001 --lambda_style 120
```

Train U-Net:
```
$ python3 train.py --model_type unet --model_path unet.pth --epoch 3000 --lr 0.0001 --lambda_style 120
```

Result
---
The training loss curve is shown below. We record the loss for each 1000 iteration, and list the front 20 epoch.    
![](https://raw.githubusercontent.com/SunnerLi/partial/master/appendix/merge.png?token=AK99R3xvYG86Nr19bZvw6tUD2rHB0AjZks5bPJJmwA%3D%3D)
       