[Project #2 - Concurrent Index - CMU 15-721 :: Database Systems (Spring 2016)](http://15721.courses.cs.cmu.edu/spring2016/project2.html)
# About Checkpoint Tests:
* First of all, there are no specific tests for the checkpoint, if we make reasonable progress then we should be fine. (Single Threaded was just an example, other example was to implement concurrent insert)
* Basic tests in the testing suite:
  * Single Threaded insert
  * Single Threaded Delete
  * Multi threaded insert  


# Plan
* Required Data Structures
  * Unordered Map of PageIDs to BTree physical pointer
  * Custom B-tree implementation based on [stx::btree.h](https://github.com/bingmann/stx-btree/blob/master/include/stx/btree.h)
     * Nodes can be of variable size
     * Use separator and split entries to update tree structure
     * Delta lists - Linked list of records to the corresponding page
     * List consolidation
     * Epoch based garbage collection (Epoch Table)

  * Design decisions
     * Tree structure update frequency
     * List consolidation frequency - Once the length of the list reaches a certain value, force every new thread to perform consolidation. Using compare and swap (CAS), only one operation would succeed and every other thread resumes with a new insert/delete operation (recommended by the Hekaton paper)
     * Implementation of Epoch Table (Concurrent Skip Lists were recommended by Andy)
     * SMOs - maintain consistency during the updates ( Further, threads observing an in-progress SMO do not block, but rather take steps to complete the SMO

* Software Design
  * Design an API for BW-tree analogous to the existing BTree implementation (i.e. InsertEntry(), DeleteEntry(), ScanAllKeys(), etc)
  * Each node/page in our BwTree just needs to maintain the PageIDs of the children -> logical pointer
  * Only the standard search algorithm needs to be implemented similar to standard B+ trees
  * Insert and Deleted modified to support Deltas and Consolidation

To be further updated after reading [stx::btree.h](https://github.com/bingmann/stx-btree/blob/master/include/stx/btree.h). Bulk of the code could be reused from here.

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