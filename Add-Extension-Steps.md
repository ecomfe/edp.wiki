按照 #125 里面的讨论，对于要发布的`edp-1.0.0`，它提供的功能都通过扩展的方式来实现，从而可以极大的减少`edp`的体积，方便安装和升级。

对于现在已有的`edp`的一些扩展模块，我们需要进行一定的改造，才可以在`edp-1.0.0`里面正常使用。

### 使用方式

调用`edp`相关功能的时候，一般都是有如下特征的：

```bash
edp <cmd> [<sub-cmd> <sub-sub-cmd> ...] [arg1 arg2 ...]
```
`<cmd>`有`builtin command`和`user command`的区分。

### 命令的执行过程

主要分为两个阶段：`Lookup Package`, `Command Execution`。

**Lookup Package**

```javascript
function LookupPackage( cmd, extensions ) {
  for ( var pkg in extensions) {
    if ( extensions[ pkg ].indexOf( cmd ) !== -1 ) {
      // builtin command
      return pkg;
    }
  }

  if ( extensions[ 'edp-' + cmd ] != null ) {
    // builtin command
    return 'edp-' + cmd;
  }

  // user command
  return 'edpx-' + cmd;
}
```

**Command Execution**

```javascript
function CommandExecution( pkg, args, opts ) {
  try {
    require( pkg );
    var mod = FindCommandNode( require.resolve( pkg ), args );
    if ( mod && mod.cli && mod.cli.main ) {
      mod.cli.main( args, opts );
    }
  } catch( ex ) {
    InstallFromNPM( pkg ).done( function(){
      CommandExecution( pkg, args, opts );
    }).fail( function(){
      edp.log.error( "Failed to install %s", pkg );
    });
  }
}
```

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

#### 目录结构

目录结构一般遵循这样的规范：

```
edp-foo/
  README.md
  package.json
  lib/
  cli/
    foo.js
    foo/
      bar.js

edpx-bar/
  README.md
  package.json
  lib/
  cli/
    bar.js
    bar/
      foo.js
```

当执行`edp bar`的时候，按照`LookupPackage`的逻辑，我们会安装`edpx-bar`这个`npm package`，然后执行**默认的命令**`cli/bar.js`。同样的逻辑对于`edp foo`也适用。


#### 开发的方式

1. 从ecomfe里面fork对应的模块
2. git checkout 你的repos
3. git checkout -b issue-123
4. git push origin issue-123
5. 发起pull request

#### edp-bcs

* `+` edp-bcs/cli/bcs.md
* `+` edp-bcs/cli/bcs.js

#### edp-config

* `+` edp-config/cli/config.md
* `+` edp-config/cli/config.js

#### edp-build

* `+` edp-build/cli/build.md
* `+` edp-build/cli/build.js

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
git clone https://github.com/ecomfe/edp-bcs.git
cd edp-bcs && git checkout 1.0.0-dev && npm install .

git clone https://github.com/ecomfe/edp.git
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