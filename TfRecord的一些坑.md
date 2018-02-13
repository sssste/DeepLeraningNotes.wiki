## TfRecord有三种数据类型：  
- Int64List
- FloatList
- BytesList

前两种类型处理的是**标量**，也就是一维列表。放入的数据类型是ndarray。
如果要放入张量，必须把张量flatten以后存入。这时候就可以用另外一个Int64List去存储一个"shape"的list,用于复原数据形状。