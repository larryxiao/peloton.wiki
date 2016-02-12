[Project #2 - Concurrent Index - CMU 15-721 :: Database Systems (Spring 2016)](http://15721.courses.cs.cmu.edu/spring2016/project2.html)

# B+ Tree
* Using [stx::btree:multimap](https://panthema.net/2007/stx-btree/)
   * Store key and data in two parallel arrays on each B+ tree node
   * Create a temporary copy of each (key,data) using std::pair during traversal

* [btree_index.h](https://github.com/larryxiao/15721/blob/master/src/backend/index/btree_index.h)
  * Typedefs
     * **MapType** - stx::btree_multimap<KeyType, ValueType, KeyComparator>
  * Inherited Mutators
     * InsertEntry()
     * DeleteEntry()
  * Inherited Accessors
     * Scan()
     * ScanAllKeys()
     * ScanKey()
  
  * Cleanup() - use for GC?

  * Protected Members
     * [RWLock](https://github.com/larryxiao/15721/blob/master/src/backend/common/platform.h) - Implemented using pthread lock primitives
     * container - instance of MapType (stx B+ tree)
     * Comparator and Equality checker
    
* [btree_index.cpp](https://github.com/larryxiao/15721/blob/master/src/backend/index/btree_index.cpp)
   * InsertEntry() - Lookup the key, Use write index lock, Use the B-Tree API to insert, Release index write lock
   * DeleteEntry() - Acquire write lock, Search for pairs with the matching **ItemPointer** location, keep trying 
till a match is found, release write lock
   * Scan() -
        * SPECIAL CASE:- Checking if leftmost column is equal. If yes, ```ConstructLowerBoundKeyTuple()```

# Notes
  * [ ] **Can stx::btree be augmented with Bw-tree bookkeeping, instead of a clean-slate B+ Tree design?**

# Bw Tree

# Code Structure
* Interface [index.h](https://github.com/cmu-db/peloton/blob/master/src/backend/index/index.h#L102)
  * Mutators
    * // insert an index entry linked to given tuple
    * `virtual bool InsertEntry(const storage::Tuple *key, const ItemPointer location) = 0;`
    * // delete the index entry linked to given tuple and location
    * `virtual bool DeleteEntry(const storage::Tuple *key, const ItemPointer location) = 0;`
  * Accessors
    * // scan all keys in the index matching an arbitrary key
    * // scan the entire index, working like a sort
  * STATS
  * Utilities
  * // Generic key comparator between index key and given arbitrary key
  * Data members
* Bw Tree
  * [ ] **implement from scratch**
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