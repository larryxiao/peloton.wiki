## Meeting with Joy

* What strategy to adopt to identify different tables with the Memcached API
* For a given key, do we simply return a list of all the tuples containing that key as the corresponding value?

## Tentative work division

* Siddharth - Making a new socket for memcached support, spawning worker threads to service the request, unit tests