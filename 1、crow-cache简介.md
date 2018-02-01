Welcome to the crow-cache wiki!  
`crow-cache`是一款超级轻量的进程内缓存框架，基于java语言实现，底层存储基于`ConcurrentHashMap`,核心功能包括：  
1、提供了基于K,V形式的对象存储/查询能力；  
2、支持多种类型的缓存淘汰策略，包括基于ttl（过期时间）方式和cap（容量）方式；  
3、提供了缓存监听器供用户实现并注册（缓存被淘汰时会回调监听器的`callback`方法）；  
4、支持缓存过期自动加载/更新机制（实现`CacheLoader`）；  
5、支持缓存命中率相关统计（`cacheBuilder.stats()`）；  
（PS：这款小框架实现较为简单，完全基于个人业余爱好角度开发，目前尚未做任何专业的压测，请勿作为商用，谢谢支持）  
后续章节：  
2、[领域建模图](https://github.com/zhangxiaomin1993/crow-cache/wiki/2%E3%80%81%E9%A2%86%E5%9F%9F%E5%BB%BA%E6%A8%A1%E5%9B%BE)  
3、[入门示例](https://github.com/zhangxiaomin1993/crow-cache/wiki/3%E3%80%81%E5%85%A5%E9%97%A8%E7%A4%BA%E4%BE%8B)  
4、[CacheBuilder](https://github.com/zhangxiaomin1993/crow-cache/wiki/4%E3%80%81CacheBuilder)
