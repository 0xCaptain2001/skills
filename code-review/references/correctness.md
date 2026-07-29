# 正确性与异常处理

## 空指针（NPE）

```java
// ❌ 链式调用未判空
String name = user.getProfile().getName().trim();

// ✅ 逐层判断
if (user.getProfile() != null && user.getProfile().getName() != null) {
    name = user.getProfile().getName().trim();
}

// ✅ Java 8 Optional（仅用于返回值，不用于参数/字段）
Optional.ofNullable(user.getProfile())
    .map(Profile::getName)
    .map(String::trim)
    .orElse("");
```

**审查点：**
- 方法返回值是否可能为 null，调用方是否判断
- 集合是否用了 `Collections.emptyList()` 做默认值，避免 null 集合
- RPC / 数据库查询结果是否判断了 null 再取字段

## Optional 正确用法

```java
// ❌ Optional 用作参数或字段
public void process(Optional<String> name) { ... }  // 增加调用复杂度
private Optional<String> email;  // 序列化问题

// ✅ Optional 仅用于返回值
public Optional<User> findUser(String id) { ... }

// ❌ 还在用 isPresent() + get()
if (opt.isPresent()) return opt.get().getName();

// ✅ 使用函数式 API
return opt.map(User::getName).orElse("Unknown");
```

## Stream API

```java
// ❌ 简单循环用 Stream（性能开销 + 可读性差）
items.stream().forEach(item -> process(item));

// ✅ 简单场景直接 for-each
for (var item : items) { process(item); }

// ❌ 过长的 Stream 链难以调试
list.stream().filter(...).map(...).peek(...).sorted(...).collect(...);

// ✅ 拆分为有意义的步骤
List<X> filtered = list.stream().filter(...).collect(toList());
```

**审查点：**
- Stream 是否在简单场景下被滥用
- `.peek()` 是否被用于副作用（应用 `.forEach()`）
- 大集合操作是否考虑了 `parallelStream()` 的线程安全问题

## 集合与循环

```java
// ❌ 循环中修改集合（ConcurrentModificationException）
for (Item item : list) {
    if (item.isExpired()) list.remove(item);
}

// ✅ 用 removeIf
list.removeIf(Item::isExpired);

// ❌ 整数溢出
int total = a + b;  // a、b 都是大 int 时溢出

// ✅ 用 long 或 Math.addExact
long total = (long) a + b;

// ❌ 浮点数直接比较
if (price == 0.1) { ... }  // 精度问题

// ✅ 用 BigDecimal 或精度容差
if (Math.abs(price - 0.1) < 1e-9) { ... }
```

## 异常处理

```java
// ❌ 空 catch 块——吞掉异常
try {
    doSomething();
} catch (Exception e) { }

// ❌ e.printStackTrace()——不应在生产代码使用
} catch (Exception e) {
    e.printStackTrace();
}

// ❌ catch Exception 太宽泛，掩盖具体错误类型
} catch (Exception e) {
    log.error("failed", e);
    return null;
}

// ✅ 捕获具体异常 + 有上下文的日志 + 合理处理
} catch (IOException e) {
    log.error("读取文件失败，path={}", path, e);
    throw new BizException("文件读取失败，请重试");
}

// ❌ finally 中抛异常会覆盖原始异常
try {
    doWork();
} finally {
    cleanup();  // 若 cleanup() 抛异常，原始异常丢失
}

// ✅ finally 中的异常单独处理
} finally {
    try { cleanup(); } catch (Exception ex) { log.warn("cleanup failed", ex); }
}
```

**审查点：**
- 是否有空 catch 块
- 是否用 `e.printStackTrace()` 而非 Slf4j
- 异常是否正确向上传递或转换为业务异常
- finally 块是否可能覆盖原始异常
