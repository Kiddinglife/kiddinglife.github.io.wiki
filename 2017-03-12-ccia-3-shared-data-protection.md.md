---
layout: post
title:  "CCIA-3-1-shared-data-between-threads"
date:   2017-03-12 10:02:02
categories: read
tags:  thread c++
---

* content
{:toc}

2017-03-12-ccia-3-1-shared-data-protection

## 3.1 Problems with sharing data between threads
If all shared data is read-only, there’s no problem. However, if data is shared between threads, and **one or more threads** start modifying the data, there’s a lot of potential for trouble.

One concept that’s widely used to help programmers reason about their code is that of invariants—statements that are always true about a particular data structure, These invariants are often broken during an update, especially if the data structure is of any complexity or the update requires modification of more than one value.

Consider a doubly linked list, the steps in deleting an entry from such a list are shown below:
 1. Identify the node to delete (N). a
 2. Update the link from the node prior to N to point to the node after N. b
 3. Update the link from the node after N to point to the node prior to N. c
 4. Delete node N. d

if one thread is reading the doubly linked list while another is removing a node, it’s quite possible for the reading thread to see the list with a node only partially removed (because only one of the links has been changed, as in step b of figure 3.1), so the **invariant is broken**. 

The consequences of this broken invariant can vary; if the other thread is just reading the list items from left to right in the diagram, it will skip the node being. On the other hand, if the second thread is trying to delete the rightmost node in the diagram, it might end up permanently corrupting the data structure and
eventually crashing the program. this is an example of one of the most common causes of bugs in concurrent code: **a race condition**.

### 3.1.1 Race Condition
In concurrency, a race condition is anything where the outcome depends on the **relative ordering** of execution of operations on two or more threads; the threads race to perform their **respective operations**.

the term race condition is usually used to mean a **problematic race condition**; **benign race conditions** aren’t so interesting and aren’t a cause of bugs. The C++ Standard also defines the term data race to mean the specific type of race condition that arises because of concurrent modification to a single object (see section 5.1.2 for details); data races cause the dreaded undefined behavior and it is problemic race condition.  

Take steps in deleting an entry from such a list above as example. Assume thread a operation is to visit each element and thread b operation is to delete element. There are 3 outcomes with diferent relative-ordering executions:
 1.  benign race condition outcome: thread a reads deleting element -> thread b deletes left link step b-> thread b deletes right link step c 
 2.  problemic race condition outcome: thread b deletes left link step b -> thread a reads deleting element -> thread b deletes right link step c 
 3.  benign race condition outcome: thread a reads deleting element -> thread b deletes right link step c ->  thread a reads deleting element  

### 3.1.2 Problematic race conditions
Problematic race conditions typically occur where completing an operation requires modification of two or more distinct pieces of data, such as the two link pointers in the above example. 

what happens is that the operation must access two separate pieces of data, these must be modified in separate instructions, and another thread could potentially access the data structure when only one of them has been completed.

Because race conditions are generally timing sensitive, they can often disappear entirely when
the application is run under the debugger, because the debugger affects the timing
of the program, even if only slightly.

### 3.1.3 Avoid Problematic race conditions
 -  The simplest option is to wrap your data structure with a protection mechanism, to ensure that only the thread actually performing a modification can see the intermediate states where the invariants are broken. From the point of view of other threads accessing that data structure,such modifications either haven’t started or have completed.
 - Another option is to modify the design of your data structure and its invariants so
that modifications are done as a series of indivisible changes, each of which preserves
the invariants. This is generally referred to as **lock-free** programming and is difficult to get
right.
 - Another way of dealing with race conditions is to handle the updates to the data
structure as a transaction, just as updates to a database are done within a transaction.
The required series of data modifications and reads is stored in a transaction log and
then committed in a single step.

The most basic mechanism for protecting shared data provided by the C++ Standard is the mutex, so we’ll look at that.

## 3.2 Protecting shared data with mutexes
Before accessing a shared data structure, you lock the mutex associated with that data, and when you’ve finished accessing the data structure, you unlock the mutex.  

Mutexes are the most general of the data-protection mechanisms available in C++,
but they’re not a silver bullet:
 - it’s important to structure your code to protect the right data (see section 3.2.2)
 - avoid race conditions inherent in your interfaces (see section 3.2.3)
 - deadlock (see section 3.2.4)
 - protecting either too much or too little data (see section 3.2.8)

### 3.2.1 Use mutex
n C++, you create a mutex by constructing an instance of std::mutex , lock it with a call to the member function lock() , and unlock it with a call to the member function unlock().  

The following listing shows how to protect a list that can be accessed by multiple threads using a std::mutex , along with std::lock_guard . Both of these are declared in the <mutex> header.  
```c++
#include <list>
#include <mutex>
#include <algorithm>
std::list<int> some_list; //  1
std::mutex some_mutex; //  2
void add_to_list(int new_value)
{
    std::lock_guard<std::mutex> guard(some_mutex); //  3
    some_list.push_back(new_value);
}
bool list_contains(int value_to_find)
{
    std::lock_guard<std::mutex> guard(some_mutex); //  4
    return std::find(some_list.begin(), some_list.end(), value_to_find) != some_list.end();
}
```
there’s a single global variable 1 , and it’s protected with a corresponding global instance of std::mutex 2.
The use of std::lock_guard<std::mutex> in add_to_list() d and again in list_contains() e means that the accesses in these functions are mutually exclusive: list_contains() will **never see the list partway**
through a modification by add_to_list().

If all the member functions of he class lock the mutex before accessing any other data members and unlock it when done, the data is nicely protected from all comers.

Well, that’s not quite true, as the astute among you will have noticed: if one of the member functions returns a pointer or reference to the protected data, then it doesn’t matter that the member functions all lock the mutex in a nice orderly fashion, because you’ve just blown a big hole in the protection. 

*Any code that has access to that pointer or reference can now access (and potentially modify) the protected data without locking the mutex.*

Protecting data with a mutex therefore requires careful interface design, to
ensure that the mutex is locked before there’s any access to the protected data and
that there are no backdoors.

### 3.2.2 Structure code to protect right shared data
At one level, checking for stray pointers or references is easy; as long as none of the member functions return a pointer or reference to the protected data to their caller either via their return value or via an out parameter, the data is safe.

those functions that aren’t under your control might store the pointer or reference in a place where it can later be used without the protection of the mutex. Particularly dangerous in this regard are functions that are supplied at runtime via a function argument or other means, as in the next listing.
```c++
class some_data
{
        int a;
        std::string b;
    public:
        void do_something();
};
class data_wrapper
{
    private:
        some_data data;
        std::mutex m;
    public:
        template<typename Function>
        void process_data(Function func)
        {
            std::lock_guard<std::mutex> l(m);
            func(data); //  1  Pass “protected” data to user-supplied function
        }
};
some_data* unprotected;
void malicious_function(some_data& protected_data)
{
    unprotected = &protected_data;
}
data_wrapper x;
void foo()
{
    x.process_data(malicious_function); //  2 Pass in a malicious function
    unprotected->do_something(); //  3 Unprotected access to protected data
}
```
you have a guideline to follow, which will help you in these cases:  
*Don’t pass pointers and references to protected data outside the scope of the lock, whether by
returning them from a function, storing them in externally visible memory, or passing them as
arguments to user-supplied functions.*

Although this is a common mistake when trying to use mutexes to protect shared
data, it’s far from the only potential pitfall. As you’ll see in the next section, **it’s still
possible to have race conditions, even when data is protected with a mutex**.














