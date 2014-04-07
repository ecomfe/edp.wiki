EDP自带了一个小型的`WebServer`，用于前端开发时的调试工作。

注意：该`WebServer`设计时并未充分考虑抗压性和健壮性， **不得** 用于线上服务。

### 启动WebServer

通过下面的命令，将根据默认的配置文件，启动`WebServer`。在`默认`情况下，`WebServer`使用`8848`端口，并且将`当前目录`做为DocumentRoot。

```
$ edp webserver start

edp INFO EDP WebServer start, http://192.168.1.105:8848
edp INFO root = [/Users/errorrik/test], listen = [8848]
```

在Linux/Mac环境下，可以使用`edp webserver start &`，使其在后台运行，以便可以继续使用命令行。通过`jobs -l`命令可以查看哪些东西在后台运行。

### 指定监听端口

通过`--port`参数，可以指定`WebServer`的监听端口。

```
$ edp webserver start --port 8888

edp INFO EDP WebServer start, http://192.168.1.105:8888
edp INFO root = [/Users/errorrik/test], listen = [8888]
```

### 指定WebServer配置文件

通过`--config`参数，可以指定`WebServer`的配置文件。

```
$ edp webserver start --config=ws-config.js

edp INFO EDP WebServer start, http://192.168.1.105:8898
edp INFO root = [/Users/cire/tttt/src], listen = [8898]
```

### 配置WebServer

运行`edp webserver start`时，默认使用的`配置文件`为当前目录下的`edp-webserver-config.js`。如果该文件不存在，将使用`默认配置`。你可以新建一个`edp-webserver-config.js`，或者使用其他文件名，在运行命令时通过`--config`参数指定。

配置文件是一个`node module`，EDP在`WebServer`启动前将`require`它，所以，配置文件后缀必须为`.js`。

下面是EDP的构建默认配置。通过edp提供的[项目管理功能](Project-Manage)来初始化`项目`时，生成的`edp-webserver-config.js`与此可能不同。

```javascript
exports.port = 8848;
exports.directoryIndexes = true;
exports.documentRoot = __dirname;
exports.getLocations = function () {
    return [
        {
            location: /\/$/,
            handler: home( 'index.html' )
        },
        {
            location: /^\/redirect-local/,
            handler: redirect('redirect-target', false)
        },
        {
            location: /^\/redirect-remote/,
            handler: redirect('http://www.baidu.com', false)
        },
        {
            location: /^\/redirect-target/,
            handler: content('redirectd!')
        },
        {
            location: '/empty',
            handler: empty()
        },
        {
            location: /\.css($|\?)/,
            handler: [
                autoless()
            ]
        },
        {
            location: /\.less($|\?)/,
            handler: [
                file(),
                less()
            ]
        },
        {
            location: /^.*$/,
            handler: [
                file(),
                proxyNoneExists()
            ]
        }
    ];
};

exports.injectResource = function ( res ) {
    for ( var key in res ) {
        global[ key ] = res[ key ];
    }
};
```

我们建议：通过edp提供的[项目管理功能](Project-Manage)来初始化`项目`，在其生成的`edp-webserver-config.js`上进行`WebServer`配置自定义。

在自定义自己的`WebServer`配置时，有下面几个东西需要了解和注意：

#### port

监听端口号。为了防止和其他常用的`WebServer`冲突，默认为8848，不为80或8080。

#### directoryIndexes

是否允许显示目录下的文件索引。

#### documentRoot

`WebServer`使用的文档根目录。默认为`配置文件`所在的当前目录。

#### injectResource

该方法用于EDP将内置的`资源处理函数`注入到配置模块中，从而在配置模块里可以使用内置`资源处理函数`。请保持该方法的存在，并使用默认实现，不要修改它。

#### getLocations

该方法返回一个数组，数组的每一项是一个具有`location`和`handler`的`Object`，代表能被`location`匹配上的资源，使用`handler`进行处理。

`location`可以是一个`string`，也可以是一个`RegExp`。

`handler`可以是一个资源处理函数`function({Object}context)`，也可以是一个包含多个资源处理函数的数组`Array.function({Object}context)`。你可以使用`EDP WebServer`自带的资源处理函数，也可以自己编写一个Javascript Function做为资源处理函数。

详细了解`资源处理函数`，请阅读接下来的两个章节。

### 资源处理函数

`EDP WebServer`在请求到来时，将请求和应答封装成一个`context`对象。在资源处理阶段，`EDP WebServer`将这个`context`对象传递给资源处理函数，资源处理函数通过操作这个`context`对象，来达到各种目的：`输出相应的http状态码`、`输出相应的内容`、`输出相应的请求头`等。

所以，资源处理函数应该是类似如下的形式：

```javascript
function error(context) {
    context.status = 500;
}
```

`context`对象包含如下内容：

- `request`： 请求对象，可以从该对象上获得用户请求信息
- `response`： 响应对象，不建议直接操作该对象
- `status`： 状态码
- `content`： 响应体的内容
- `header`： 响应头内容
- `end`： function，调用该函数将终结对请求的响应
- `stop`： 资源处理暂停。如果资源处理为异步时，需要调用该函数，让处理链暂停
- `start`： 资源处理开始。如果资源处理为异步，当处理完成时，需要调用该函数，让处理链启动，继续向下走

通常，在资源处理函数中，我们可能会这样操作`context`对象：

- 添加响应头：`context.header['Content-Type'] = 'text/javascript'`
- 设置响应内容：`context.content = JSON.stringify(jsonData)`
- 设置返回状态码：`context.status = 404`
- 读取请求信息：`context.request.pathname`

### 内置资源处理函数

EDP内置了一些`资源处理函数`，可以满足对常见资源的处理。下面列举一些常用的内置`资源处理函数`。

#### file

根据请求的路径，输出相应文件内容。

```javascript
{
    location: /^.*$/,
    handler: file()
}
```

#### content

输出固定内容。

```javascript
{
    location: '/hello',
    handler: content('Hello World!')
}
```

#### header

输出固定请求头。

```javascript
{
    location: /^.*$/,
    handler: content({'x-copyright': 'your name'})
}
```

#### contentType

输出固定Content-Type头。

```javascript
{
    location: /^.*$/,
    handler: contentType('text/plain')
}
```

#### json

将数据按JSON格式输出，将自动设置为JSON的Content-Type

```javascript
{
    location: '/data',
    handler: json({
        // ...
    })
}
```

#### jsonp

将JSON数据按jsonp的方式输出，将自动设置为JS的Content-Type

```javascript
{
    location: '/data',
    handler: jsonp(
        {
            // ...
        },
        'callbackFunction'
    )
}
```

#### dumpRequest

打印请求信息

```javascript
{
    location: /^.*$/,
    handler: dumpRequest()
}
```

#### redirect

重定向

```javascript
{
    location: '/',
    handler: redirect('/404')
}
```

#### less

对输出内容进行less编译

```javascript
{
    location: /\.less($|\?)/,
    handler: [
        file(),
        less()
    ]
}
```

#### autoless

对css资源的请求，自动查找相应的同名less文件，并编译输出

```javascript
{
    location: /\.css($|\?)/,
    handler: [
        autoless()
    ]
}
```

#### stylus

对输出内容进行stylus编译

```javascript
{
    location: /\.styl($|\?)/,
    handler: [
        file(),
        stylus()
    ]
}
```

#### autostylus

对css资源的请求，自动查找相应的同名stylus文件，并编译输出

```javascript
{
    location: /\.css($|\?)/,
    handler: [
        autostylus()
    ]
}
```

