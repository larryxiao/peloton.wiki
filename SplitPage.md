[Project #2 - Concurrent Index - CMU 15-721 :: Database Systems (Spring 2016)](http://15721.courses.cs.cmu.edu/spring2016/project2.html)
# Things to remember
* All the operations (search, update, insert, delete) should consider splitpage() which is basically calling the function **after their work is done** and if the **keycount>OFThresh**. (keycount update is taken care by the operation). **Things are different for Consolidation (first consolidate then work)**.
* **3 Steps to split**
* [[https://github.com/larryxiao/15721/blob/master/Selection_002.png | alt=3 Steps to split]]
* Split in three steps
  * Allocate Q 
    * with a side link to R ( updateSideLink(Q) )
    * copy keys to Q with values greater than Kq (need a function to find the center key from the delta chain - findSeperatorKeyFoSplit() )
  *  Split ![equation](http://www.sciweavers.org/tex2img.php?eq=1%2Bsin%28mc%5E2%29&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=)
  *