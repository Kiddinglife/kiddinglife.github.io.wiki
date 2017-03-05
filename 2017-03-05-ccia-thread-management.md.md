
## 2.1 线程管理的基础 Basic Thread Mangement
每个程序至少有一个线程：执行main()函数的线程，其余线程有其各自的入口函数. 线程与原始线程(以main()为入口函数的线程)同时运行。如同main()函数执行完会退出一样，当线程执行完入口函数后，线程也会退出. 在为一个线程创建了一个 std::thread 对象后，需要等待这个线程结束。   
Every C++ program has at least one thread, which is started by the C++ runtime: the thread running main(). Your program can then launch additional threads that have another function as the entry point. These threads then run concurrently with each other and with the initial thread. Just as the program exits when the program returns from main(), when the specified entry point function returns, the thread exits. As you’ll see, if you have a std::thread object for a thread, you can wait for it to finish。

### 2.1.1 Launching a thread 启动线程
使用C++线程库启动线程，可以归结为构造 std::thread 对象:    
Starting a thread using the C++ Thread Library always boils down to constructing a std::thread object:
```c++
void do_some_work();
std::thread my_thread(do_some_work);
```

有件事需要注意，当把函数对象传入到线程构造函数中时，如果你传递了一个临时变量，而不是一个命名的变量；C++编译器会将其解析为函数声明，而不是类型对象的定义。  
One thing to consider when passing a function object to the thread constructor is to avoid what is dubbed “C++’s most vexing parse.” If you pass a temporary rather Basic thread management 17 than a named variable, then the syntax can be the same as that of a function declaration, in which case the compiler interprets it as such, rather than an object definition.  

For example,
```c++
std::thread my_thread(background_task());
```
这里相当与声明了一个名为my_thread的函数，这个函数带有一个参数(函数指针指向没有参
数并返回background_task对象的函数)，返回一个 std::thread 对象的函数，而非启动了一个
线程。
declares a function my_thread that takes a single parameter (of type pointer to a function
taking no parameters and returning a background_task object) and returns a std::thread object, rather than launching a new thread. 


使用在前面命名函数对象的方式，或使用多组括号①，或使用新统一的初始化语法②，可以避免这个问题。
You can avoid this by naming your function object as shown previously, by using an extra set of parentheses, or
by using the new uniform initialization syntax, for example:
```c++
std::thread my_thread((background_task())); // 1
std::thread my_thread{background_task()}; // 2
```

```c++
class background_task
{
public:
void operator()() const
{
do_something();
do_something_else();
}
};
background_task f;
std::thread my_thread(f);
```

