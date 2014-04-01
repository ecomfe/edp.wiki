
### 为什么要进行包管理

通常我们在开发一个项目时，都会使用一些第三方开发的library，比如underscore、moment.js、hogan、er、echarts、esui、etpl等。而不同的library可能以不同的方式编写和提供，使用的方式也不同。

我们认为，可被复用的代码集或功能集，都应该以一致的方式编写和声明，并且发布到云端的仓库中。这样能够减少使用者的了解与学习成本，并且能够通过工具来管理。为此，EFE团队：

- 在AMD的基础上制定了[模块和加载器规范](https://github.com/ecomfe/spec/blob/master/module.md)
- 在COMMONJS Package的基础上制定了[包结构规范](https://github.com/ecomfe/spec/blob/master/package.md)

遵循以上规范的可复用的代码集，可以做为一个包，发布到[registry](http://edp.baidu.com/)，并且通过edp提供的包管理功能进行管理。

未遵循以上规范的第三方library，可以通过针对性的封装，使其遵循规范，并发布。大多数流行library都考虑了AMD的使用模式，通常只需要将其放在相应的目录结构下，并增加包声明文件`package.json`，即可。


### 查找当前存在的包

通过edp的`search`命令：`edp search [keyword]`，可以查找当前存在的包。如果不输入`keyword`，将列出当前存在的所有包。

```
$ edp search under

NAME                  AUTHOR     VERSIONS   DATE

bs-edu-store          ecomfe     1.3.14     2014-02-10 02:06
store                 firede     1.3.9      2013-06-20 05:19
underscore            firede     1.5.2      2013-11-26 10:24
underscore.string     firede     2.3.1      2013-06-20 05:17
```

如果不想通过命令，可以直接在[edp的网站](http://edp.baidu.com/)上查找和浏览存在的包。


### 导入并使用包

在开发自己的项目时，如果想使用一些package，可以通过edp的`import`命令：`edp import <package>`，进行导入。

导入的包将存放在项目的`dep`目录下，`dep/packages.manifest`文件存放的是已导入包列表。`dep`和`dep/packages.manifest`不建议手工修改，避免未来升级时可能会造成已修改部分忽略。下面的资料是[我们认为合理的前端项目的目录组织方式](https://github.com/ecomfe/spec/blob/master/directory.md)。

#### 导入包的最新版

直接输入package的名称，将导入当前存在的最新版本。

```
$ edp import etpl

info trying registry request attempt 1 at 17:29:50
http GET http://registry.edp.baidu.com/etpl
http 304 http://registry.edp.baidu.com/etpl
info trying registry request attempt 1 at 17:29:50
http GET http://registry.edp.baidu.com/etpl/2.1.0
http 304 http://registry.edp.baidu.com/etpl/2.1.0

$ ls dep/etpl

2.1.0
```

#### 导入指定版本的包

输入`edp import package@version`，可以导入指定版本的包。

```
$ edp import etpl@2.0.8

info trying registry request attempt 1 at 17:32:02
http GET http://registry.edp.baidu.com/etpl
http 304 http://registry.edp.baidu.com/etpl
info trying registry request attempt 1 at 17:32:02
http GET http://registry.edp.baidu.com/etpl/2.0.8
http 200 http://registry.edp.baidu.com/etpl/2.0.8

$ ls dep/etpl

2.0.8
```

### 升级已导入的包







