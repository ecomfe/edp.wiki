### 安装edp

首先需要安装`edp`，命令是`npm install -g edp`，命令执行完毕之后，通过运行`edp --version`检查是否安装成功。

### 安装edp的riaproject扩展

```bash
git clone https://github.com/ecomfe/edpx-ria.git
cd edpx-ria
npm install .
edp help riaproject
```

### 初始化项目

```bash
mkdir my-project
edp riaproject init
edp riaproject genpage /hello/world
```

此时目录中应该有一些默认初始化好的代码，例如：

> dep/ edp-webserver-config.js module.conf edp-build-config.js index.html src/

通过命令`edp ws start`启动`web server`，访问`http://localhost:8848/#/hello/world`，就能看到一个最基本的页面。

### 使用esui的控件

默认情况下，`riaproject`初始化的项目已经添加了`esui`的依赖，因此我们可以在模板中直接使用`esui`的控件，例如：

```html
<!-- src/hello/world.tpl.html -->
<div><div data-ui="type:Button;id:btn">Hello World</div></div>
```

对于比较复杂的控件，比如`esui Table`，除了在模板中添加对应的代码之外，还需要在`View`中补充需要的内容。例如：

```html
<!-- src/hello/world.tpl.html -->
<div data-ui="type:Table;id:table"></div>
```

我们还需要修改`src/hello/WorldView.js`，添加`esui Table`所需要的数据。

```javascript
HelloWorldView.prototype = {
  template: 'helloWorld',
  ...
  uiProperties: {
    table: {
      datasource: tbDataSource,
      sortable: true,
      columnResizable: true,
      followHead: true,
      breakLine: 1,
      select: 'multi',
      noDataHtml: '<p style="margin:0;">nothing</p>',
      fields: [
        ...
      ]
    }
  },
  ...
```

### esui数据初始化

上边的demo中，Table的数据是由`uiProperties.table.datasource`（Crumb是使用`path`，具体参考`esui`的[demo](https://github.com/ecomfe/esui/tree/master/demo)）来初始化的，如果Table初始化的数据需要异步获取，则可以将数据写入`Model.prototype.datasource`，然后去掉`uiProperties.table.datasource`字段。

```javascript
    //src/hello/HelloWorldModel.js
    var datasource = require( 'er/datasuorce' );
    ...
    function HelloWorldModel() {
        Model.apply( this, arguments );
    }

    HelloWorldModel.prototype = {
        // datasource不能是空对象，否则Model的处理逻辑有问题
        datasource: {
            tableData: datasource.remote(url,{
                method: 'POST',
                data: {'key': 'value'}
            })
        }
    };
```

我们还要在对应子模块下的html中加入一个替换标志`data-ui-*:@ModelPrototypeAttribute`，这样UIView的处理过程中`Model.datasource.tableData`才会作为options出现，但是最后会用`UIView.uiProperties`覆盖一次，所以`uiProperties.table`中`datasource`字段不要出现，Model初始化才有效。这个替换规则在`ef/doc/UIView.md`里边有说明，但是写错了，`datasource`属性的值应该是`this.model.get('users')`。

```html
    <!-- src/hello/HelloWorld.tpl.html -->
    <div data-ui="type:Table;id:table;datasource:@tableData"></div>
```

更多控件的使用方式可以参考`esui`的[demo](https://github.com/ecomfe/esui/tree/master/demo)

### model数据配置
`er/datasource.js`有两个常用的方法`constant`和`remote`，可用于设置`Model.datasource`。而`Model.prototype.datasource`的数据类型会影响到数据是如何进行配置的。静态数据的配置，并行、串行和嵌套的ajax方法如下。

使用`datasource对象`配置静态数据：
```javascript
    HelloWorldModel.prototype = {
        datasource: {
            //constant返回的是一个获取数据的函数，在model实例化后被执行
            path: datasource.constant([
                {
                    text: 'hello',
                    href: ''
                },
                {
                    text: 'helloworld',
                    href: ''
                },
            ]),

            status: datasource.constant({
                'new': '待审批',
                'pass': '预审批完成',
                'reject': '已拒绝'
            })
        }
    };
```

`model.datasource`串行配置数据：
```javascript
    HelloWorldModel.prototype = {
        // 通过一个数组来设置datasource将会串行配置数据
        datasource: [
            { 'config': require( './datasource' ).constant( 'config' ) },
            // remote方法会返回一个发起ajax请求的函数，在model实例化后被执行，这个函数再返回一个promise对象
            { 'list': require( './datasource' ).remote( '/model/list' ) },
            // 可以传入model进行一些自定义的处理
            { 
                 'personal': function ( model ) {
                     return datasource.remote( '/model/something' )().done( function ( result ) ) {
                         // 已经可以读取list的值
                         var list = model.get( 'list' );
                         model.set( 'attr', result.attr, { slient: true } );
                         return result;
                     });
                 }
            }
        ]
    };
```

`model.datasource`并行配置数据：
```javascript
    HelloWorldModel.prototype = {
        // 通过一个对象来设置datasource将会并行配置数据
        datasource: {
            'config': require('./datasource').remote('/model/config'),
            // 可以传入model进行一些自定义的处理
            'personal': function ( model ) {
                 return datasource.remote( '/model/something' )().done( function ( result ) ) {
                     console.log( model.get( 'config' ) );          // undefinded
                     model.set( 'attr', result.attr, { slient: true } );
                     return result;
                 });
            }
        }
    };
```

`model.datasource`嵌套配置数据
```javascript
    HelloWorldModel.prototype = {
        // 数组和对象进行嵌套
        datasource: {
            'one': [ functionOne, functionTwo, functionThree ],
            'two': functionFour,
            'three': [
                { 'four': functionFive },
                { 'five': functionSix }
            ]
        }
    };
```
上边的代码Model将生成`two`、`four`、`five`三个属性，`one`和`three`由于是数组，在这种情况下不会成为属性名，而`one`中三个函数需要返回一个对象，之后会完整展开到Model中，对象的key将作为Model数据的属性。

上术的写法都是简写，数据配置的完整写法请参考`Model.prototype.datasource`最后一部分。

### 获取 URL PARAM

er中URL search是使用`~`来分隔的，search key/value将在model实例化后被添加为model的数据。
```javascript
    // www.helloworld.com/#/~index=8964
    HelloWorldModel.prototype = {
        datasource: {
            'data': function ( model ) {
                 var index = model.get( 'index' );    // 8964
                 return datasource.remote( '/model/something', {
                     'method': 'POST',
                     'data': { 'index': index }
                 })().done( function ( result ) ) {
                     return result;
                 });
            }
        }
    };
```

### er模板

如果esui没有想要的控件，自己写tpl可以使用er的模板语法。具体语法请猛戳[这里](http://errorrik.com/er/doc.html#id3025187)。model的数据将暴露在模板中，在模板中直接使用属性名作为变量即可。

### 数据模拟

> TODO

### 项目发布

貌似没啥好说的，直接`edp build -f`即可，生成的代码都在`output`目录里面。