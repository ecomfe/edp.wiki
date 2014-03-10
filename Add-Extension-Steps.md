按照 #125 里面的讨论，对于要发布的`edp-1.0.0`，它提供的功能都通过扩展的方式来实现，从而可以极大的减少`edp`的体积，方便安装和升级。

对于现在已有的`edp`的一些扩展模块，我们需要进行一定的改造，才可以在`edp-1.0.0`里面正常使用。

### 使用方式

升级到1.0.0版本之后，调用`edp`相关功能的时候，一般都是有如下特征的：

```bash
edp <pkg> <cmd1>[ <cmd1-sub-cmd1> <cmd1-sub-cmd1-sub-cmd2>]
```

但是对于一些经常使用的命令，例如`install`, `import`我们也是支持的，例如：

```
edp install -h
edp import -h
```

这些命令是在`edp/package.json`里面配置了`cmd`和`provider-package`的对应关系。例如`import`是由`edp-package`提供的，如果在执行`edp import`的时候，没有安装`edp-package`，那么会先安装好`edp-package`，然后再继续执行相关的命令。

当然安装好`edp package`之后，执行`edp package import`跟执行`edp import`的功能是一样的。


### 命令的执行过程

当执行`edp config`的时候，`config`指的是`edp-config`这个`npm package`，默认执行的是`default`这个命令，因此开发`edp-config`的时候需要保证存在`edp-config/cli/default.js`。

当执行`edp config hello`的时候：

* 如果没有`edp-config/cli/hello.js`，那么会执行`edp config default`，然后把`hello`当做参数传递给`default`这个命令
* 如果存在`edp-config/cli/hello.js`，那么执行的是`hello`这个命令，没有带任何参数过去

当执行`edp config hello world`的时候：
* 如果没有`edp-config/cli/hello.js`，那么会执行`edp config default`，然后把`hello`和`world`当做参数传递给`default`这个命令
* 如果存在`edp-config/cli/hello.js`，但是不存在`edp-config/cli/hello/world.js`，那么执行的是`hello`这个命令，把`world`当做参数传递给`hello`这个命令
* 如果存在`edp-config/cli/hello.js`和`edp-config/cli/hello/world.js`，那么执行的是`world`这个命令，没有带任何参数过去


### 改造已有的模块

[#141](https://github.com/ecomfe/edp/issues/141)
[#145](https://github.com/ecomfe/edp/issues/145)
[#147](https://github.com/ecomfe/edp/issues/147)
[#148](https://github.com/ecomfe/edp/issues/148)
[#149](https://github.com/ecomfe/edp/issues/149)
[#155](https://github.com/ecomfe/edp/issues/155) ...

按照[这里](https://github.com/ecomfe/edp/issues/125#issuecomment-36626054)的讨论记录，我们将现有的命令进行了归类：

```javascript
{
  "edp-add": [ "add", "addhtml", "addjs" ],
  "edp-bcs": [ "bcs" ],
  "edp-beautify": [ "beautify" ],
  "edp-build": [ "build" ],
  "edp-config": [ "config" ],
  "edp-lint": [ "csslint", "htmlhint", "jshint" ],
  "edp-doctor": [ "doctor" ],
  "edp-minify": [ "minify" ],
  "edp-package": [ "import", "search", "update" ],
  "edp-project": [ ]
  "edp-test": [ "test" ],
  "edp-watch": [ "watch" ],
  "edp-webserver": [ "webserver" ]
}
```

#### 开发的方式

1. 从ecomfe里面fork对应的模块
2. git checkout 你的repos
3. git checkout -b issue-123
4. git push origin issue-123
5. 发起pull request

#### edp-bcs

* `+` edp-bcs/cli/default.md
* `+` edp-bcs/cli/default.js

#### edp-config

* `+` edp-config/cli/default.md
* `+` edp-config/cli/default.js

#### edp-build

* `+` edp-build/cli/default.md
* `+` edp-build/cli/default.js

#### edp-lint

* `+` edp-lint/cli/csslint.md
* `+` edp-lint/cli/csslint.js
* `+` edp-lint/cli/htmlhint.md
* `+` edp-lint/cli/htmlhint.js
* `+` edp-lint/cli/jshint.md
* `+` edp-lint/cli/jshint.js

其它的依次类推，不再赘述，改造的过程中，记得保证完善每个模块的UT代码，至于如何写UT，可以参考[这里](Dev-Steps#wiki-%E5%85%B3%E4%BA%8Eut)。


### 调试模块

恩，上面的内容我大概看懂了，假如我要修改的是`edp-bcs`模块，应该怎么调试呢？

最简单的办法：

```
git checkout https://github.com/ecomfe/edp-bcs.git
cd edp-bcs && git checkout 1.0.0-dev && npm install .

git checkout https://github.com/ecomfe/edp.git
cd edp && git checkout 1.0.0-dev && npm install .
npm link ../edp-bcs

最终的目录结构是这样子的

work/
  edp/
    node_modules/
  edp-bcs/
    node_modules/
```

然后切换到`edp`目录，执行`node lib/cli.js bcs -h`即可。


### 新的模块

[Dev-Steps](Dev-Steps)