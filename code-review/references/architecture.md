# 架构、性能与可维护性

## 分层依赖规则

本项目标准分层：`Facade → Biz → Service → Manager → Mapper`

```
// ❌ Mapper 直接出现在 Facade 实现中（跳层）
public class UserFacadeImpl implements IUserFacade {
    @Autowired
    private UserMapper userMapper;  // 应通过 Service/Manager 访问
}

// ❌ Service 层反向依赖 Facade（循环依赖）
public class OrderService {
    @Autowired
    private IUserFacade userFacade;  // 内部服务不应调用对外 Facade
}

// ✅ 依赖只向下，不反向
Facade → Biz → Service → Manager → Mapper
```

**架构审查点：**
- 依赖方向是否符合 `Facade→Biz→Service→Manager→Mapper`
- 是否存在 contract 模块反向引用 service 实现
- 是否存在循环依赖（A→B→C→A）

## SOLID 快速检查

| 原则 | 识别信号 | 审查问题 |
|------|----------|----------|
| **S 单一职责** | 类名含 Manager/Handler/Processor；类 > 300 行；方法 > 7 个 | "这个类负责哪些事情？能否拆分？" |
| **O 开闭原则** | 大量 if-else/switch 处理不同类型；添加新功能需改核心类 | "添加新类型需要修改哪些文件？" |
| **L 里氏替换** | 子类方法为空实现或 throw UnsupportedException；需要强转才能使用 | "用子类替换父类，调用方是否要改？" |
| **I 接口隔离** | 接口 > 7 个方法；实现类有空方法 | "所有实现类都用了接口的每个方法吗？" |
| **D 依赖倒置** | 高层直接 new 低层具体类；难以 Mock 测试 | "这个类的依赖能否被 Mock 替换？" |

## 架构反模式

| 反模式 | 识别信号 |
|--------|----------|
| **上帝类** | 单个类 > 500 行，承担过多职责 |
| **循环依赖** | A → B → C → A |
| **大泥球** | 任意层次随意调用其他层 |
| **复制粘贴** | 相同逻辑出现在 3 处以上 |

## 性能审查

### 算法复杂度

```java
// ❌ 嵌套循环 O(n²)
for (User u : users) {
    for (Order o : orders) {
        if (o.getUserId().equals(u.getId())) { ... }
    }
}

// ✅ 用 Map 降为 O(n)
Map<Long, User> userMap = users.stream().collect(toMap(User::getId, u -> u));
for (Order o : orders) {
    User u = userMap.get(o.getUserId());
}

// ❌ List.contains() 在循环中，O(n²)
for (String id : ids) {
    if (existingList.contains(id)) { ... }
}

// ✅ 转 Set，O(n)
Set<String> existingSet = new HashSet<>(existingList);
for (String id : ids) {
    if (existingSet.contains(id)) { ... }
}
```

### 字符串操作

```java
// ❌ 循环中字符串拼接（每次创建新对象）
String result = "";
for (String s : list) {
    result += s;
}

// ✅ StringBuilder
StringBuilder sb = new StringBuilder();
for (String s : list) {
    sb.append(s);
}
String result = sb.toString();
```

**性能审查点：**
- 是否有 O(n²) 嵌套循环（用 Map/Set 优化）
- 循环中是否有数据库查询（N+1，详见 database.md）
- 循环中是否有字符串拼接（用 StringBuilder）
- 高频查询是否有缓存保护

## 代码可维护性

```java
// ❌ 魔法数字/字符串
if (status == 2) { ... }
if ("PENDING".equals(type)) { ... }

// ✅ 常量或枚举
if (status == OrderStatus.PAID.getCode()) { ... }
if (OrderType.PENDING == type) { ... }

// ❌ 方法超长（> 50 行），混合多个业务逻辑

// ✅ 拆分为语义清晰的子方法
public void processOrder(Order order) {
    validateOrder(order);
    deductInventory(order);
    chargeUser(order);
    createOrderRecord(order);
}
```

**可维护性审查点：**
- 魔法数字/字符串是否提取为常量或枚举
- 方法长度是否超过 50 行（超过建议拆分）
- 类的职责是否单一
- 字段命名是否清晰（避免 `a`、`tmp`、`data2`）
- 是否有重复代码块（超过 3 次应提取公共方法）
- TODO 注释是否遗留在生产代码中
