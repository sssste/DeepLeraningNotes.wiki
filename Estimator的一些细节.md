## Estimator
>**Esitmator**一般是用于定义模型的结构，损失函数，Optimizer之类的数据结构，它已经帮用户实现了许多功能，比如：自动保存模型参数Checkpoint;只需要输入优化器，不需要自己再去定义train_op之类的东西，就能根据优化器去自动作梯度下降，非常方便。其定义只需要一个个按照构造函数内的参数传入即可。主要要实现的东西其实就是一个model_fn，用来定义模型的结构（怎么去处理张量）。    

**Estimator怎么与输入数据的函数交互一开始容易混乱：**
- Estimator的模型和输入是分离的，要实现数据的提取，需要先定义一个train_input_fn()函数来处理输入数据。 
- 这个train_input_fn（不带括号）会作为Estimator.train(),Estimator.evaluate(),Estimator.predict()的参数传入，剩下的什么优化，predict之类的过程，Estimator会根据model_fn的具体结构去给出结果，根据train_input_fn提供各种batch的数据。  


## train_input_fn的输出参数和model_fn的输入参数
**这里，根据Estimator的类型，是会决定model_fn的输入参数，也就是说Estimator决定了:train_input_fn的输出种类=model_fn的输入种类，并且一一对应。（当然名字是可以改的，甚至意义也可以根据自己需要去定义）对于具体的Estimator的定义要求可以参考文档**  

举个栗子,目前基本上用到的Estimator有最基本的**tf.estimator**以及用于GAN模型的**GANEstimator**两种：  
### tf.estimator的model_fn  
模型的定义格式如下：
```python
    def my_model_fn(  
       features, # This is batch_features from input_fn  
       labels,   # This is batch_labels from input_fn  
       mode,     # An instance of tf.estimator.ModeKeys  
       params):  # Additional configuration
```

- 其中**features**和**labels**要求为**train_input_fn的输出**（顺序不能颠倒）
- labels会影响计算loss，所以要输入什么奇奇怪怪的东西可以放进feature中（比如图片，序列，字符串...)
- mode会根据estimator调用的train,eval,predict各个方法时自动送入，这个estimator在调用这个函数的时候会自己传入，用来表征当前模型的状态(train,eval,or predict)
- params是声明Estimator对象的时候传入的一个参数
```
classifier = tf.estimator.Estimator(
    model_fn=my_model,
    params={
        '参数名': 值,
    })
```
它是一个dict，有需要的时候可以用，可以保存一些模型参数或者配置信息之类的东西，看需要存储。

### GANEstimator的model_fn
   由于GAN的结构比较特别，分成生成器和判别器。所以它的model_fn也分成了两种：**generator_fn**和**discriminator_fn**  
- estimator要求train_input_fn的返回值有两个：**input_data**,**real_data**（顺序不能颠倒，官方文档中命名为noise,images，我认为不够泛化，这里input_data可以用一个**list**或者**dict**存放各种想要的输入，比如noise,condition之类的东西，这个**input_data会分别传入到generator_fn和discriminator_fn**。而real_data是真实的数据（比如真实的图片），**只会传入到discriminator_fn**。
- discriminator_fn会接受real_data或者由生成器生成的数据，这个Estimator已经作了实现，不需要再处理
两个model_fn的定义
```python
generator_fn（input_data,mode)
discriminator_fn（real_data,input_data,mode)

其中mode不是必须，如果有mode这个参数，Estimator会检测到，
并自动传入训练状态tf.estimator.ModeKeys，用于判断当前训练状态。
```
## Estimator的RunCofig
Estimator还有一个**config**的参数，这个东西很有用，用来确定Estimator的一些参数，比如：每过多少个epoch保存一个checkpoint，系统系最多保存多少个checkpoint，模型保存地址等等。其传入的是一个**tf.contrib.learn.RunConfig类**,其中常用到的参数是（其中step的意思指的是一个batch的数据，也就是一次梯度下降）：
- save_checkpoints_steps：每多少steps保存一次模型的参数
- save_checkpoints_secs：每多少分钟保存一次模型的参数（不能和上面的参数同时存在)
- keep_checkpoint_max：在硬盘内最多保存多少个checkpoint。超过了会自动替换掉最老的checkpoint
- save_summary_steps:每多少steps保存一次summary,就是Loss，accuracy之类的信息
- gpu_memory_fraction:控制能使用多少GPU显存，0~1之间，默认是1
- model_dir：模型保存的位置，一个目录


### 其他  
- 在train_input_fn能配合dataset API,tfrecord提高数据的读取速度，十分的方便
- dataset各种方法的使用顺序会影响结果，常见的有：
1. 先batch后shuffle，每个batch里面的元素位置不会发生变化;而先shuffle再batch，每个batch里的元素都是随机位置
2. repeat的实现事实上是初始化dataset，所以在内存上不会存储这么多倍的数据集。在shuffle后repeat，在每个repeate里都会重新shuffle,如果传入固定seed,则每个repeat里shuffle的结果都是一样的。