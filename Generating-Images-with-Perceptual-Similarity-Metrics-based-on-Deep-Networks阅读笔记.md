# Generating Images with Perceptual Similarity Metrics based on Deep Networks阅读笔记
## 概况
   作者认为，图形的无关转换和局部特点都可以用网络中的特征距离来测量。这是因为：卷积网络对于小的平滑变换不敏感，但是对纹理，线条却比较敏感。
   但是，单纯的用特征空间的距离去作为loss function，效果不会特别好，因为特征是图像空间压缩到特征空间，真实图片和生成图片可能会得到相同特征向量。因此要引入自然图片的先验。
   