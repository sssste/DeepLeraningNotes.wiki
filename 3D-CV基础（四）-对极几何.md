![](https://github.com/sssste/DeepLeraningNotes/blob/master/pic/3DCV4.png)  
  
有时候，我们希望从两张视差图（同一时刻，不同角度拍下来的同一个物体）恢复出物体的3D形状，如下图  
![](https://github.com/sssste/DeepLeraningNotes/blob/master/pic/3DCV4-1.png)  
>C和C‘为不同角度的相机中心，同一个在两个图像平面里成像位置不一样，其中，两个相机中心的连线称为baseline,而baseline交于两个成像平面的点称为epipole（极点），而点在一个视角里的一个点对应的射线投影到另外一个视角后会形成一条线，叫epipolar line。

而有时候我们需要寻找**一个视角**里的**一个点**，在**另一个视角**里**对应的点**，只需要在epiipolar line里搜索即可，把搜索范围降到了一维,如下图，要在右图找与白点对应的点，只需要在黑线上搜索即可  
![](https://github.com/sssste/DeepLeraningNotes/blob/master/pic/3DCV4-2.png)  

