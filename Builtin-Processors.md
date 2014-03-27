edp很重要的一个功能就是通过`edp build -f`命令来发布项目，这个功能主要是由内置模块edp-build中的一些内置的Processor相互协作来完成的，本文主要介绍这些内置Processor的一些用法，以及如果想添加自己的Processor应该如何去做。

### Builtin Processor

所有的内置模块可以从[这里](https://github.com/ecomfe/edp-build/tree/master/lib/processor)找到，任何一个Processor在使用之前都需要创建它的实例，然后再调用`process`方法处理文件。创建实例的时候不同的Processor可能需要传递不同的参数，后续会介绍各个Processor所需要的参数。

```
var options = { ... };
var processor = new Processor( options );
processor.process( file, context, finish );
```

#### 文件选择

在执行`edp build -f`的时候，首先会扫描项目中的所有文件，然后按照`edp-build-config.js`中定义的`exports.exclude`过滤掉不需要的文件，剩下的文件集合我们称作`PROJECT_FILESET`。

Processor在执行之前，首先需要从`PROJECT_FILESET`选出它需要处理的文件，选择的方式有两种：

1. `exclude` + `include`的方式
2. `files`的方式（_1.0.0版本引入_）

对于第一种方式，首先按照`exclude`的定义从`PROJECT_FILESET`过滤掉不需要处理的文件，然后追加`include`里面定义的内容，然后交给Processor去处理。

对于第二种方式，依次检查`files`里面定义的pattern，如果是`include`类型的pattern，那么把`PROJECT_FILESET`符合该pattern的内容都放到`RESULT_FILESET`集合中去；如果是`exclude`类型的pattern（以!开头），那么从`RESULT_FILESET`中删除符合该pattern的内容，最后把`RESULT_FILESET`交给Processor去处理。

如果你很明确的知道自己应该处理哪些文件，其实用`files`是一个不错的方式，写起来会简单很多，例如：

```
{
    files: [ "src/common/css/main.less" ]
}

// vs

{
    exclude: [ "*.less" ],
    include: [ "src/common/css/main.less" ]
}
```

#### LessCompiler

### Custom Processor