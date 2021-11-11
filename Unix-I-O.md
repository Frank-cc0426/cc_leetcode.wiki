## 文件I/O

可用的文件I/O函数——打开文件、读文件、写文件等。一般用到5个函数：open, read, write, lseek和close。

#### 文件描述符

对于内核而言，所有打开的文件都通过文件描述符引用，文件描述符是一个非负整数。当打开一个现有文件或者创建一个新的文件时，内核向进程返回一个文件描述符。

当读、写一个文件时，使用open、creat返回的文件描述符标识该文件，将其作为参数传递给read或者write。

#### 函数open和openat

    #include <fcntl.h>
    int open(const char* path, int oflag, .../* mode_t mode */);
    int openat(int fd, const char* path, int oflag, .../* mode_t mode */);

#### 函数creat

    #include <fcntl.h>
    int creat(const char* path, mode_t mode);

等效于  open(path, O_WRONLY | O_CREAT | O_TRUNC, mode)。

#### 函数close

    #include <unistd.h>
    int close(int fd);

#### 函数lseek

    #include <unistd.h>
    off_t lseek(int fd, off_t offset, int whence);

显式地为一个打开的文件设置偏移量。若whence：SEEK_SET，将文件偏移量设置为距离文件开始处offset个字节；SEEK_CUR，将文件偏移量设置为当前值加offset个字节；SEEK_END，将文件偏移量设置为文件长度加上offset个字节。

#### 函数read

    #include <unistd.h>
    ssize_t read(int fd, void* buf, size_t nbytes);

注：read函数只是一个通用的读文件设备的接口。是否阻塞需要由设备的属性和设定所决定。

1).一般来说，读字符终端、网络的socket描述字，管道文件等，这些文件的缺省read都是阻塞的方式。

2).如果是读磁盘上的文件，一般不会是阻塞方式的。但使用锁和fcntl设置取消文件O_NOBLOCK状态，也会产生阻塞的read效果。

#### 函数write

    #include <unistd.h>
    ssize_t write(int fd, const void* buf, size_t nbytes);

返回值通常与参数nbytes的值相同，否则表示出错。write出错的一个常见原因是磁盘已写满，或者超出一个给定进程的文件长度限制。

对于普通文件，写操作从文件的当前偏移量处开始。如果打开该文件时，指定了O_APPEND选项，则在每次写操作之前，将文件偏移量设置在文件的当前结尾处。在一次成功写之后，该文件偏移量增加实际写的字节数。

#### 原子操作

    #include <unistd.h>
    ssize_t pread(int fd, void* buf, size_t nbytes, off_t offset);
    ssize_t pwrite(int fd, void* buf, size_t nbytes, off_t offset);
    
调用pread相当于调用lseek后调用read；调用pwrite相当于调用lseek后调用write。

原子操作（atomic operation）指是由多步组成的一个操作。如果该操作原子地执行，则要么执行完所有步骤，要么一步也不执行，不可能只执行所有步骤中的一个子集。

#### 函数dup和dup2

    #include <unistd.h>
    int dup(int fd);
    int dup2(int fd, int fd2);

由dup返回的新文件描述符一定是当前可用文件描述符中的最小数值。对于dup2，可以用fd2参数指定新描述符的值。这两个函数返回的新文件描述符与参数fd共享同一个文件表项。

复制文件描述符的另一种方法：    fcntl(fd, F_DUPFD, 0)  （等效于dup(fd)）。 close(fd2); fcntl(fd, F_DUPFD, fd2)  （等效于dup(fd, fd2)）。

#### 函数sync、fsync和fdatasync

    #include <unistd.h>
    int fsync(int fd);
    int fdatasync(int fd);
    void sync(void);

传统的UNIX系统实现在内核中没有缓冲区高速缓存或页高速缓存，大多数磁盘I/O都通过缓冲区进行。当我们向文件写入数据时，内核通常将数据复制到缓冲区中，然后排入队列，晚些时候再写入磁盘。

sync只是将所有修改过的块缓冲区写入队列，然后返回，它并不等待实际写磁盘操作结束。通常称为update的系统守护进程周期性地调用（一般间隔30秒）sync函数。这就保证了定期冲洗（flush）内核的块缓冲区。sync(1)也调用sync函数。

fsync函数只对由文件描述符fd指定的一个文件起作用，并且等待写磁盘操作结束才返回。

fdatasync函数类似于fsync，但它只影响文件的数据部分。

#### 函数fcntl

    #include <fcntl.h>
    int fcntl(int fd, int cmd, ... /* int arg */);

根据cmd值的不同，fcntl可以有以下5种功能：

    1. 复制一个已有的描述符（cmd = F_DUPFD或F_DUPFD_CLOEXEC）；
    2. 获取/设置文件描述符标志（cmd = F_GETFD或F_SETFD）；
    3. 获取/设置文件状态标志（cmd = F_GETFL或F_SETFL）；
    4. 获取/设置异步I/O所有权（cmd = F_GETOWN或F_SETOWN）；
    5. 获取/设置记录锁（cmd = F_GETLK、F_SETLK或F_SETLKW）。

