[Project #2 - Concurrent Index - CMU 15-721 :: Database Systems (Spring 2016)](http://15721.courses.cs.cmu.edu/spring2016/project2.html)
# About Checkpoint Tests
* First of all, there are no specific tests for the checkpoint, if we make reasonable progress then we should be fine. (Single Threaded was just an example, other example was to implement concurrent insert)
* Basic tests in the testing suite:
  * Single Threaded insert
  * Single Threaded Delete
  * Multi threaded insert  


# Code Structure
* Bw Tree Index
  * [ ] **use the bw tree to implement the index interface**

# Lock free primitives
* [Atomic operations library - cppreference.com](http://en.cppreference.com/w/cpp/atomic)
  * [Data Structures](http://en.cppreference.com/w/cpp/atomic/atomic)
    * `std::atomic<T*>`
  * [CAS in C++](http://en.cppreference.com/w/cpp/atomic/atomic_compare_exchange)
    * `compare_exchange_{weak/strong}(expected, desired, memory_order success, memory_order failure)`
    * [std::memory_order](http://en.cppreference.com/w/cpp/atomic/memory_order)
      * std::memory_order specifies how regular, non-atomic memory accesses are to be ordered around an atomic operation.
```cpp
bool compare_exchange_weak( T& expected, T desired, std::memory_order success, std::memory_order failure );
bool compare_exchange_weak( T& expected, T desired, std::memory_order success, std::memory_order failure ) volatile;
bool compare_exchange_weak( T& expected, T desired, std::memory_order order=std::memory_order_seq_cst );
bool compare_exchange_weak( T& expected, T desired, std::memory_order order=std::memory_order_seq_cst ) volatile;
bool compare_exchange_strong( T& expected, T desired, std::memory_order success, std::memory_order failure );
bool compare_exchange_strong( T& expected, T desired, std::memory_order success, std::memory_order failure ) volatile;
bool compare_exchange_strong( T& expected, T desired, std::memory_order order = std::memory_order_seq_cst );
bool compare_exchange_strong( T& expected, T desired, std::memory_order order = std::memory_order_seq_cst ) volatile;
```
## Writing Lock-free Data Structures
* [15410 L31_Lockfree](https://www.cs.cmu.edu/~410-s05/lectures/L31_LockFree.pdf)

# Multicore data structures 
* delta updates using CAS to update pointer references