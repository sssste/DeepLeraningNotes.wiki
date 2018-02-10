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
