edp很重要的一个功能就是通过`edp build -f`命令来发布项目，这个功能主要是由内置模块edp-build中的一些内置的Processor相互协作来完成的，本文主要介绍这些内置Processor的一些用法，以及如果想添加自己的Processor应该如何去做。

### 目录

* [Builtin Processor](#builtin-processor)
	* [文件选择](#%E6%96%87%E4%BB%B6%E9%80%89%E6%8B%A9)
	* [LessCompiler](#lesscompiler)
	* [StylusCompiler](#styluscompiler)
	* [CssCompressor](#csscompressor)
	* [JsCompressor](#jscompressor)
	* [ModuleCompiler](#modulecompiler)
	* [PathMapper](#pathmapper)
	* [TplMerge](#tplmerge)
	* [AddCopyright](#addcopyright)
* [Custom Processor](#custom-processor)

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
2. `files`的方式（**1.0.0版本引入**）

对于第一种方式，首先按照`exclude`的定义从`PROJECT_FILESET`过滤掉不需要处理的文件，然后追加`include`里面定义的内容，然后交给Processor去处理。

对于第二种方式，依次检查`files`里面定义的pattern，如果是`include`类型的pattern，那么把`PROJECT_FILESET`符合该pattern的内容都放到`RESULT_FILESET`集合中去；如果是`exclude`类型的pattern（以!开头），那么从`RESULT_FILESET`中删除符合该pattern的内容，最后把`RESULT_FILESET`交给Processor去处理。

如果你很明确的知道自己应该处理哪些文件，其实用`files`是一个不错的方式，写起来会简单一些。

#### LessCompiler

顾名思义，是用来处理`less`文件的，但是又不仅仅是用来处理`less`文件的，除了上面提到的文件选择参数`exclude`, `include`, `files`之外，还支持如下三个参数：

1. `entryExtnames`
2. `compileOptions`
3. `less`

**entryExtnames**的类型是`string`或者`Array.<string>`。如果是`string`的话，应该是以逗号分割的扩展名，例如：`html,htm,phtml,tpl,vm`；如果是`Array.<string>`的话，数组中的每一项应该是一个扩展名，例如：`[ 'html', 'htm', ... ]`。

**compileOptions**的类型是`Object`，用来给`less`编译的时候传递编译参数，默认会传递如下两个参数：

```
{
    paths: [ less file's directory ],
    relativeUrls: true
}
```

如果想了解`less`还支持哪些参数，可以查看`less`相关的代码。不过比较常用的一个参数是`compress`，如果设置为`true`，那么编译出来的是css是压缩的，用来部分代替CssCompressor的功能。

**less**的类型是自定义的`less`模块，因为`edp-build`有自己依赖的`less`版本，如果你的项目不想使用那个版本的话，那么可以自己提供一个`less`模块：

```
// edp-build-config.js
new LessCompiler({
  less: require( "./tools/less" )
})
```

最后总结一下LessCompiler所做的事情是：

1. \*.less编译为\*.css
2. entryExtnames指定的那些文件，把`<link href="*.less">`替换为`<link href="*.css">`
3. \*.js中通过插件引用\*.less的地方修改为\*.css

#### StylusCompiler

StylusCompiler的功能跟LessCompiler类似，主要是处理`styl`后缀的文件。除了默认的参数之外，还支持如下的参数：

1. `entryExtnames`
2. `compileOptions`
3. `stylus`

**entryExtnames**请参考LessCompiler。

**compileOptions**的类型是`Object`，用来给`stylus`编译的时候传递编译参数，默认传递如下三个参数：

```
{
	paths: [ stylus file's directory ],
    pathname: 'stylus file's fullpath',
    use: this.compileOptions
}
```
如果想了解`stylus`还支持哪些参数，可以查看`stylus`相关的代码。不过比较常用的一个参数是`compress`，如果设置为`true`，那么编译出来的是css是压缩的，用来部分代替CssCompressor的功能。

**stylus**的类型是自定义的`stylus`模块，因为`edp-build`有自己依赖的`stylus`版本，如果你的项目不想使用那个版本的话，那么可以自己提供一个`stylus`模块，使用方式参考LessCompiler。

最后总结一下StylusCompiler所做的事情是（其实跟LessCompiler很像）：


1. \*.styl编译为\*.css
2. entryExtnames指定的那些文件，把`<link href="*.styl">`替换为`<link href="*.css">`
3. \*.js中通过插件引用\*.styl的地方修改为\*.css

#### CssCompressor

默认只处理*.css类型的文件，支持额外的参数：

1. `compressOptions`

**compressOptions**的类型是`Object`，是用来传递给`clean-css`的传递编译参数的。默认的参数值如下：

```
{
    "noAdvanced": true,  // clean-css的优化模式某些情况下存在问题，默认禁用
    "keepBreaks": true,  // 不压缩成一行
    "relativeTo": css file's directory
}
```
如果想了解`clean-css`还支持哪些参数，可以查看`clean-css`相关的代码。


#### JsCompressor

默认只处理*.js类型的文件，支持额外的参数：

1. `compressOptions`
2. `mangleOptions`
3. `sourceMapOptions`

**compressOptions**的类型是`Object`，如果不设置的话，默认值是：`{ "warnings": false }`。

**mangleOptions**的类型是`Object`，如果不设置的话，默认值是：`{ "except": [ 'require', 'exports', 'module' ] }`，也就是给变量重命名的时候，忽略这三个变量名。

**sourceMapOptions**的类型是`Object`，<del>现在不建议使用，功能支持的不完善</del>。


#### ModuleCompiler

#### PathMapper

#### TplMerge

#### AddCopyright

#### VariableSubstitution

> TODO

#### StringReplaceProcessor

> TODO

#### ManifestCompiler

> TODO

#### Html2JsCompiler

> TODO

#### MD5Renamer

> TODO

#### ReplaceDebug

> TODO

### Custom Processor