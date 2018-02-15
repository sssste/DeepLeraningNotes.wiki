- TFGAN的API定义了各种各样的LOSS函数，包括了现今比较火的各种各样LOSS，比如WGAN，WGAN-GP的LOSS等等  
- 但是，很多情况下，我们需要根据需要修改或者定义自己的LOSS  

最基本的实现很简单，按如下定义：
```
def your_loss(gan_model, add_summaries=False):
    return 