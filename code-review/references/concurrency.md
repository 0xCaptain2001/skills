# 并发与线程安全

## 线程不安全类

```java
// ❌ SimpleDateFormat 是线程不安全的（静态共享）
private static final SimpleDateFormat SDF = new SimpleDateFormat("yyyy-MM-dd");

// ✅ 方案一：ThreadLocal
private static final ThreadLocal<SimpleDateFormat> SDF =
    ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd"));

// ✅ 方案二：Java 8 DateTimeFormatter（天然线程安全）
private static final DateTimeFormatter DTF = DateTimeFormatter.ofPattern("yyyy-MM-dd");
```

## 共享状态

```java
// ❌ 单例 Bean（Spring Bean 默认 singleton）中有可变实例变量
@Service
public class OrderService {
    private List<String> cache = new ArrayList<>();  // 多线程共享！
}

// ✅ 用 ThreadLocal 或无状态设计，或改用并发集合

// ❌ HashMap 在并发环境下可能死循环或数据丢失
private Map<String, Object> cache = new HashMap<>();

// ✅ 并发场景用 ConcurrentHashMap
private Map<String, Object> cache = new ConcurrentHashMap<>();
```

## 原子操作与锁

```java
// ❌ 复合操作非原子（check-then-act）
if (!map.containsKey(key)) {
    map.put(key, value);  // 并发时可能重复 put
}

// ✅ ConcurrentHashMap 的原子操作
map.putIfAbsent(key, value);
map.computeIfAbsent(key, k -> createValue(k));

// ❌ 锁的范围太大，包含 I/O 操作
synchronized (this) {
    String data = readFromDB(id);  // I/O 在锁内
    process(data);
}

// ✅ 缩小锁范围，I/O 在锁外
String data = readFromDB(id);
synchronized (this) {
    process(data);
}

// ❌ 锁顺序不一致，潜在死锁
// 线程 A: lock(a) then lock(b)
// 线程 B: lock(b) then lock(a)

// ✅ 全局统一锁顺序

// ❌ 手动释放锁，异常时死锁
lock.lock();
doWork();  // 若抛异常，unlock 不会执行
lock.unlock();

// ✅ 锁在 finally 中释放
lock.lock();
try {
    doWork();
} finally {
    lock.unlock();
}
```

**审查点：**
- 静态字段中是否有 SimpleDateFormat、ArrayList、HashMap 等非线程安全对象
- @Service/@Component 单例 Bean 中是否有可变实例变量
- 多步骤判断+修改（check-then-act）是否缺乏同步
- 锁的范围是否包含不必要的 I/O 或耗时操作
- 多个锁的获取顺序是否全局一致
