# 🧠 EvictingCache

A Java-based library that implements multiple **cache eviction strategies**, including LRU, LFU, MRU, MFU, FIFO, and LIFO. Perfect for experimenting with in-memory caching behavior using fixed or variable-capacity caches. However, since most implementations internally use an array, they are not fit for storing large quantities of data; if that is your case, I would suggest you to use a library like [Guava](https://www.github.com/google/guava) or other any heap-based caches.

Be advised that this library is in no way ready for production as it is not fully covered by integration and unit tests just yet, so use it at your own discretion.

if you would like to know more about cache eviction policies and which one best fits your case, you can start by reading this [article](https://en.wikipedia.org/wiki/Cache_replacement_policies).
