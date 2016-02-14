#B-tree traits
* Sets the traits (page size/node size) - set as 256kb to fit cache line
* Decide suitable values for the analogous component in our Bw Tree (

#B-tree class
* Parameters:
  * Key
  * Data
  * Value (<std::pair> of Key and Data)
  * KeyComparator
  * Traits
  * Duplicates support flag
  * Allocator
  * UsedAsSet flag