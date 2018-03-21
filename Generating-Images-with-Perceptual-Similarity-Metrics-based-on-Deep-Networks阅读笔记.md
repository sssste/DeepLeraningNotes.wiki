# 概述
  - 作者认为，图形的无关转换和局部特点都可以用网络中的特征距离来测量。这是因为：卷积网络对于小的平滑变换不敏感，但是对纹理，线条却比较敏感。
  - 但是，单纯的用特征空间的距离去作为loss function，效果不会特别好，因为特征是图像空间压缩到特征空间，真实图片和生成图片可能会得到相同特征向量。因此要引入自然图片的先验。
   
# 变分自动编码机

编码器负责把图片x编码到隐空间z中(latent space)
>![](https://github.com/sssste/DeepLeraningNotes/blob/master/pic/vae1.bmp)  

而解码器则负责把隐向量z重新解码成图片x  
>![](https://github.com/sssste/DeepLeraningNotes/blob/master/pic/vae2.png)

此时损失函数为：  
>![](https://github.com/sssste/DeepLeraningNotes/blob/master/pic/vae3.png)  
Dkl指的是KL散度,而p(z）指的是先验分布，在这里就是由预训练分类器作为特征提取器而得到的特征空间

