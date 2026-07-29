# 安全审查、日志规范与资源释放

## 安全审查

```java
// ❌ 硬编码密码/密钥/Token
private static final String SECRET = "abc123456";
String password = "admin@123";

// ✅ 从配置中心或环境变量读取
@Value("${app.secret}")
private String secret;
```

**必检清单：**
- [ ] 代码或配置文件中无硬编码密码/密钥/Token/AK/SK
- [ ] MyBatis XML 无 `${}` 直接拼接用户输入（详见 database.md）
- [ ] 对外 Facade 接口有身份校验（不能仅靠调用方自律）
- [ ] 文件上传有类型白名单和大小限制校验
- [ ] 查询接口有数据权限隔离（不能查到其他用户的数据）

## 日志规范

```java
// ❌ 字符串拼接（无论是否打印都会执行格式化）
log.debug("user info: " + user.toString());

// ✅ 占位符（只有真正打印时才格式化）
log.debug("user info: {}", user);

// ❌ 打印敏感信息
log.info("用户登录，phone={}, password={}", phone, password);

// ✅ 脱敏处理
log.info("用户登录，userId={}", userId);

// ❌ Error 日志没有异常堆栈
log.error("操作失败，原因: {}", e.getMessage());

// ✅ 传入异常对象，保留堆栈
log.error("操作失败，userId={}", userId, e);

// ❌ 关键业务没有日志（扣库存、扣余额全程无日志）

// ✅ 关键节点有 info 日志
log.info("开始处理订单，orderId={}, userId={}", order.getId(), order.getUserId());
```

**日志审查点：**
- 是否用了字符串拼接而非 `{}` 占位符
- 是否打印了密码、手机号、身份证、银行卡等敏感字段
- error 日志是否传入了异常对象（保留堆栈）
- 关键业务节点是否有足够日志便于排查

## 资源释放

```java
// ❌ 手动关闭，异常时泄漏
InputStream is = new FileInputStream(file);
process(is);
is.close();  // 若 process() 抛异常，is 不会关闭

// ✅ try-with-resources（Java 7+）
try (InputStream is = new FileInputStream(file)) {
    process(is);
}
```

**审查点：**
- InputStream / OutputStream / Connection / Statement 是否用了 try-with-resources
- 数据库连接是否通过连接池管理，未手动 close
- 自定义锁是否在 finally 中释放（详见 concurrency.md）
