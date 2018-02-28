# DCGAN，将CNN应用于GAN中的成功例子
[Unsupervised Representation Learning with Deep Convolutional Generative Adversarial Networks](https://arxiv.org/abs/-1511.06434)  
  
  将CNN应用于GAN网络中并不是一件简单的事情，该文提出了一种合适的CNN结构，使CNN能应用于GAN中。由于其性能良好，已经被用于很多GAN模型，而在论文中，作者也提出了许多宝贵的训练经验，值得借鉴。

## 模型结构
**生成器结构图：**
![](https://raw.githubusercontent.com/sssste/DeepLeraningNotes/master/pic/DCGAN1.bmp)  

###  用strided convolutions代替pool层
  - 即比如原来2×2的pooling用步幅(Strided)为2的卷积层代替 
  - 该方法能用于**判别器**和**生成器**中，可用于**upsampling**和**downsampling**  
  - 而判别器一般用的是大步幅(strided convolutions)的方式，而生成器一般用微步幅（fractional-strided)的方式上采样，有时也叫反卷积
  >补一个fractional-strided的图（来源网络，侵删）  
  >![](https://github.com/sssste/DeepLeraningNotes/blob/master/pic/DCGAN2.gif)  
  >用特征图中间插入0的方式padding
### 去掉**顶层卷积后**的全连接层
  - **但是不去掉一开始的全连接层，比如把生成器中把噪声投影并reshape**

### 其他参数
  - 将batchnorm用于生成器和判别器
  - **生成器中**所有的输出激活用ReLU,除了最后一层用Tanh
  - **判别器中**所有的输出激活用LeakyReLU


***

## 训练细节和经验
### 参数
>- 训练图像除了放缩到tanh激活函数的[-1,+1]范围之外，没有经过其他的预处理。  
>- 所有的模型都是通过小批量随机梯度下降法来训练的，小批量的大小是128。  
>- 所有的权重的初始化都是均值为0，标准差为0.02的正态分布。  
>- 在LeakyReLU激活函数中，所有模型的leay的斜率都设置为0.2。  
>- 使用Adam optimizer来调节超参数。学习速率为0.0002。Adam 的β1值（控制一阶导数的衰减值）保持在建议值0.9，会导致训练震荡和不稳定，将其减少至0.5可以帮助稳定训练。