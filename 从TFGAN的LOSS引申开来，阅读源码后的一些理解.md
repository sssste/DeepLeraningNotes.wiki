- TFGAN的API定义了各种各样的LOSS函数，包括了现今比较火的各种各样LOSS，比如WGAN，WGAN-GP的LOSS等等  
- 但是，很多情况下，我们需要根据需要修改或者定义自己的LOSS  

最基本的实现很简单，按如下定义：
```
def your_loss(gan_model, add_summaries=False):
    loss=.....
    return loss
```
- 其中,gan_model就是tfgan的gan_model类。

### 然鹅
按照谷歌一贯的个性，官方实现的源码都不会像想像中这么简单，化简单为复杂（划掉）  
可以发现，官方实现的loss function的输入参数都不是gan_model，而是各种各样五花八门，为什么会这样呢？  

### namedtuple
这里先了解一下python的一种类:namedtuple  
namedtuple相当于C语言里的结构体**的声明**，其参数主要就两个：typename，field_names，分别表示类型名和数据成员名  
举个官方的栗子：
```python
    >>> Point = namedtuple('Point', ['x', 'y'])
    >>> p = Point(11, y=22)             # instantiate with positional args or keywords
    >>> p[0] + p[1]                     # indexable like a plain tuple
    33
    >>> x, y = p                        # unpack like a regular tuple
    >>> x, y
    (11, 22)
    >>> p.x + p.y                       # fields also accessible by name
    33
    >>> d = p._asdict()                 # convert to a dictionary
    >>> d['x']
    11
    >>> Point(**d)                      # convert from a dictionary
    Point(x=11, y=22)
    >>> p._replace(x=100)               # _replace() is like str.replace() but targets named fields
    Point(x=100, y=22)

```
可以看到，定义了一种坐标点的结构体point,里面**按顺序**存储了x,y两个成员参数  
namedtuple的返回值相当于返回了一种结构体类型，可以对其像构造函数一样构造。  

**实际上，gan_model就是一种namedtuple**,其参数如下：  
```python
    collections.namedtuple('GANModel', (
        'generator_inputs',
        'generated_data',
        'generator_variables',
        'generator_scope',
        'generator_fn',
        'real_data',
        'discriminator_real_outputs',
        'discriminator_gen_outputs',
        'discriminator_variables',
        'discriminator_scope',
        'discriminator_fn',
    ))
```