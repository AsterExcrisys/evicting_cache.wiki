## 🚀 Getting Started

### 🛠 Requirements
- Java 17 or higher
- Maven (recommended as the project build system)
- IntelliJ IDEA (recommended for project structure)

### 🧪 Example Usage (CacheBuilder)

```java
import com.asterexcrisys.evicache.CacheBuilder;
import java.util.concurrent.TimeUnit;

public class Main {

    public static void main(String[] args) {
        Cache<Integer, String> cache = CacheBuilder
                .<Integer, String>newBuilder() // Creates a new builder, Cache<Integer, String> will be its return type in this case
                .evictionPolicy(EvictionPolicy.LRU) // Sets the policy to use when evicting elements from the cache, only applicable to fixed-length caches
                .expireTime(1, TimeUnit.MINUTES) // Sets the expiry time of all elements to 1 minute, only applicable to time-based caches
                .fixedCapacity(true) // Tells the builder that the returned cache should be of the fixed-length version
                .initialCapacity(10) // Sets the initial and, in this case, total capacity to 10
                .build(); // Initializes the cache with the specified parameters

        cache.put(1, "one");
        cache.put(2, "two");
        cache.put(3, "three");
        cache.put(4, "four");
        cache.put(5, "five");
        cache.get(1);
        cache.get(1);
        cache.get(2);
        cache.get(3);
        cache.get(2);
        cache.put(6, "six");
        cache.put(7, "seven");
        cache.put(8, "eight");
        cache.put(9, "nine");
        cache.put(10, "ten");
        cache.get(3);
        cache.get(8);
        cache.get(8);
        cache.get(7);
        cache.put(0, "zero"); // Evicts the least recently used element (4)
        cache.get(0);

        System.out.println(cache);  // Displays current state of cache through the overridden toString() method
    }

}
```

---

## 💡 Eviction Strategies

| Strategy     | Description                                                                                                                                                                           |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **LRU**      | Least Recently Used - removes the least recently accessed item                                                                                                                        |
| **LFU**      | Least Frequently Used - removes the least accessed item                                                                                                                               |
| **MRU**      | Most Recently Used - removes the most recently accessed item                                                                                                                          |
| **MFU**      | Most Frequently Used - removes the most accessed item                                                                                                                                 |
| **FIFO**     | First In, First Out - removes the first inserted item                                                                                                                                 |
| **LIFO**     | Last In, First Out - removes the last inserted item                                                                                                                                   |
| **Time**     | Time - lets you define a global expiry time (applies to all),<br/> after which elements will become inaccesible and<br/>removed lazily - removes the first inserted item              |
| **Expire**   | Expire - lets you define an expiry time for each element,<br/>after which only that element will become inaccesible and<br/>removed lazily - removes the item that is first to expire |
| **Priority** | Priority - removes the item with the least priority value                                                                                                                             |
| **Random**   | Random - removes an item at a random index/position