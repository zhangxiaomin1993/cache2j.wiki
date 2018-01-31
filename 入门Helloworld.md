我们先看一段demo示例：  
`public static void main(String[] args) throws Exception{
        Cache<String,Object> cache = CacheBuilder.newBuilder()
                .listener(new DefaultListener())
                .factor(0.1)
                .interval(1000)
                .ttl(5000)
                .maximum(20)
                .monitor(MonitorType.TTL)
                .build(new CacheLoader<String,Object>(){
                    @Override
                    public Object load(String key) {
                        return key+"-aaaa";
                    }
                });
        for(int i=0;i<30;i++){
            cache.put("key"+i,"value"+i);
            Thread.sleep(200);
        }

        Thread.sleep(6000);
        System.out.println(cache.get("java"));
    }`