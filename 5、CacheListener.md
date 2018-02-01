`CacheListener`：缓存对象移除的通知器，由用户自己根据业务需求实现，当缓存对象被移除时，会回调其内部的callback方法，将对象的相关信息返回给业务。  
```
/**
 * 对象缓存的监听器，当缓存被淘汰时，内部会回调监听器的callback方法，返回缓存对象的相关信息
 * The listener of the object cache, when the cache is eliminated,
 * the callback method of the listener is callback, and the related
 * information of the cache object is returned
 * @param <K>
 * @param <V>
 * @author zxm 1261608273@qq.com
 */
public interface CacheListener<K,V> {
    /**
     * callback method
     * @param payload cache object payload
     */
    void callback(Payload<K,V> payload);
}
```   
方法的入参Payload是缓存对象的封装类，内部封装的属性有：  
```
public class Payload<K,V> {
    private K key;

    private V value;

    private long initAccessTime;//初始化时间

    public Payload(K key, V value, long initAccessTime){
        this.key = key;
        this.value = value;
        this.initAccessTime = initAccessTime;
    }
...
}
```