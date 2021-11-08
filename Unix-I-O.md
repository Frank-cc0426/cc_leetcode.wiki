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







