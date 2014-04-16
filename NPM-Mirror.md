<http://blog.npmjs.org/post/75707294465/new-npm-registry-architecture>

从下面的架构图上可以看出来

![npm Registry Architecture](http://cl.ly/image/2O0Z1Q1d3r0F/Screen%20Shot%202014-02-01%20at%2017.08.38%20.png)

最新的数据都在`SkimDB`里面，`Iris Couch`的数据延迟是比较大的，但是`SkimDB`里面是没有`Attachments`的信息的，如果需要下载`tar.gz`，还是会从`fastly`的CDN上面去下载，但是`fastly`的CDN是被墙掉的了