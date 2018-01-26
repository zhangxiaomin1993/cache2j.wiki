Welcome to the crow-cache wiki!The follow is test demo:
![cache](D:\桌面\crow-cache.png)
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