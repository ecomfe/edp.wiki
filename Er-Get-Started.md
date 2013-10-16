## 安装edp

首先需要安装`edp`，命令是`npm install -g edp`，命令执行完毕之后，通过运行`edp --version`检查是否安装成功。

## 安装riaproject扩展

```bash
git clone https://github.com/ecomfe/edpx-ria.git
cd edpx-ria
npm install .
edp help riaproject
```

## 初始化项目

```bash
mkdir my-project
edp riaproject init
edp riaproject genpage /hello/world
```

此时目录中应该有一些默认初始化好的代码，例如：

> dep/ edp-webserver-config.js module.conf edp-build-config.js index.html src/