## 📈 Future Improvements
- ✅ Provide extensive documentation (both via Javadoc and GitHub Wikis)
- ⏳ Add thread-safe versions
- ⏳ Add serialization support
- ⏳ Add iterator support
- ⏳ Add benchmark performance for each strategy
- ⏳ Add FIFO, LIFO, Time/Expire, and Random eviction strategies

---

## 🔍 Considerations

Considering the results of the benchmarks performed on access-based and frequency-based caches, reporting that the `remove` operation is by far the most time-consuming, I have come to the conclusion that such is because of it immediately nullifying the elements removed and thus indirectly calling the garbage collector to free up the unreferenced memory addresses, for this reason I am taking into account the possibility of implementing a `lazy remove` instead.

A `lazy remove` will leave the elements referenced in the array and just reduce the size, so that they become 'virtually inaccesible'. The actual removal will happen when they are overwritten by new elements or evicted completely from the cache.