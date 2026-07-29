# 数据库、事务与 RPC 调用

## MyBatis SQL 注入

```xml
<!-- ❌ ${} 直接拼接用户输入（注入风险）-->
SELECT * FROM user WHERE name = '${name}'

<!-- ✅ #{} 参数绑定（PreparedStatement）-->
SELECT * FROM user WHERE name = #{name}

<!-- ⚠️ ${} 只用于列名/表名等结构性参数，且必须白名单校验 -->
ORDER BY ${column}  <!-- column 必须来自枚举/白名单，不能来自用户输入 -->
```

## N+1 查询

```java
// ❌ 循环内查询（N+1）
List<Order> orders = orderMapper.findAll();
for (Order order : orders) {
    User user = userMapper.findById(order.getUserId());  // N 次查询
    order.setUser(user);
}

// ✅ 批量查询 + Map 组装
List<Long> userIds = orders.stream().map(Order::getUserId).collect(toList());
Map<Long, User> userMap = userMapper.findByIds(userIds).stream()
    .collect(toMap(User::getId, u -> u));
orders.forEach(o -> o.setUser(userMap.get(o.getUserId())));

// ✅ MyBatis XML 批量查询
<select id="findByIds" resultType="User">
    SELECT * FROM user WHERE id IN
    <foreach collection="ids" item="id" open="(" separator="," close=")">
        #{id}
    </foreach>
</select>
```

## 事务边界

```java
// ❌ 在 private 方法上加 @Transactional（AOP 代理不生效）
@Transactional
private void saveInternal() { ... }

// ❌ 在 Controller 层开事务（数据库连接占用时间过长）

// ✅ 在 Service 层公共方法加事务
@Service
public class OrderService {
    @Transactional
    public void createOrder(OrderRequest req) { ... }

    @Transactional(readOnly = true)  // 读操作加 readOnly 提升性能
    public OrderDTO getOrder(Long id) { ... }
}

// ❌ 事务中调用外部 RPC / HTTP（事务时间过长、连接池耗尽）
@Transactional
public void createOrderWithNotify(OrderRequest req) {
    orderMapper.insert(order);
    notifyService.sendRPC(order);  // RPC 在事务内，危险
}

// ✅ RPC 在事务外调用，或用最终一致性方案
```

## 大结果集与分页

```java
// ❌ 无限制查全表
List<Order> orders = orderMapper.findAll();

// ✅ 必须有分页或条件限制
List<Order> orders = orderMapper.findByCondition(condition, pageNo, pageSize);
```

**数据库审查点：**
- XML mapper 中是否有 `${}` 拼接非白名单参数
- 是否存在循环内查询（N+1 问题）
- 批量操作是否用了 `<foreach>` 而非循环调用
- 大结果集查询是否有 LIMIT 保护
- 事务在 Service 层，不在 Controller/private 方法，不包含 RPC 调用
- 读操作是否加了 `readOnly = true`

## SCF / RPC 调用

```java
// ❌ 未判断 RPC 返回结果，直接取 data
UserInfo user = userFacade.getUser(userId).getData();
String name = user.getName();  // NPE 风险

// ✅ 先判断成功再取数据
Result<UserInfo> result = userFacade.getUser(userId);
if (result == null || !result.isSuccess() || result.getData() == null) {
    log.warn("获取用户信息失败，userId={}, result={}", userId, result);
    return fallbackValue;
}
String name = result.getData().getName();

// ❌ 循环中调用 RPC（串行，性能差，且超时风险累加）
for (Long userId : userIds) {
    UserInfo user = userFacade.getUser(userId).getData();
}

// ✅ 改为批量接口
Result<List<UserInfo>> result = userFacade.batchGetUsers(userIds);
```

**RPC 审查点：**
- 所有 RPC 返回值是否判断了 null 和 isSuccess()
- 是否在循环中调用 RPC（应改为批量接口）
- 是否有超时降级兜底处理
- 日志中是否记录了足够上下文（userId、traceId、关键入参）
