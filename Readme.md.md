## P-Conv

[![Packagist](https://img.shields.io/badge/Pytorch-0.4.0-red.svg)]()
[![Packagist](https://img.shields.io/badge/Torchvision-0.2.0-red.svg)]()
[![Packagist](https://img.shields.io/badge/Python-3.5.2-blue.svg)]()

![](https://cdn-images-1.medium.com/max/2000/1*HUmj7An3CvGrJiTZAgiHBw.png)


Abstraction
---
This project is trying to re-produce the concept of the Nvidia's paper - [Image Inpainting for Irregular Holes Using Partial Convolutions](https://arxiv.org/abs/1804.07723). **You should notice that it's not the official implementation. Besides, this project doesn't re-produce the full result in the paper!** The next section will introduce the detail of this project.    

Introduction
---
**You should notice the difference of the dataset!!** In this repo, we try to use **Places365-Standard (not ImageNet)** to train the model from scratch since we don't have extra secondary storage to store whole ImageNet training data, and we do the pre-training for 20 epochs. The Place365-Standard dataset contains 1.8 millions images. Second, we use **MS-COCO 2014 training dataset** to fine tune the model. At last, we use **MS-COCO 2014 testing dataset** to evaluate our performance.    

Another points you should notice is that it's hard to re-produce the perfect result by using the hyper-parameters which paper had mentioned. Thus, we adopt two-stage training idea. In the first stage, the weight of style loss is set to 1 for 100 epoch. Next, the weight of style loss will be recovered as 120 for another 100 epoch which can avoid Fish Scale Artifacts.     

TODO
---
- [ ] Write the `pconv_eval.py` to evaluate the PSNR of the whole testing folder (For the specific model)
- [ ] Write the traditional U-Net (loss function is the same)
- [ ] Write the U-Net training code
- [ ] Write the `unet_eval.py` (Just as the same as `pconv_eval.py`)    
       