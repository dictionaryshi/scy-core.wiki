* 对ThreadLocal进行扩展, 支持Map数据结构。
* 借助TransmittableThreadLocal解决ThreadLocal遇到线程池时传递数据不正确的问题。

1. public static Map<String, Object> getThreadLocalMap() 获取上下文。
1. public static void put(String key, Object value) 添加key value。
1. public static Object get(String key) 查找key。
1. public static Object remove(String key) 删除key。
1. public static void clear() 清空上下文。