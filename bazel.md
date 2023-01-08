install:

wget https://github.com/bazelbuild/bazelisk/releases/download/v1.15.0/bazelisk-linux-amd64

sudo cp bazelisk-linux-amd64 /usr/local/bin/bazel

./bazelisk-linux-amd64

如果出错，不能安装，那是因为网络不能上googleapis.com，则在Bazel工作空间执行：echo "USE_BAZEL_VERSION=4.1.0" > .bazeliskrc，可以使用特定版本的bazel。


https://zhuanlan.zhihu.com/p/411563404

https://zhuanlan.zhihu.com/p/412355447

https://zhuanlan.zhihu.com/p/415586721

https://zhuanlan.zhihu.com/p/421489117

https://zhuanlan.zhihu.com/p/430975467