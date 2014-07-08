## 常见的问题

### edp import 和 edp update 无法正常工作了 

看到的错误信息是：

```
no such file or directory 'D:\test\.edpproj\metadata'
```

这个原因估计是`edp-package`和`edp-project`的版本比较老导致的，可以通过`npm i -g edp-package edp-project`安装最新的试试看是否可以解决。

因为`edp-project`某个版本之后，实际上不再需要`.edpproj/metadata`了，而是把所有的项目配置信息都放到了`package.json`里面。如果用新版的`edp-project`初始化了项目，用老的`edp-package`来`import`或者`update`，就会出现上述的错误信息。