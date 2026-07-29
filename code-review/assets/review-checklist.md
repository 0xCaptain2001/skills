# Java Code Review 快速 Checklist

## 正确性
- [ ] 链式调用有判空，集合不返回 null
- [ ] RPC 返回值判断了 null 和 isSuccess()
- [ ] 无空 catch 块，异常有日志有处理
- [ ] 循环中未修改正在遍历的集合
- [ ] 整数运算无溢出风险
- [ ] 浮点数比较用精度容差或 BigDecimal

## 并发
- [ ] 静态字段无 SimpleDateFormat、HashMap 等非线程安全对象
- [ ] Spring Bean 无可变实例变量（或已正确同步）
- [ ] 锁范围内无 I/O 操作，锁顺序全局一致
- [ ] ConcurrentHashMap 使用了原子操作（putIfAbsent、computeIfAbsent）
- [ ] 自定义锁在 finally 中释放

## 数据库
- [ ] MyBatis XML 无 `${}` 拼接用户输入
- [ ] 无 N+1 查询（无循环内 DB 调用）
- [ ] 批量操作用 `<foreach>` 而非循环
- [ ] 大结果集有 LIMIT 保护
- [ ] 事务在 Service 层，不在 Controller/private 方法，不包含 RPC

## 安全
- [ ] 无硬编码密码/密钥/Token
- [ ] 日志无敏感字段明文（手机号、身份证、密码）
- [ ] 对外接口有身份/权限校验

## 性能
- [ ] 无 O(n²) 嵌套循环（可用 Map/Set 优化）
- [ ] 循环中无字符串拼接（用 StringBuilder）
- [ ] 高频查询有缓存保护

## 架构
- [ ] 依赖方向符合 Facade→Biz→Service→Manager→Mapper
- [ ] 无循环依赖
- [ ] 无重复代码块（> 3 处）
- [ ] 魔法值提取为常量/枚举

## 日志
- [ ] 使用 `{}` 占位符，非字符串拼接
- [ ] error 日志传入了异常对象
- [ ] 关键业务节点有足够日志

## 资源
- [ ] IO 资源用 try-with-resources 自动关闭
- [ ] 无 e.printStackTrace()，使用 Slf4j logger
