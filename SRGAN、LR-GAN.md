## SRGAN
```
- 同样也是单一图像的超分辨率化

  - 结合了resnet的特点设计了GAN（结构可以参考)
  - 用到了sub-pixel网络
  - 也是用到了三个损失，认为图像高频部分（细节）是通过feature loss来引导的，而主要的损失通过pixel-loss来引导，最后还有对抗损失

```


## LR-GAN: LAYERED RECURSIVE GENERATIVE ADVERSARIAL NETWORKS FOR IMAGE GENERATION

### 思想

- 通过先生成背景，再生成前景图片得到图片

```
- 结构基于DCGAN
- 用LSTM用于提取背景，前景特征
- 基于掩码操作
- 用6个特征表征仿射变换，特征输入一个网络学到掩码层
- 感觉这篇的效果不是太好
```