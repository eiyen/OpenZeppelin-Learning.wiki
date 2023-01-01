> 参考资料：[OpenZeppelin - Setting up a new project](https://docs.openzeppelin.com/learn/setting-up-a-node-project)

# 1. 学习思路

这一部分，主要是学习如何搭建一个 Truffle 项目的环境，主要思路如下：

1. 搭建编程环境（node.js）。
2. 初始化 Hardhat 环境。
3. 更新至代码仓库。

# 2. 具体步骤

以上思路的具体执行如下：

1. 打开 VSCode.
2. 创建项目文件：依次执行以下命令 `git clone <仓库地址>` 和 `cd OpenZepplin-Learning`.
3. 检查 node 是否成功安装：输入命令 `node --version`，返回 `v16.17.0`.
4. 安装 hardhat: 输入命令 `npx install --save-dev hardhat` 自动安装 Hardhat 依赖包(该部分详见第二章)。
5. 执行 git 系列命令

## 2.2 git 系列命令

git 系列命令可以参考 [git 手册](https://docs.github.com/en/get-started/using-git/about-git)，很好理解。在这一场景中，我使用的 git 命令如下:

1. `git clone <仓库地址>`：克隆仓库。
2. `git add .`：暂存更改的文件。
3. `git config --global user.name "<用户名>"`：设置用户名。
4. `git config --global user.email <邮箱名>`：设置邮箱名。
5. `git commit`：保存所有暂存的文件，并为这一改变命名（第一次设置信息后，需要允许授权访问）。
6. `git push`：上传代码至仓库。

# 3. 问题

在学习的过程中，也会遇到一些问题，这些问题我会放在这里加以汇总。

## 3.1 WSL2无法访问

在第一章环境搭建的过程中，遇见了一个问题：我无法进入 WSL2 的环境中的进行编译。

具体描述请见 [Issue 2](https://github.com/eiyen/OpenZeppelin-Learning/issues/2).

## 3.2 git push 命令无响应

git push 命令无响应，可能是因为网络问题，也可能是因为个人信息没有填对。

具体解决方案，可以参考 [Issue 3](https://github.com/eiyen/OpenZeppelin-Learning/issues/2).

## 3.3 git commit 无法输入

在使用 git commit 后，会进入到 vim 页面，此时就需要通过一些简单的命令，来进入到 vim 页面的不同模式。

具体请见 [Issue 4](https://github.com/eiyen/OpenZeppelin-Learning/issues/4)