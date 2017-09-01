Ant-arduino follows the [command pattern](https://en.wikipedia.org/wiki/Command_pattern). 

This allows implementations to be easily swapped without adjusting the messages too much. By keeping a uniform interface across multiple hardware interfaces, the library increases portability of user code. This also allows other libraries to be built on top with little worry about the underlying hardware. For example, my next library is going to be built entirely upon ant-arduino, therefore the underlying implementation does not matter.

![Library Layout](https://github.com/cujomalainey/ant-arduino/raw/master/img/library_layout.png)

