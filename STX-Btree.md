#B-tree traits
* Sets the traits (page size/node size) - set as 256kb to fit cache line
* Decide suitable values for the analogous component in our Bw Tree

#B-tree class
* Parameters:
  * Key
  * Data (stored only in leaves)
  * Value (<std::pair> of Key and Data, as recommended by std) Key and Data aren't stored together.
  * KeyComparator
  * Traits
  * Duplicates support flag
  * Allocator
  * UsedAsSet flag

* Empty tree, Copy and Range constructors
* Key comparator primitives
* Memory management - Allocate, Initialize, Delete, Copy, Clear (full tree de-allocation)
* Set the number of leaf slot and inner-node slots. Make these values public.
* Node parent struct
  * Level, # of slots used
* Inner Node (extends Node)
  * Allocator
  * Keys
  * Pointers to children
  * Initializers
  * IsFull, IsEmpty checkers
* Leaf Node (extends Node)
  * Allocator
  * Doubly Linked List: Pointers to next and previous nodes
  * Children's keys
  * full/underflow checkers
  * SetSlot() -> Sets key pair in the node's slot
  * Pair-to-Value converters
 * Copy recursive - Deep copy

# Insert
* Traverse the tree recursively using insert_descend()
* Try to add the key, in the current node
* If the node has an overflow, split the node, inform the parent about the split 
* At parent, if it is also full, split and add the node to the appropriate split

# Search
  * Node search
    * find_lower(n) - Use binary search to find the first key <= n
    * find_upper(n) - Use binary search to find the first key > n
    * exists() - Key existence B-Tree search
    * find() - Look for key, return iterator to the key/data slot
    * count(key) - Count the # of occurrences of the key in the tree
    * lower_bound() - like find_lower(), returns an iterator
    * upper_bound() - like find_upper(), returns an iterator
    * equal_range() - Return both upper and lower bound for the key

# Iterators
  * Provide forward and reverse iterators
  * Current node pointer
  * *, ==, ++ and -- operator overloading

# Statistics
  * item count
  * # of leaves
  * # of inner nodes 
  * # of available slots in each nodes