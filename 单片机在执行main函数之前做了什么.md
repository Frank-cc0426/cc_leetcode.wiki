单片机从上电到执行main函数，所执行的流程：

上电-> 获取MSP和PC -> 进入Reset_Handler -> 执行SystemInit -> 进入_iar_program_start -> 执行_low_level_init -> 进入_iar_data_init2；

具体所做的工作：

     上电；
     获取MSP（主堆栈指针）和PC的两个寄存器；
     进入Reset_Handler，执行SystemInit，配置基础的时钟系统、寄存器值设置位默认值和向量表重定位；
     _iar_program_start执行_iar_init_core和_iar_init_vfp，完成一些CPU和FPU相关的初始化操作；
     跳转到_cmain函数执行_low_level_init函数，该函数在全局变量初始化之前执行，可完成例如SDRAM初始化的工作；
     _iar_data_init2在这里会完成所有具有初始值的全局变量/静态变量的赋值，分别调用_iar_copy_init2和_iar_zero_init2，进行全局/静态变量的清零操作，将数据从ROM中拷贝到RAM中；
    执行main()函数。

https://blog.csdn.net/zhufenglonglove/article/details/52401939?utm_medium=distribute.pc_aggpage_search_result.none-task-blog-2~aggregatepage~first_rank_ecpm_v1~rank_v31_ecpm-9-52401939.pc_agg_new_rank&utm_term=%E5%85%A8%E5%B1%80%E5%8F%98%E9%87%8F%E5%9C%A8%E5%93%AA%E9%87%8C%E5%88%9D%E5%A7%8B%E5%8C%96&spm=1000.2123.3001.4430