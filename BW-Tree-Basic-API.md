# Lock Free Table
* One static vector block

# Bookeeping parameters
* int chain_length : total length of delta chain (used by consolidate)
* int record_count : net record count (-1 for deletes, used by split/merge)
* int consolidate_threshold_leaf : consolidation threshold for leaf
* int consolidate_threshold_inner : consolidation threshold for inner (maybe use different value from leaf, as inner delta chain might not grow much)
* int split_threshold : threshold for split (maybe stick with same value for both inner and leaf nodes)
* int merge_threshold : threshold for merge (maybe stick with same value for both inner and leaf nodes)
* Maybe a level parameter to identify leaves? Add this parameter to Node struct.

# Possible delta nodes
* Built on inner nodes
  * IndexDelta (insert)
  * DeleteIndex (delete)
  * DeltaSplitInner (insert)
  * RemoveNodeInner (delete)
  * MergeInner (delete)

* Built on leaf nodes
  * DeltaInsert 
  * DeltaDelete
  * DeltaSplitLeaf (insert)
  * RemoveNodeLeaf (delete)
  * MergeLeaf (delete)


# binary_search(pid, key) 
* returns position of found key in page (-1, otherwise)

# struct TreeOpResult
* Tree operations include search, insert and delete
* Search result - either operation failure or (true, value)
* Insert result - either operation failure or success
* Delete Result - either operation failure or success
* Members:
 * bool status : true, if op succeeded, false otherwise
 * ValueType value : valid searched value, nullptr for other operations or cases

# struct TreeOpResult do_tree_operation(key, fp *leaf_operation)
* (leaf level operations could be search_leaf or update_leaf_delta_chain)
* start from root
* if top delta record is:
  * RemoveNodeInner(Node P): Cancel current search, return TreeOpResult(false, nullptr)
* If chain_length > consolidate_threshold_leaf:
  * Try to consolidate node

* Check top delta record again: 
   * IndexDelta(Node P): If key in range of Kp and Kq? Recurse using shortcut logical pointer to Q, else go down delta chain of P
   * **DeleteIndex(Node P): For now, If key in range of Kp and Kq? Recurse using shortcut logical pointer to Q, else go down delta chain of P**
   * DeltaSplitInner(Node P): If key < split key, go down delta chain of P, else, recurse using logical ptr of Q (right)
   * **MergeInner(Node P): Check split key. If < split key? go down delta chain of P. Else, recurse using logical ptr of Q. (VERIFY)**
   * Base inner node(Node P) : Do binary search on this node
     * Search return value in node size range? 
      * if child node is non-leaf, recurse into child node
      * otherwise, call {result = leaf_operation()} on child node
     * Search return value equal to max key vector size? Use sibling pointer and traverse sibling's delta chain
     * Otherwise, error case, exit this loop

* Reach here either after recursion or after traversing delta chain
* result = (recursion return value or nullptr)
* if record_count > split_threshold:
  * do SplitPage()
* if record_count < merge_threshold:
  * do MergePage()
* if result == nullptr:
   * Delta chain traversal didn't eventually recurse. This is an exception case, return TreeOpResult(false, nullptr)
   * Otherwise, propagate lower result from recursion (return result;)

# struct TreeOpResult search_leaf(PID):
* check top node of delta chain
  * RemoveNodeInner(Node P)? - Cancel current search, return TreeOpResult(false, nullptr)
* If chain_length > consolidate_threshold_leaf:
  * Try to consolidate node

* while key is not found?
  * DeltaInsert? If key matches, 
    * True? return value
    * False? continue P's chain traversal
  * DeltaDelete? If key matches 
    * True? return nullptr
    * False? continue P's chain traversal
  * DeltaSplitLeaf(Node P)? if key < Kp
    * True? continue P's chain traversal
    * False? take logical pointer to Q
  * MergeSplitLeaf(Node P)? if key < Kp
    * True? continue P's chain traversal
    * False? take logical pointer to Q
  * if we have reached base leaf node(Node P)? : Do binary search on this node
     * Search return value in node size range? Return TreeOpResult(true, value)
     * Search return value equal to max key vector size? Use sibling pointer and traverse sibling's delta chain
     * Otherwise, error case, exit this loop
* if record_count > split_threshold:
 * do SplitPage()
* if record_count < merge_threshold:
 * do MergePage()

# struct TreeOpResult update_leaf_delta_chain(PID, DeltaNodeType, Key, Value)
* check top node of delta chain
  * RemoveNodeInner(Node P)? - Cancel current search, return TreeOpResult(false, nullptr)
* If chain_length > consolidate_threshold_leaf:
  * Try to consolidate node

* new_node = new (DeltaInsert/DeltaDelete)
* Keep trying CAS on mapping_table[PID] till the new node is installed

* if record_count > split_threshold:
 * do SplitPage()
* if record_count < merge_threshold:
 * do MergePage()

* operation succeeded, return TreeOpResult(true, nullptr)

# BWTree::Search(key)
* Keep trying do_tree_operation(key, search_leaf) till success
* maybe give up after too many failures?

# BWTree::Insert(key, value)
* keep trying do_tree_operation(key, update_leaf_delta_chain) till success

# BWTree::Delete(key, value)
* keep trying do_tree_operation(key, update_leaf_delta_chain) till success


# Points left to discuss
* <del> Delete case management (in bold here) <del>
* <del> Search path maintenance and parent merge edge case handling - (fail operation, start again) <del>
* <del> Current search implementation doesn't return till all possible SMO's / Consolidation are done. Find a workaround to this. <del>
* MERGE CORNER CASE - assumption: right node is the one to get deleted. What if left-most node has to get deleted?
   

