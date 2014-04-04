EDP很重要的一个功能就是通过`edp build`来构建项目。在[构建过程](Build#%E6%9E%84%E5%BB%BA%E8%BF%87%E7%A8%8B)中，`处理`阶段，对资源的处理主要由一个或多个Processors完成。Processor直接是链式的串行处理过程，每个Processor处理的是上一个Processor处理后的结果。

本文主要介绍EDP内置的Processors的一些用法，以及如何自定义自己的Processor。

### 目录

* [文件选择](#%E6%96%87%E4%BB%B6%E9%80%89%E6%8B%A9)
* [Builtin Processor](#builtin-processor)
	* [LessCompiler](#lesscompiler)
	* [StylusCompiler](#styluscompiler)
	* [CssCompressor](#csscompressor)
	* [JsCompressor](#jscompressor)
	* [ModuleCompiler](#modulecompiler)
	* [PathMapper](#pathmapper)
	* [TplMerge](#tplmerge)
	* [AddCopyright](#addcopyright)
	* [不常用的Processor](#%E4%B8%8D%E5%B8%B8%E7%94%A8%E7%9A%84processor)
* [Custom Processor](#custom-processor)

### 文件选择

构建的`输入`阶段，`edp builder`会扫描项目中的所有文件，然后根据`配置文件`中定义的`exports.exclude`过滤掉不需要的文件，剩下的文件集合我们称作`BUILD_FILES`。

在`处理`阶段，每个`Processor`在执行之前，需要从`BUILD_FILES`中选出它需要处理的文件。完成文件选择后，`Processor`将对`PROCESS_FILES`中的每个文件进行处理。

`Processor`的文件选择方法如下：

#### files属性

该属性从 **1.0.0版本** 开始引入。

通过`Processor`的`files`属性可以为`Processor`选择需要处理的文件。`files`是一个`Array`，其中每一项是一个符合glob规则的`pattern string`。

每个`Processor`在开始处理前，其要处理的文件是一个`空集`，我们称作`PROCESS_FILES`。通过`files`的每一项`pattern` **按顺序** 选择文件。

- 如果`pattern`不以`!`开头，从`BUILD_FILES`中选出符合该`pattern`的文件放入`PROCESS_FILES`
- 如果`pattern`以`!`开头，从`PROCESS_FILES`中将符合该`pattern`的文件排除

```javascript
new LessCompiler({
    files: [
        '*.less',
        '!test/**/*.less'
    ]
})
```

Processor在执行之前，首先需要从`PROJECT_FILESET`选出它需要处理的文件，选择的方式有两种：

1. `exclude` + `include`的方式
2. `files`的方式（**1.0.0版本引入**）

对于第一种方式，主要是按照`exclude`的定义从`PROJECT_FILESET`过滤掉不需要处理的文件，不过前提是`include`的定义不包含那些需要过滤的文件，然后交给Processor去处理。例如：如果我写了`exclude: [ 'a.js' ]`，同时也写了`include: [ 'a.js' ]`，那么因为`include`里面有`a.js`的定义，所以`a.js`最后会被保留下来，不会被过滤掉。

对于第二种方式，依次检查`files`里面定义的pattern，如果是`include`类型的pattern，那么把`PROJECT_FILESET`符合该pattern的内容都放到`RESULT_FILESET`集合中去；如果是`exclude`类型的pattern（以!开头），那么从`RESULT_FILESET`中删除符合该pattern的内容，最后把`RESULT_FILESET`交给Processor去处理。


### Builtin Processor

所有的内置模块可以从[这里](https://github.com/ecomfe/edp-build/tree/master/lib/processor)找到，任何一个Processor在使用之前都需要创建它的实例，然后再调用`process`方法处理文件。一些常用的Processor有自己的默认参数，因此大部分情况下创建实例的时候不需要传递任何参数，不过后续我们还是会介绍一下它的默认参数和可选参数。

```
var options = { ... };
var processor = new Processor( options );
processor.process( file, context, finish );
```



#### LessCompiler

顾名思义，是用来处理`less`文件的，但是又不仅仅是用来处理`less`文件的，除了上面提到的文件选择参数`exclude`, `include`, `files`之外，还支持如下三个参数：

1. `entryExtnames`
2. `compileOptions`
3. `less`

**entryExtnames**的类型是`string`或者`Array.<string>`，**默认值**是：`html,htm,phtml,tpl,vm`。  
如果类型是`string`的话，应该是以逗号分割的扩展名，例如：`html,htm,phtml,tpl,vm`；如果类型是`Array.<string>`的话，数组中的每一项应该是一个扩展名，例如：`[ 'html', 'htm', ... ]`。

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

0. `files`
1. `compressOptions`

**files**的类型是`Array.<string>`，**默认值**是`[ '*.css' ]`。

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

0. `files`
1. `compressOptions`
2. `mangleOptions`
3. `sourceMapOptions`

**files**的类型是`Array.<string>`，**默认值**是`[ '*.js' ]`。

**compressOptions**的类型是`Object`，如果不设置的话，默认值是：`{ "warnings": false }`。

**mangleOptions**的类型是`Object`，如果不设置的话，默认值是：`{ "except": [ 'require', 'exports', 'module' ] }`，也就是给变量重命名的时候，忽略这三个变量名。

**sourceMapOptions**的类型是`Object`，<del>现在不建议使用，功能支持的不完善</del>。


#### ModuleCompiler

默认只处理*.js类型的文件，主要的工作是将匿名模块改成有名模块，另外，按照配置信息对代码进行一些合并的工作。

注意：如果最终发布的代码不需要对代码进行合并，那么就没有必要把匿名模块改成有名模块，因此也就没必要使用这个Processor。

这个Processor支持额外的参数：

1. `configFile`
2. `getCombineConfig`

**configFile**的类型是`string`，**默认值**是`module.conf`。

**getCombineConfig**的类型是`function(Object|null):Object`，也就是接收一个`Object`或者`null`类型的参数，返回值是`Object`类型，ModuleCompiler在读取**合并模块配置项**的时候，主要参考两个地方：

1. `module.conf`文件中的`combine`字段
2. `getCombineConfig`函数的返回值

当我们发现配置了`getCombineConfig`之后，就会调用这个函数，传递的参数是`module.conf`中`combine`字段的值。

---

当我们想要合并一些文件的时候，是以Module Id的维度来声明的。例如，当我们想要合并`src/common/main.js`中的代码，那么可以简单的在`module.conf`中配置：

```
{
    "combine": {
        "common/main": true
    }
}
```
合并的过程是递归处理的，也就是先找到`common/main`的一级依赖，把这些依赖的代码合并进来，然后再找二级依赖，三级依赖等等，最终把`common/main`所有的依赖都合并进来。

```
....
....

define( "common/main", function( require ) {
    ...
    ...
})
```

---

当我们在合并的过程中想要排除一些模块的时候，可以使用`exclude`或者`files`，例如：

```
{
    "combine": {
        "common/main": {
            "files": [ "!er/**" ]
        }
    }
}
```
也就是虽然`common/main`最终可能依赖了`er`的代码，但是不要合并进来，而是需要的时候再去按需加载。

---

当我们在合并的过程中想要显式的加入一些模块的时候，可以使用`include`或者`files`，例如：

```
{
    "combine": {
        "common/main": {
            "files": [ "esui/**" ]
        }
    }
}
```
也就是虽然`common/main`没有直接依赖`esui`的代码，但是在将来的某个时刻可能会用到，那么就先合并进来，这样子后续使用的时候就不需要重新去加载了。

#### PathMapper

PathMapper一般来说是最后一个Processor，主要是对最终输出的文件路径进行一些改动，主要是基于如下两个方面的考虑：

1. 项目中源码主要放在`src`目录，如果我们最终输出的代码里面还是保留`src`目录，就看起来很不正式
2. 对最终输出的路径进行一些改动，可以一定程度上降低因为浏览器或者CDN缓存导致没有获取最新资源的问题

这个Processor支持额外的参数：

1. `from`
2. `to`
3. `mapper`
4. `replacements`

**from**的类型是`string`，**默认值**是`src`。它用来设置应该替换哪个路径，一般都是配置成：`{ "from": "src" }`。

**to**的类型是`string`，**默认值**是`asset`。它用来设置应该替换为什么路径，一般都是配置成：`{ "to": "asset" }`，当然如果需要的话，也可以配置成：`{ "to": "asset-" + SvnRevision() }`。

**mapper**的类型是`function(string):string`，可以理解为是加强版的from和to，如果单纯的配置from和to无法满足需求的话，可以配置这个参数：`function( value ){ return value.replace( from, to ) }`。

**replacements**的类型是`Array.<Object>`，这个参数的**默认值**如下：

```
replacements: [
    { type: 'html', tag: 'link', attribute: 'href', extnames: pageEntries },
    { type: 'html', tag: 'img', attribute: 'src', extnames: pageEntries },
    { type: 'html', tag: 'script', attribute: 'src', extnames: pageEntries },
    { extnames: moduleEntries, replacer: 'module-config' },
    { extnames: 'less,css', replacer: 'css' }
]
```
前面三条规则应该可以猜出是什么意思，这里就不解释了；第四条规则指的是替换*.html中`require.config`的配置，比如把：`{ "baseUrl": "src" }`替换为`{ "baseUrl": "asset" }`；第五条规则是替换所有css文件中引用图片的路径。

替换的时候只是替换本地文件的路径，如果路径是远程的资源，比如`http://`, `https://`, `//`就不会，也不应该处理。

#### TplMerge

这个Processor的作用是合并项目中出现过的模板资源，这样子在发布状态下就会尽可能的减少模板的请求。

TplMerge支持的额外参数是：

1. `pluginIds`
2. `configFile`
2. `outputPluginId`
3. `outputType`

**pluginIds**的类型是`Array.<string>`，**默认值**是`[ 'tpl', 'er/tpl' ]`，数组中的每一项都是一个模板插件的Id，如果你的项目中模板插件的Id没有被包含在里面，那么就需要配置这个参数。

**configFile**的类型是`string`，**默认值**是`module.conf`。

**outputType**的类型是`string`，如果想要把合并之后的模板输出为一个AMD的模块，那么请把这个参数的值设置为`js`，设置其它的值是不接受的。

**outputPluginId**的类型是`string`，如果合并之后，如果想要把合并之后的模板输出为一个AMD的模块，那么请把这个参数值设置为一个模板插件的Id，例如`jstpl`。因为使用`xhr`的方式加载模板的插件跟使用`require`的方式来加载模板的插件应该是不一样的，所以需要单独设置一下这个参数的值。

注意：`outputType`和`outputPluginId`必须同时设置才会有效，否则没有效果。

如果我们把最终合并的模板输出为一个AMD的模块，那么就可以把模板也部署到Cookieless Domain下面了，不再受限于xhr的跨域问题的限制。

注意：如果需要输出为AMD的模块，那么主要的工作是由`html2js`这个npm package来完成的，因此TplMerge在一定程度上完成了Html2JsCompiler的工作。


#### AddCopyright

这个Processor就是给最终输出的文件头部添加一个版权声明，它支持的额外参数是：

1. `files`

**files**的类型是`Array.<string>`，**默认值**是`[ '*.css', '*.less', '*.js' ]`

如果在项目的根目录，也就是`module.conf`文件所在的目录下面存在`copyright.txt`，那么会把这个文件的内容放到最终输出的文件头部；如果没有这个文件的话，那么会用默认的版权声明信息：

```
'/*! ' + new Date().getFullYear() + ' Baidu Inc. All Rights Reserved */\n'
```

#### 不常用的Processor

下面的几个Processor从实际的项目中来看，都不太常用，因此这里不详细介绍它们的用法了。

VariableSubstitution，StringReplaceProcessor，ManifestCompiler，Html2JsCompiler，MD5Renamer，ReplaceDebug

### Custom Processor