edp jshint是在jshint和node-jscs的基础上，基于我们的[JavaScript编码规范](https://github.com/ecomfe/spec/blob/master/javascript-style-guide.md)，配置了一些默认的参数，方便检查代码中可能存在的隐患。

## 使用方式

最常用的方式就是直接调用`edp jshint`，此时会递归的扫描当前目录下面的所有的js文件（忽略output, test, node_modules目录），然后依次检查得到的js文件。

如果想要忽略某些文件，可以在执行目录下面添加`.jshintignore`，文件的内容类似`.gitignore`，例如：

```
foo/**
bar/**
```

## 默认参数介绍

### jshint

1. <http://jshint.com/docs/options/>
2. <https://github.com/ecomfe/edp-lint/tree/master/lib/js/config.js>

### jscs

1. <https://github.com/mdevils/node-jscs>
2. <https://github.com/ecomfe/edp-lint/tree/master/lib/js/jscsrc.json>

## 如何解决jscs给出的warning

因为jscs大部分给出的是关于代码风格的问题，所以建议没有特殊情况的话，还是全部都修复掉。如果感觉人肉修复的工作量太大，可以期待 [edp fixjs](https://github.com/ecomfe/edp/issues/273) 的发布吧（发布日期待定）。

如果的确是不需要修复，可以在**项目目录**下面添加一个.jscsrc文件，覆盖默认的配置，从而避免一些warning的出现，例如：

```
{
    "requireDotNotation": null,     // a['b'] 和 a.b 都是允许的
    "validateLineBreaks": null,     // 不检查换行 LF CRLF 都是允许的
    "safeContextKeyword": null      // var anything = this 都是允许的
}
```

需要注意的是，覆盖默认配置的时候，如果不想要某条检查的规则，需要设置为`null`，其它类型的值都是不合法的。

## 如何解决jshint给出的warning

<http://www.jshint.com/docs/>

### 忽略单行

```
var a = 10;    // jshint ignore:line
```

### 忽略多行

```
/* jshint ignore:start */
var a = 10;
var b = 20;
/* jshint ignore:end */
```

### 文件内自定义的配置

```
/* jshint undef: true, unused: true */
/* global MY_GLOBAL_1, MY_GLOBAL_2  */
```

### .jshintrc

如果代码中多个文件大量出现重复的错误，比如：`Expected '===' and instead saw '=='.`，但是又不想每个文件都去修改的话，可以
通过在**项目目录**下面添加一个.jshintrc的配置文件，对于例子中的错误，可以把`eqeqeq`设置为`false`来避免这个问题。

```
{
    "eqeqeq": false
}
```

---

1.0.3版本的时候升级了一下jshint的依赖，从原来的jshint修改为自己维护的edp-jshint。主要的改动是给jshint新增了一个配置项：`camelcaseignore`

也就是当 `camelcase:true` 的时候，可以对一些变量增加白名单，避免warning的出现。例如：

    "camelcaseignore": [
        "var_args",
        "zhidao_native",
        "/(opt|FLAGS|ECMA|ESL|BAIDU)_/"
    ]

这种用法常见的场景是这样子的：
predef里面定义了一些第三方提供的全局变量，例如：”predef”: [ “BAIDU_DUP_define”, “ECMA_define” ]

代码中直接调用`BAIDU_DUP_define()`或者`ECMA_define()`会有warning提示，为了规避这个问题，可以把
它们放到 `camelcaseignore` 里面去。

---

不过需要注意的是，如果没有特殊的原因，不建议去做自定义的配置，而是要尽量去修复edp jshint发现的问题。以下情况不属于特殊的原因：

1. 排期紧，来不及修改
2. 对功能没有影响，不需要修改

### Enforcing options

通知jshint多检查一些内容，可能会输出很多警告.

|配置项|描述|edp jshint默认值|默认值解释|
|-----|---|---------------|---------|
|bitwise|禁止使用`^`或者`｜`操作符，因为在JS中这种用法并不常见，大部分情况下都是因为手误把`&&`写成了`&`|false|不禁止，可以使用|
|camelcase|强制所有的变量命名遵循驼峰规范或者常量命名的方式|true|遵循编码规范|
|curly|禁止省略大括号即便循环或者分支里面只有一条语句|true|遵循编码规范|
|eqeqeq|禁止使用`==`或者`!=`，推荐使用`===`或者`!==`|true|遵循编码规范|
|es3|是否使用ECMAScript3的规范|true|需要支持低版本的IE浏览器|
|forin|禁止使用`for in`表达式|false|允许使用|
|freeze|禁止修改原生对象prototype中的方法|true|禁止修改|
|immed|Prohibits the use of immediate function invocations without wrapping them in parentheses. |true|方便代码的理解|
|latedef|禁止出现先使用，后定义的情况出现|nofunc|遵循编码规范，排除函数的声明。例如允许：<br>a();<br>function a(){}|
|newcap|构造函数的首字母大写|true|遵循编码规范|
|noarg|禁止使用arguments.caller和arguments.callee|true|影响JS引擎对代码的优化|
|noempty|This option warns when you have an empty block in your code|true|方便维护代码|
|nonbsp|This option warns about "non-breaking whitespace" characters.|true|对于非utf-8编码的页面可能会有影响|
|nonew|禁止忽略构造函数的返回值，例如：`new MyConstructor();`应该修改为`MyConstructor()`|true|遵循编码规范|
|plusplus|禁止使用`++`和`--`|false|允许使用|
|quotmark|双引号，单引号|single|遵循编码规范|
|undef|禁止使用显式未声明的变量，对比`latedef`。如果所使用的变量在另外的文件中定义的，可以使用`/*global ... */`来声明|true|避免拼写错误，以及不小心创建了全局变量|
|unused|未使用的变量给出警告|vars|对于定义未使用的局部变量给出警告|
|strict|所有的函数运行在ES5的strict模式|false|对开发有影响|
|maxparams|最多的形参个数|20|应该足够了|
|maxdepth|This option lets you control how nested do you want your blocks to be|6|太多了就需要重构代码了|
|maxlen|每行代码的最多字符数|120|遵循编码规范|

### Relaxing options

通知jshint少检查一些内容，可能会减少警告的输出.


|配置项|描述|edp jshint默认值|默认值解释|
|-----|---|---------------|---------|
|asi|语句末尾缺少分号的时候，忽略警告|false|该加分号的地方还是要添加的|
|boss|This option suppresses warnings about the use of assignments in cases where comparisons are expected.|true|允许这种写法<br>for (var i = 0, person; person = people[i]; i++) {}|
|debug|忽略debugger语句|false|禁止出现debugger|
|eqnull|忽略`== null`的警告，参考`eqeqeq`|true|允许`null == undefined`|
|esnext|使用ES6的语法|false|太高级了，用不来|
|evil|忽略时候eval时候的警告|false|遵循编码规范，禁止使用eval|
|expr|suppresses warnings about the use of expressions where normally you would expect to see assignments or function calls.|true|不懂|
|funcscope|忽略在内部作用域定义变量但是在外部作用域使用相关变量的警告|false|遵循编码规范|
|globalstrict|忽略全局strict模式下面的警告|false|太高级了，用不来|
|iterator|忽略使用`__iterator__`的警告|false|浏览器支持的问题|
|lastsemic|忽略缺少分号的警告|true|常见的写法：<br>var name = (function() { return 'Anton' }());|
|laxbreak|忽略不安全的换行符导致的警告|true|遵循编码规范，减少无意义的报警|
|laxcomma|忽略逗号前置编码风格的警告|false|遵循编码规范|
|loopfunc|忽略循环体中定义函数的警告|false|不允许，很容易出现跟预期不一致的代码|
|multistr|忽略多行字符串的警告|false|遵循编码规范|
|proto|忽略使用`__proto__`的警告|false|不允许使用，因为兼容性的问题|
|shadow|忽略覆盖外层作用域同名变量的警告|true|常见的写法|
|sub|suppresses warnings about using [] notation when it can be expressed in dot notation|true|从接口中获取数据的时候，经常有 item['foo_bar'] 的写法|
|supernew|忽略一些奇怪构造函数的警告|false|遵循编码规范|
|validthis|忽略在非构造函数中使用`this`的警告|true|常见的写法|

### Environments

通知jshint预定义一些全局变量


|配置项|描述|edp jshint默认值|默认值解释|
|-----|---|---------------|---------|
|browser|document,navigator等等|true|不解释|
|devel|console,alert等等|true|不解释|
|wsh|ActiveXObject,XDomainRequest等等|true|不解释|
|nonstandard|escape,unescape等等|true|不解释|
|jquery|$,jQuery等等|true|不解释|
|jasmine|it,describe等等|true|不解释|

couch,dojo,mootools,node,phantom,prototypejs,rhino,worker 默认是false，如果需要的话，可以在项目的`.jshintrc`文件中设置为true。