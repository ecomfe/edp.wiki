`edp`的功能由很多模块组成，升级开发的过程中，模块之间可能也有一定的依赖关系，比如我修改`edp-package`的过程中，可能也需要修改一下`edp-config`, `edp-core`之类的模块。为了方便修改这些模块，可以直接把`edp-cli`给`checkout`出来。

```bash
git checkout git@github.com:ecomfe/edp-cli.git
git submodule foreach git checkout master
```

----

如果我需要修改`edp-package`这个模块，完成`issue-123`，修改的同时也需要升级`edp-config`, `edp-core`，就按照这个流程来做：

```
cd edp-package
git checkout -b issue-123 master
npm i # 安装依赖
npm link ../edp-config  # npm link
npm link ../edp-core    # npm link
```