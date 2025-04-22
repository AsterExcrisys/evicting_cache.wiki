## 📦 Package Structure

```
com.asterexcrisys.evicache
│
├── access              # Access-based cache implementations                      
│   ├── fixed                   # Fixed-size versions
│   │   ├── LRUCache.java
│   │   └── MRUCache.java
│   │
│   └── variable                # Variable-size versions
│       ├── LRUCache.java
│       └── MRUCache.java
│
├── frequency           # Frequency-based cache implementations
│   ├── fixed                   # Fixed-size versions
│   │   ├── LFUCache.java
│   │   └── MFUCache.java
│   │
│   └── variable                # Variable-size versions
│       ├── LFUCache.java
│       └── MFUCache.java
│
├── order               # Order-based cache implementations
│   ├── fixed                   # Fixed-size versions
│   │   ├── FIFOCache.java
│   │   └── LIFOCache.java
│   │
│   └── variable                # Variable-size versions
│       ├── FIFOCache.java
│       └── LIFOCache.java
│
├── time                # Time-based cache implementations
│   ├── fixed                   # Fixed-size versions
│   │   ├── TimeCache.java
│   │   └── ExpireCache.java
│   │
│   └── variable                # Variable-size versions
│       ├── TimeCache.java
│       └── ExpireCache.java
│
├── extra               # Extra cache implementations (e.g priority-based or random-based)
│   ├── fixed                   # Fixed-size versions
│   │   ├── PriorityCache.java
│   │   └── RandomCache.java
│   │
│   └── variable                # Variable-size versions
│       ├── PriorityCache.java
│       └── RandomCache.java
│
├── Cache.java              # Interface that any and all caches implement
├── CacheBuilder.java       # Self-explanatory, used to easily build caches with different eviction strategies
├── CacheRecorder.java      # Self-explanatory, used to record core metrics of any type of cache
├── EvictionPolicy.java     # Enumeration that contains any and all types of eviction strategies
└── MetricType.java         # Enumeration that contains any and all types of metrics recorded by CacheRecorder
```