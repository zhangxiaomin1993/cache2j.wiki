Welcome to the crow-cache wiki!
package com.test.zxm.cache;

import com.test.zxm.cache.core.Cache;
import com.test.zxm.cache.core.CacheBuilder;
import com.test.zxm.cache.core.CacheLoader;
import com.test.zxm.cache.listener.ExpirationListener;
import com.test.zxm.cache.monitor.MonitorType;

public class Main {
    public static void main(String[] args) throws Exception{
        Cache<String,String> cache = new CacheBuilder<>()
                .listener(new ExpirationListener())
                .monitor(MonitorType.TTL,3*1000,1*1000)
                .build(new CacheLoader<Object, Object>() {
                    @Override
                    public String load(Object key) {
                        return key.toString() + "111";
                    }
                });

        //cache.put("java","java");
        System.out.println(cache.get("java"));
        Thread.sleep(5000);
        System.out.println(cache.get("java"));
    }
}