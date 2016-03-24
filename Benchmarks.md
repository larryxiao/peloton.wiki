# YCSB Memcached
* get, gets, set, add, replace, delete, incr, decr, append, prepand, touch, stats, verbosity, quit, version, cas
* Errors returned:
 * ERROR - in general
 * For increment on non-integer value: CLIENT_ERROR cannot increment or decrement non-numeric value
 * Invalid mem allocation or invalid mem access: CLIENT_ERROR bad data chunk
 * NOT_STORED

* Running the workload: https://github.com/brianfrankcooper/YCSB/wiki/Running-a-Workload
* Adding DB interface layer: https://github.com/brianfrankcooper/YCSB/wiki/Adding-a-Database
* https://github.com/brianfrankcooper/YCSB/wiki/Using-the-Database-Libraries

* Schema design: timestamp, key, value, flag, size, exprTime

* Pending
 * ~~check for CAS in YCSB, gets~~
 * expiration time - Check for validity : exprTime==0 implies infinite, CurrentTS-storedTS>exprTime then expired
 * size - need computation (key+value)? if size-value > size(value), bad chunk error
 * flag - significance? just store 32 bit unsigned integer in a different column

* SQL translation
 * get - select on key (validate on )
 * set - insert is exists update 
 * add - insert (fail if exists)
 * replace - update (fail if not exists)
 * delete - delete from (NOT_FOUND if no rows are returned)


