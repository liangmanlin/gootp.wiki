gootp 的核心库，提供类似erlang的supervisor,gen_server功能。

关于进程实现：

`Actor` 的实现，在第一版是使用interface实现的，后来发现这样没办法热更新，所有后面改为使用全局变量，作为 `Actor` 的回调模块。

**根据benchmark测试，使用全局变量函数会比原生函数的执行多消耗 1ns，如果你特别注重这个性能，尽量少使用，此举完全是为了热更新。**