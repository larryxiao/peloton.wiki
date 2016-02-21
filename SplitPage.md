[Project #2 - Concurrent Index - CMU 15-721 :: Database Systems (Spring 2016)](http://15721.courses.cs.cmu.edu/spring2016/project2.html)
# Things to remember
* All the operations (search, update, insert, delete) should consider splitpage() which is basically calling the function **after their work is done** and if the **keycount>OFThresh**. (keycount update is taken care by the operation). **Things are different for Consolidation (first consolidate then work)**.
* **3 Steps to split**
* [[https://github.com/larryxiao/15721/blob/splitpage/Selection_002.png | alt=3 Steps to split]]
* Split in three steps
  * Allocate Q 
    * with a side link to R ( updateSideLink(Q) )
    * copy keys to Q with values greater than Kp (need a function to find the center key from the delta chain - findSeperatorKeyFoSplit() )
    * If succeeds, then delete P->R side link
  * Split delta is created with CAS on P
    * sibling pointer to Q
    * It stores Kp (sep. key for P,Q)
  * Separator delta or the index delta is created with CAS on parent of P and R. 
    * With Kp and Kq.
    * Pointer to Q for [Kp,Kq)

# Pseudo Code
* bool splitPage(pPID, pParentPID)
  * qPID = allocatePID()
  * qPID->sibling = P->sibling
  * Kp = getSeperatorKeyForSplit(pPID) //considers all the keys (insert/delete deltas as well) in the pPID node
  * Kq = getHighKeyForP(pParentPID, Kp)
  * splitDel = createSplitDeltaNode(qPID, Kp) //sibling pointer to Q
  * CAS to Insert Split delta (splitDel) at pPID
    * return false if failure else
    * if success: P->sibling = NULL 
  * CAS update with number of nodes(after split) on P 
  * sepDel = createSeperatorDelta(pParentPID, Kp, Kq, Q) //it sets pointer to Q if range matches
  * CAS to install sepDel

# Issues
* Consolidation with MergeDel, IndexDel
* setting sibling to NULL_PID, is that okay
* duplicate keys