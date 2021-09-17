
在C++11中，我们可以使用条件变量（condition_variable）实现多个线程间的同步操作；当条件不满足时，相关线程被一直阻塞，直到某种条件出现，这些线程才会被唤醒。

主要成员函数:
    
    构造函数：构建条件变量；

    析构函数：销毁环境变量；

    wait()：等待，线程阻塞于此，直到被唤醒；

    wait_for()：阻塞当前线程，直到条件变量被唤醒，或者阻塞到指定时长后；

    wait_until()：阻塞当前线程，直到条件变量被唤醒，或者阻塞到指定时间点后；

条件变量是利用线程间共享的全局变量进行同步的一种机制，主要包括两个动作：
  
    1. 一个线程因等待"条件变量的条件成立"而挂起；

    2. 另外一个线程使"条件成立"，给出信号，从而唤醒被等待的线程。

为了防止竞争，条件变量的使用总是和一个互斥锁结合在一起；通常情况下这个锁是std::mutex，并且管理这个锁只能是 std::unique_lock<std::mutex> RAII模板类。

上面提到的两个步骤，分别是使用以下两个方法实现：

    等待条件成立使用的是condition_variable类成员wait 、wait_for 或 wait_until；
 
    给出信号使用的是condition_variable类成员notify_one或者notify_all函数。

在条件变量中只能使用std::unique_lock<std::mutex>说明：

    unique_lock和lock_guard都是管理锁的辅助类工具，都是RAII风格；它们是在定义时获得锁，在析构时释放锁。它们的主要区别在于unique_lock锁机制更加灵活，可以再需要的时候进行lock或者unlock调用，不非得是析构或者构造时。它们的区别可以通过成员函数就可以一目了然。


wait/wait_for说明

    线程的阻塞是通过成员函数wait()/wait_for()/wait_until()函数实现的。这里主要说明前面两个函数：
    
    1. wait()成员函数
  
    void wait( std::unique_lock<std::mutex>& lock );

    //Predicate 谓词函数，可以普通函数或者lambda表达式

    template< class Predicate >

    void wait( std::unique_lock<std::mutex>& lock, Predicate pred );

    wait 导致当前线程阻塞直至条件变量被通知，或虚假唤醒发生，可选地循环直至满足某谓词。

    2. wait_for()成员函数

    template< class Rep, class Period >

    std::cv_status wait_for( std::unique_lock<std::mutex>& lock, const std::chrono::duration<Rep, Period>& rel_time);






