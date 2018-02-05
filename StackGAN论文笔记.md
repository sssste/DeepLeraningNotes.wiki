#  StackGAN: Text to Photo-realistic Image Synthesis with Stacked Generative Adversarial Networks

### 面临问题：
	简单添加上采样的layer结果不稳定，特别是对分辨率大的图片


### 思想：
把问题分解成两个容易训练的子问题：  
```
    1.Stage-I GAN生成低像素图片   
    2.用Stage-I的结果和文本作为输入，用 Stage-II GAN 生成高像素的图片  
```
提出了Conditioning Augmentation技术，稳定训练，增加的随机噪声导致的多样性。

### Conditioning Augmentation:
普通的text-embedding把文本embbed到点上，而作者则把它映射到一个高斯分布中，均值和方差由文本得到，并用KL散度正则化这个分布。这样，少量的数据能产生大量的样本对。
>![](https://github.com/sssste/DeepLeraningNotes/blob/master/2-1.png)


## Stage-I GAN：
		
condintioning variables  C0从高斯分布 N (μ0(φt), Σ0 (φt))中采样。
>![](https://github.com/sssste/DeepLeraningNotes/blob/master/2-2.png)

I是真实图片，t是text, φt是text-embedding,系数 λ = 1
>![](https://github.com/sssste/DeepLeraningNotes/blob/master/2-3.png)
### 生成器：
全连接层从text-embedding中得到均值和方差，从该分布中采样出 C0
>![](https://github.com/sssste/DeepLeraningNotes/blob/master/2-4.png)
			
 C0和噪声concatenated后通过上采样生成图片

### 判别器：
- 图片下采样成M×M×C大小
- embedding通过全连接层压缩到N维，然后复制成M×M×N份
- concat
- 1×1卷积核卷积，学习特征
- 全连接得到一个节点

## Stage-II GAN:
		
### 差别：  
    不加入噪声，用生成的低分辨率图片替代。用不同的全连接层训练均值方差，采样出C

### 生成器：  
- 跟S-I的判别器操作类似，得到concat
- 送入residual blocks
- 上采样成W×H的图像

### 判别器：  
与Stage-I GAN同理，只是输入图片的大小更大

>两个模型的判别器采用的是 matching-aware 的判别器，即送入的错误类型分为两种：  
>  - 错误text-embedding-正确的图片
>  - 正确的embedding-错误的图片



### 关于embedding:
	
使用的是
>Learning Deep Representations of Fine-Grained Visual Descriptions  

该篇论文的方法

**思想：**  
![](https://github.com/sssste/DeepLeraningNotes/blob/master/2-5.png)

v是图片，t是文本，y是分类标签，意思就是学习映射函数fv和ft，映射到标签空间Y，通过最小化上式来最小化映射和Y的差距。delta是0-1函数，不连续


**三种文本embedding模型**

1. 1D卷积   
>宽度为1,通道数等于字母数
2. 低层1D卷积，在高层用RNN，得到的特征是t个时刻RNN隐藏状态ht的均值
3. LSTM
实验发现第二个好用

### 细粒度的数据集

>Caltech-UCSD Birds dataset (CUB)


## 复现时候碰到的问题
1. 某一正态分布与标准正态分布KL散度化简结果如下  
![](https://www.zhihu.com/equation?tex=KL%28%5Cmu_1%2C%5Csigma_1%29%3D-log%5Csigma_1%2B%5Cfrac%7B%5Csigma_1%5E2%2B%5Cmu_1%5E2%7D%7B2%7D-%5Cfrac%7B1%7D%7B2%7D)
2. 作者的实现代码中CA网络不是直接学习方差，而是学习方差的对数