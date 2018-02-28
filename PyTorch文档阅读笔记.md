# PyTorch文档阅读笔记

### 一些细节点
- **使用Variable包装Tensor,Variable其实只是一个装Tensor的容器，可用于自动求导**
   ```python
   x = torch.randn(3)
   x = Variable(x, requires_grad=True)

   y = x * 2
   y.backward(...) #省略号里面shape要和y相同
   #此时
   x.grad  #可以得到梯度值
   ```

- **使用GPU**  
  如果单独对某些Variable或者Tensor存入GPU中，只需对其执行cuda()方法即可。(Variable和Tensor都右cuda()方法，先把Tensor放入GPU再用Variable包装，和先把Tensor放入Variable都能得到同样的结果) 
   ```python
   ten = torch.FloatTensor(2)
   ten_cuda = ten1.cuda()
   V = autograd.Variable(ten_cuda)
   #和下面能得到同样结果
   ten = torch.FloatTensor(2)
   V = autograd.Variable(ten)
   V = V.cuda()
   ```

- **继承torch.nn.Module来定义模型**
   通过继承该类并重写forward方法即可,不需要写反向传播
   ```python
   class Net(nn.Module):
   ...
      def forward(self,input):
      ...
   ...
   net=Net()
   #使用GPU，直接对Module调用cuda()方法即可使里面原定义好的参数放入GPU,(但调用后，对类内方法新创建的参数并不会自动放入GPU）
   net=net.cuda()

   #模型变成GPU以后，输入数据也要调用cuda方法
   net.forward(data.cuda())
   ```

   