> 参考资料：[Developing smart contracts](https://docs.openzeppelin.com/learn/developing-smart-contracts)

# 1. 思路

这一部分，会站在为合约授权的角度，展示继承使用 OpenZepplin 合约与不使用 OpenZepplin 合约的对比。

因此，整体脉络如下：

1. 写出一个赋值合约。
2. 介绍如何在不使用 OpenZepplin 的情况下，通过授权合约，改变对特定函数的访问权。
3. 介绍如何在继承 OpenZepplin Ownable 合约的情况下，改变对特定函数的访问权。

# 2. 实操



# 3. 问题

## 2.1 Hardhat 下 Solidity 的注释标签是如何使用的？

在教程代码中，有用到 @type 标签，好奇这一标签有什么含义。

详见 [Issue 7](https://github.com/eiyen/OpenZeppelin-Learning/issues/7)。

## 2.2 Solidity 的 event 事件是如何定义和调用的？

关于 event 事件的语法，我不太熟悉，需要多加掌握。

详见 [Issue 6](https://github.com/eiyen/OpenZeppelin-Learning/issues/6)。