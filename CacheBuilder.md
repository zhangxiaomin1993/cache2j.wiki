`CacheBuilder`是缓存Cache实例的构造器，通过它可以设置相关属性，并利用build方法生成对象。  
内部属性：
```
public final class CacheBuilder<K,V>{
    private CacheListener listener;
    private MonitorType type;
    private Stats stats;

    long ttl = Long.MAX_VALUE;
    long interval = Long.MAX_VALUE;
    int maximum = Integer.MAX_VALUE;
    double factor = 0.2;
    ...
}
```