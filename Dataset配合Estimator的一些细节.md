**Esitmator**一般是用于定义模型的结构，损失函数，Optimizer之类的数据结构，其定义只需要一个个按照构造函数内的参数完成即可。

- Estimator的模型和输入是分离的，要实现数据的提取，需要先定义一个train_input_fn()函数来处理输入数据。  


## train_input_fn的输出参数和model_fn的输入参数
**这里，根据Estimator的类型，是会决定model_fn的输入参数，也就是说Estimator决定了:train_input_fn的输出种类=model_fn的输入种类，并且一一对应。（当然名字是可以改的，甚至意义也可以根据自己需要去定义）对于具体的Estimator的定义要求可以参考文档**  

举个栗子,目前基本上用到的Estimator有最基本的**tf.estimator**以及用于GAN模型的**tfgan.estimator.GANEstimator**两种：  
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