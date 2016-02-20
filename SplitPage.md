[Project #2 - Concurrent Index - CMU 15-721 :: Database Systems (Spring 2016)](http://15721.courses.cs.cmu.edu/spring2016/project2.html)
# Things to remember
* All the operations (search, update, insert, delete) should consider splitpage() which is basically calling the function **after their work is done** and if the **keycount>OFThresh**. (keycount update is taken care by the operation). **Things are different for Consolidation (first consolidate then work)**.
* ![Split Page Steps](git://github.com/larryxiao/15721/Selection_002.png)
* Split in three steps
  * Allocate Q (with a side link to R)
  * 
  *