#### 函数ioctl

    #include <unistd.h>
    #include <sys/ioctl.h>
    int ioctl(int fd, int request, ...);

ioctl函数一直是I/O操作的杂物箱，可以实现其他函数不能实现的功能。终端I/O使用ioctl函数比较多。

#### /dev/fd

打开文件/dev/fd/n等效于复制描述符n。



## 标准I/O库

#### 流与FILE对象

对于标准I/O库，它们围绕流（stream）进行。当用标准I/O库打开或者创建一个文件时，我们已使一个流与一个文件相关联。

我们称指向FILE对象的指针（类型为FILE*）为文件指针。

#### 标准输入、标准输出、标准错误

标准输入、标准输出、标准错误这三个标准I/O流通过预定义文件指针stdin、stdout和stderr加以引用，这三个流所引用的文件与文件描述符STDIN_FILENO、STDOUT_FILENO和STDERR_FILENO所阴影的相同。

#### 缓冲

标准I/O库提供缓冲的目的是尽可能减少使用read和write调用的次数。

3种类型的缓冲：
    
    1）全缓冲；
    2）行缓冲；
    3）不带缓冲。

    #include <stdio.h>
    void setbuf(FILE* fp, char* buf);
    void setvbuf(FILE* fp, char* buf, int mode, size_t size);

使用setbuf函数打开或者关闭缓冲机制；使用setvbuf可以精确的说明缓冲类型。

#### 打开流

下列3个函数打开一个标准的I/O流：

    #include <stdio.h>
    FILE* fopen(const char* pathname, const char* type);
    FILE* freopen(const char* pathname, const char* type, FILE* fp);
    FILE* fdopen(int fd, const char* type);

调用fclose关闭一个打开的流：
 
    #include <stdio.h>
    int fclose(FILE* fp);

在关闭之前，冲洗缓冲中的输出数据。

#### 读和写流

一旦打开了流，则可在3种不同类型的非格式化I/O中进行选择。
    
    1) 每次一个字符的I/O；
    2) 每次一行的I/O；
    3) 直接I/O。

输入函数：以下3个函数可以一次读一个字符。

    #include <stdio.h>
    int getc(FILE* fp);
    int fgetc(FILE* fp);
    int getchar(void);

输出函数：对应于每个输入函数都有一个输出函数。

    #include <stdio.h>
    int putc(FILE* fp);
    int fputc(FILE* fp);
    int putchar(void);

#### 每次一行I/O

    #include <stdio.h>
    char* fgets(char* buf, int n, FILE* fp);
    char* gets(char* buf);

若成功，返回buf；若失败，返回NULL。这两个函数指定缓冲区的地址，并将读入的行写入其中。


fputs和puts提供每次输出一行的功能。

    #include <stdio.h>
    int fputs(const char* str, FILE* fp);
    int puts(const char* str);

若成功，返回非负值；若失败，返回EOF。

#### 二进制I/O

    #include <stdio.h>
    size_t fread(void* ptr, size_t size, size_t nobj, FILE* fp);
    size_t fwrite(const void* ptr, size_t size, size_t nobj, FILE* fp);

#### 定位流

    #include <stdio.h>
    long ftell(FILE* fp);
    int fseek(FILE* fp, long offset, int whence);
    void rewind(FILE* fp);


#### 格式化I/O

格式化输出

    #include <stdio.h>
    int printf(const char* format, ...);
    int fprintf(FILE* fp, const char* format, ...);
    int dprintf(int fd, const char* format, ...);
    int sprintf(char* buf, const char* format, ...);
    int snprintf(char* buf, size_t n, const char* format, ...);

#### 临时文件

    #include <stdio.h>
    char* tmpnam(char* ptr);
    FILE* tmpfile(void);

#### 内存流

    #include <stdio.h>
    FILE* fmemopen(void* buf, size_t size, const char* type);

若成功，返回流指针；若错误，返回NULL。

## 高级I/O

#### 非阻塞I/O

非阻塞I/O使我们可以发出open、read和write这样的I/O操作，并使这些操作不会永远阻塞。

对于一个给定的描述符，有两种为其指定非阻塞I/O的方法：

    1) 如果调用open获得描述符，则可指定O_NONBLOCK标志；
    2) 对于已经打开的一个描述符，则可调用fcntl，由该函数打开O_NONBLOCK文件状态标志。

#### 记录锁

记录锁的功能：当一个进程正在读或者修改文件的某个部分时，使用记录锁可以阻止其他进程修改同一个文件区。

fcntl记录锁：

    #include <fcntl.h>
    int fcntl(int fd, int cmd, ... /* struct flock* flockotr */);

对于记录锁，cmd是F_GETLK、F_SETLK或F_SETLKW。

#### I/O多路转接

深入理解select、poll和epoll及区别： https://blog.csdn.net/wteruiycbqqvwt/article/details/90299610







