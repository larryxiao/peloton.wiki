#B-tree traits
* Sets the traits (page size/node size) - set as 256kb to fit cache line
* Decide suitable values for the analogous component in our Bw Tree (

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
  * Pair-to-Value convertors
