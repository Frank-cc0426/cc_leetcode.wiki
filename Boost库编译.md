# Boot库编译

1、到boost官网安装一个boost库的压缩包，我下的是1.55.0版本；（一开始使用1.67.0版本，发现较新版本的库有比较大的更新，开源的VSomeip不支持）

2、执行下面的命令解压

tar -xzvf boost_1_55_0.tar.gz

3、解压出来以后，进入解压出来的文件夹，执行下面的命令

sudo ./bootstrap.sh

4、在执行下面的命令，这样头文件就被默认安装在/usr/local/include头文件下，库文件就被默认安装在/usr/local/lib下

sudo ./b2 install
