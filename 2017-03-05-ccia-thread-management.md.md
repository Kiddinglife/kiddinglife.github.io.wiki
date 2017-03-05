
## 2.1 线程管理的基础 Basic Thread Mangement
每个程序至少有一个线程：执行main()函数的线程，其余线程有其各自的入口函数. 线程与原始线程(以main()为入口函数的线程)同时运行。如同main()函数执行完会退出一样，当线程执行完入口函数后，线程也会退出. 在为一个线程创建了一个 std::thread 对象后，需要等待这个线程结束。   
Every C++ program has at least one thread, which is started by the C++ runtime: the thread running main(). Your program can then launch additional threads that have another function as the entry point. These threads then run concurrently with each other and with the initial thread. Just as the program exits when the program returns from main(), when the specified entry point function returns, the thread exits. As you’ll see, if you have a std::thread object for a thread, you can wait for it to finish。

### 2.1.1 Launching a thread 启动线程
使用C++线程库启动线程，可以归结为构造 std::thread 对象:      
Starting a thread using the C++ Thread Library always boils down to constructing a std::thread object:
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

有件事需要注意，当把函数对象传入到线程构造函数中时，如果你传递了一个临时变量，而不是一个命名的变量；C++编译器会将其解析为函数声明，而不是类型对象的定义。    
One thing to consider when passing a function object to the thread constructor is to avoid what is dubbed “C++’s most vexing parse.” If you pass a temporary rather Basic thread management 17 than a named variable, then the syntax can be the same as that of a function declaration, in which case the compiler interprets it as such, rather than an object definition.  

For example,
```c++
std::thread my_thread(background_task());
```
这里相当与声明了一个名为my_thread的函数，这个函数带有一个参数(函数指针指向没有参
数并返回background_task对象的函数)，返回一个 std::thread 对象的函数，而非启动了一个线程。
declares a function my_thread that takes a single parameter (of type pointer to a function taking no parameters and returning a background_task object) and returns a std::thread object, rather than launching a new thread. 


使用在前面命名函数对象的方式，或使用多组括号①，或使用新统一的初始化语法②，可以避免这个问题。
You can avoid this by naming your function object as shown previously, by using an extra set of parentheses, or
by using the new uniform initialization syntax, for example:
```c++
// 1
std::thread my_thread((background_task())); 
// 2
std::thread my_thread{background_task()}; 
// 3
std::thread my_thread([]{
do_something();
do_something_else();
});
```

启动了线程，你需要明确是要等待线程结束，还是让其自主运行。如果 std::thread 对象销毁之前还没有做出决定，程序就会终止( std::thread 的析构函数会调用 std::terminate() )。因此，即便是有异常存在，也需要确保线程能够正确的加入(joined)或分离(detached).    
It’s therefore imperative that you ensure that the thread is correctly joined or detached, even in the presence of exceptions。

如果不等待线程，就必须保证线程结束之前，可访问的数据得有效性。  
If you don’t wait for your thread to finish, then you need to ensure that the data accessed by the thread is valid until the thread has finished with it.  
```c++
//函数已经结束，线程依旧访问局部变量 
//A function that returns while a thread still has access to local variables
struct func
{
int& i;
func(int& i_) : i(i_) {}
void operator() ()
{
   for (unsigned j=0 ; j<1000000 ; ++j)
   {
      // 1. 潜在访问隐患：悬空引用 Potential access to dangling reference
      do_something(i); 
   }
}
};
void oops()
{
   int some_local_state=0;
   func my_func(some_local_state);
   std::thread my_thread(my_func);
   // 2. 不等待线程结束 do not wait for thread to finish
   my_thread.detach(); 
} // 3. 函数退出时新线程可能还在运行  New thread might still be running when func exits
```
处理这种情况的常规方法 ：    
common way to handle this scenario
1 数据复制到线程中，而非共享数据  
make the thread function self-contained and copy the data into the thread rather than sharing the data。     
2 使用一个能访问局部变量的函数去创建线程是一个糟糕的主意(除非十分确定线程会在函数完成前结束，例如使用join)。  
ensure that the thread has completed execution before the function exits by joining with the thread.

### 2.1.2 等待线程完成 Waiting for a thread to complete
join()是简单粗暴的等待线程完成或不等待。当你需要对等待中的线程有更灵活的控制时，比
如，看一下某个线程是否结束，或者只等待一段时间(超过时间就判定为超时)。想要做到这
些，你需要使用其他机制来完成，比如条件变量和期待(futures).    
If you need more fine-grained control over waiting for a thread, such as to
check whether a thread is finished, or to wait only a certain period of time, then you
have to use alternative mechanisms such as condition variables and futures。

调用join()的行为，还清理了线程相关的存储部分，这样 std::thread 对象将不再与已经
完成的线程有任何关联。这意味着，只能对一个线程使用一次join();一旦已经使用过
join()， std::thread 对象就不能再次加入了，当对其使用joinable()时，将返回否（false）。  
The act of calling join() also cleans up any storage associated
with the thread, so the std::thread object is no longer associated with the nowfinished
thread; it isn’t associated with any thread. This means that you can call
join() only once for a given thread; once you’ve called join(), the std::thread
object is no longer joinable, and joinable() will return false.


### 2.1.3 Waiting in exceptional circumstances 特殊情况下的等待
```c++
struct func; 
void f()
{
   int some_local_state=0;
   func my_func(some_local_state);
   std::thread t(my_func);
try
{
   do_something_in_current_thread();
}
catch(...)
{
   t.join(); // 1
   throw;
}
t.join(); // 2
}

// Using RAII to wait for a thread to complete
class thread_guard
{
   std::thread& t;
   public:
   explicit thread_guard(std::thread& t_):
   t(t_){}
   ~thread_guard()
   {
      if(t.joinable())
      {
         t.join();
      }
   }
   thread_guard(thread_guard const&)=delete;
   thread_guard& operator=(thread_guard const&)=delete;
};
struct func;
void f()
{
   int some_local_state=0;
   func my_func(some_local_state);
   std::thread t(my_func);
   thread_guard g(t);
   do_something_in_current_thread();
}
```
