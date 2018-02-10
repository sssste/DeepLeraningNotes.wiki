### 在阅读[Wasserstein GAN](https://zhuanlan.zhihu.com/p/25071913)的时候出现的几个数学概念。在许多论文也出现过，在这里记录一下。  

## KL散度和JS散度
   两者都是用来表征两个分布之间的距离的，定义如下：  
   **KL散度：**  
   ![](https://github.com/sssste/DeepLeraningNotes/blob/master/pic/KL.svg)  
   特点：  
   - 非对称，交换p1,p2结果不同
   - 对于不重叠的部分，KL散度可能不存在  

   **JS散度：**  
   ![](https://github.com/sssste/DeepLeraningNotes/blob/master/pic/JS.svg)  
   特点：  
   - 对称
   - 当P1(x)=P2(x)=0时,JS散度为0
   - 若某个为0,另一个不为0,JS散度为常数log2

## 数学定义
**支撑集（support）** 其实就是函数的非零部分子集，比如ReLU函数的支撑集就是(0, +\infty)，一个概率分布的支撑集就是所有概率密度非零部分的集合。  
**流形（manifold）** 是高维空间中曲线、曲面概念的拓广，我们可以在低维上直观理解这个概念，比如我们说三维空间中的一个曲面是一个二维流形，因为它的本质维度（intrinsic dimension）只有2，一个点在这个二维流形上移动只有两个方向的自由度。同理，三维空间或者二维空间中的一条曲线都是一个一维流形。  
**测度（measure）** 是高维空间中长度、面积、体积概念的拓广，可以理解为“超体积”。

### 在WGAN分析的时候用到的一个定义：  
   当P1与P2的支撑集（support）是高维空间中的低维流形（manifold）时，P1与P2重叠部分测度（measure）为0的概率为1。
   也就是说，如果两个分布的支撑集都撑不满高维空间的话，那么他们基本上不会重叠。