通常来说，我们在开发项目时，不需要单纯的`minify`工具，一般都是通过`edp build`来做这件事情的。但是这样做有个要求即项目必须是一个edp project，如果不是的话，就无法使用`edp build`来进行`minify`了。

因此，我们开发了`edp minify`工具。通过简单的命令行调用，可以在任何项目，任何文件夹中`minify` js、html、css文件。`minify`使用的压缩引擎如下：
* JS：使用`uglifyJS`
* CSS：使用`uglifyCSS`
* JSON：使用`JSON.stringify` & `JSON.parse`
* HTML：使用`html-minifier`

具体使用请看 [README](https://github.com/ecomfe/edp-minify/blob/master/README.md)  