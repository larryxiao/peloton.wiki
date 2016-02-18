# Guidelines
* Difference between std::vector and unordered_map for mapping table
* lock free mapping table -> 
   * read(pid): pointer and 
   * write(pid,pointer) (spinning while loop with CAS) operations - caveat: see what happens for reads on non-existing keys
   * On node deallocation - delete pid entry from mapping table , write(pid, NULL)
* Use of global state parameters to perform BW tree consolidation and SMO asynchronously
* All read operation proceed normally as if it was a single-threaded scenario
* Use CAS only for writes

# SMO procedure
* First allocate memory for new node
* Install separator record at root, and give shortcut logical pointer to new node
* Once keys have been removed, install split record and create LPtr to new node
* Remove split record on consolidation of inner node
* In case of delete, install a split record and set key as max key of right node (i.e. the node being deleted)
* *Understand separator functionality*
* Range / in-exact match: Make a generic search implementation that behaves exactly according to flag (eq, neq, gt, lt, gte, lte) semantics passed and maintains appropriate state (follow bwtree paper approach)
* Focus on exact match for now
* Schedule all deletions via the epoch table

# List of different Delta Records
* DeltaInsert
* DeltaDelete
* DeltaSplitInner
* DeltaSplitLeaf
* Separator

# Different types of NODES
* Leaf
* Inner
* DeltaInsert
* DeltaDelete
* DeltaSplit
* Separator

# Code plan:
- [ ] Change OO design; get rid of DeltaChainType, make deltaRecords as node sub-types
- [ ] Make latch free mapping table interface
- [ ] Make lock-free linked list for Nodes API
   * A linked list of nodes, each node comes with a next pointer
   * struct LL -> node *head, pid, atomic<> chain_length
   * insert() -  lock free using CAS, spin on CAS and ++ chain length on success
   * read() - return head
   * set_pid(pid)
   * get_pid()
   * delete_node() - per consolidation, free LL node right away (except base node)
- [ ] Get search working (finish search, make test cases)
- [ ] Split page + Merge page ()
- [ ] Insert, Delete (by Friday night)

# Testing plan:
* Make unit tests for search
* Manually build a BwTree and run different search queries
  * Insert
  * Delete

# Update
- [ ] Make Leaf siblings singly linked, add next sibling logical ptr support to delta nodes
- [ ] Decide Value type of mapping table
- [ ] Add modify/update records
