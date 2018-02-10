# 总览
以下几个是用于Tensorflow API：TFGAN中的几个LOSS的类型

- ACGAN LOSS
- Least Squares GAN LOSS
- modified LOSS (原作者Ian Goodfellow提出的修改损失）
- Wasserstein GAN LOSS
- mutual_information_penalty(源自InfoGAN)

## 几种模型的结构  
![](https://github.com/sssste/DeepLeraningNotes/blob/master/pic/ACGAN2.png)  
（图片来源于网络，侵删）

## modified LOSS  
- 对于**生成器**，一开始Goodfellow提出的loss function是：  
![](https://github.com/sssste/DeepLeraningNotes/blob/master/pic/modify1.svg)  
- 后来，改成了：  
![](https://github.com/sssste/DeepLeraningNotes/blob/master/pic/modify2.svg)  
- 两者虽然是等价的，但是转换为距离度量结果不一样，具体可参考WGAN的分析，实验发现后者效果更好,但在WGAN的论文里指出其实该形式也不合理  

***
## ACGAN LOSS
[Conditional Image Synthesis With Auxiliary Classifier GANs](https://arxiv.org/pdf/1610.09585)  
### 主要特点： 
- 判别器输出两种类型：真假、类别
- 用与类别一一对应的one-hot向量表示condition,与noise一并送入生成器
- 损失函数定义了如下两项： 

   ![](https://github.com/sssste/DeepLeraningNotes/blob/master/pic/ACGAN1.png)

- Ls用于分辨真假，Lc用于分辨类型  
   **判别器loss:** 最大化Ls+Lc  
   **生成器loss:** 最大化Lc-Ls  
- 也即是说判别器和生成器都共同致力于让分类更准确
***  
## Wasserstein GAN LOSS（WGAN）
###  mode collapse（模式崩溃)
>&emsp;&emsp;mode collapse：一般的数据都是多模(multimode)的,也就是说，在某些数据点附近，数据的数量会比较大。比如有一个数据集：记录的是澳大利亚Alice Spring和南极点在夏天时候的数据，如下图  
![](https://github.com/sssste/DeepLeraningNotes/blob/master/pic/WGAN1.svg)  
&emsp;&emsp;可以看到数据分布在两个峰值处。而我们如果想预测一下某年夏天可能出现的温度（没有指定地点），那么理想的预测结果应该是35度左右和-20度左右的概率值分别是50%和50%。但是实际上GAN训练的网络产生的结果可能是某个峰值的概率非常大，而另一个峰值的概率非常小的情况。  

而WGAN解决了以下几点问题：  
>- 彻底解决GAN训练不稳定的问题，不再需要小心平衡生成器和判别器的训练程度
>- 基本解决了collapse mode的问题，确保了生成样本的多样性 
>- 训练过程中终于有一个像交叉熵、准确率这样的数值来指示训练的进程，这个数值越小代表GAN训练得越好，代表生成器产生的图像质量越高（如题图所示）  
>- 以上一切好处不需要精心设计的网络架构，最简单的多层全连接网络就可以做到

对WGAN的分析可以参考：[令人拍案叫绝的Wasserstein GAN](https://zhuanlan.zhihu.com/p/25071913)  




***

## Least Squares GAN LOSS
[Least Squares Generative Adversarial Networks](https://arxiv.org/pdf/1611.04076.pdf)  
### 主要特点：

