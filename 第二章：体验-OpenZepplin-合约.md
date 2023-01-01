> 参考资料：[Developing smart contracts](https://docs.openzeppelin.com/learn/developing-smart-contracts)

# 1. 思路

这一部分，会站在为合约授权的角度，展示继承使用 OpenZepplin 合约与不使用 OpenZepplin 合约的对比。

因此，整体脉络如下：

1. 写出一个赋值合约。
2. 介绍如何在不使用 OpenZepplin 的情况下，通过授权合约，改变对特定函数的访问权。
3. 介绍如何在继承 OpenZepplin Ownable 合约的情况下，改变对特定函数的访问权。

# 2. 实操

一共需要写出4个合约和1个配置文件，分别是：

1. 基础合约 `Box.sol`；
2. 授权合约 `Auth.sol`； 
3. 使用授权合约的基础合约 `Auth-Box.sol`；
4. 继承 OpenZepplin Ownable 的合约 `Ownable-Box.sol`；
5. 配置文件 `hardhat.config.js`。

_**cm**_ 如果在实操代码的过程中，遇到不会的语法，可以先将其以 Issue 的形式记录下来，等到有需要时再去研究。

## 2.1 Box.sol

基础合约的逻辑，大致为：

1. 定义变量 `_value`;
2. 定义事件函数 `ValueChanged()`;
3. 定义函数 `store()` 并 emit 时间函数；
4. 定义函数 `retrieve()`.

其中，有一些地方我不太理解：

1. 为什么要定义事件函数？
2. 事件函数的声明和调用语法是什么？

## 2.2 

# 3. 问题

## 2.1 Hardhat 下 Solidity 的注释标签是如何使用的？

在教程代码中，有用到 @type 标签，好奇这一标签有什么含义。

详见 [Issue 7](https://github.com/eiyen/OpenZeppelin-Learning/issues/7)。

## 2.2 Solidity 的 event 事件是如何定义和调用的？

关于 event 事件的语法，我不太熟悉，需要多加掌握。

详见 [Issue 6](https://github.com/eiyen/OpenZeppelin-Learning/issues/6)。