# VSomeip

vsomeip是GENIVI的SOME/IP开源实现。

Step1：安装boost库（推荐1.55.0版本）；安装所需要的其他库，sudo apt-get install asciidoc source-highlight doxygen graphviz。

Step2：编译：mkdir build -> cd build -> cmake .. -> make；（注：为了指定安装地址，采用 cmake -DCMAKE_INSTALL_PREFIX:PATH=$YOUR_PATH ..
       
            -> make -> make install）

Step3：在build目录下，有daemon和examples等子目录，以及生成的vsomeip的库，在子目录make生成可执行文件；

Step4：进入daemon子目录，export LD_LIBRARY_PATH=/usr/local/lib:../, 执行./vsomeipd，启动daemon进程；

Step5：进入examples文件夹下，export LD_LIBRARY_PATH=/usr/local/lib:../, 执行./XXX，启动应用进程。