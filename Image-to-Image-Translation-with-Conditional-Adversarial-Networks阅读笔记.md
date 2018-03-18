# Image-to-Image Translation with Conditional Adversarial Networks阅读笔记

作者设计了一个由一副图片生成另一幅图片的通用模型，由于不是对专用任务设计的模型，所以结构比较简单，与普通的encoder-decoder模型不同的是，借鉴了U-NET的结构，在e-decoder模型的基础上增加了skip的连接，认为x和y的背景是差不多的，所以skip用于学习背景内容  
![](https://github.com/sssste/DeepLeraningNotes/blob/master/i2i1.png)

### - L1正则化比L2正则化能产生更清晰的图像，L2会显得模糊

### - 对判别器输入作了修改，把图片分割成小块，比如64*64像素，对这些小块训练是真还是假，最后再平均结果得到整个图片的真假性