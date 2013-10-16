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

更多控件的使用方式可以参考`esui`的[demo](https://github.com/ecomfe/esui/tree/master/demo)

### 数据模拟

> TODO

### 项目发布

貌似没啥好说的，直接`edp build -f`即可，生成的代码都在`output`目录里面。