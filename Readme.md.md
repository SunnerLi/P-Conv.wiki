## P-Conv

[![Packagist](https://img.shields.io/badge/Pytorch-0.4.0-red.svg)]()
[![Packagist](https://img.shields.io/badge/Torchvision-0.2.0-red.svg)]()
[![Packagist](https://img.shields.io/badge/Python-3.5.2-blue.svg)]()

![](https://cdn-images-1.medium.com/max/2000/1*HUmj7An3CvGrJiTZAgiHBw.png)


Abstraction
---
This project is trying to re-produce the concept of the Nvidia's paper - Image Inpainting for Irregular Holes Using
Partial Convolutions. **You should notice that it's not the official implementation. Besides, this project doesn't re-produce the full result in the paper!** The next section will introduce the detail of this project.    

Introduction
---
**You should notice the difference of the dataset!!** In this repo, we try to use **Places365-Standard (not ImageNet)** to train the model from scratch since we don't have extra secondary storage to store whole ImageNet training data. The Place365-Standard dataset contains 1.8 millions images. Second, we use **MS-COCO 2014 training dataset** to fine tune the parameters. At last, we use **CelebA-HQ** and **MS-COCO 2014 testing dataset** to evaluate our performance.    

|   | Original paper  | Our implementation  |
|---|---|---|
|   |   |   |
|   |   |   |
|   |   |   |



       