# 框架与工具速查

## Fiber（HTTP 框架）

### 核心 API

| API                       | 作用                          |
| ------------------------- | --------------------------- |
| `fiber.New(config)`       | 创建应用实例                      |
| `fiber.Config{...}`       | 应用配置（AppName、JSONEncoder 等） |
| `c.Get("X-Header")`       | 从请求头取值，不存在返回空字符串            |
| `c.Path()`                | 获取请求路径                      |
| `c.IP()`                  | 获取客户端 IP                    |
| `c.Context()`             | 获取底层 context                |
| `c.Next()`                | 放行到下一个中间件/路由                |
| `c.Locals(key)`           | 从请求上下文中取值（之前中间件存的）          |
| `fiber.Locals[T](c, key)` | 泛型写法，取值并转为 T 类型             |

### 路由组

```go
app := fiber.New()
api := app.Group("/api/")  // 所有路由自动带 /api/ 前缀
```

`*fiber.App` = 整个应用，`fiber.Router` = 路由组（子集）。

### 中间件

中间件的本质：**符合 `func(c fiber.Ctx) error` 签名的函数 + 用 `Use()` 注册**。

跟文件名、目录名、包名无关。

```go
api.Use(func(c fiber.Ctx) error {
    // 做一些校验...
    return c.Next()  // 放行
})
```

多个 `Use()` 按注册顺序依次执行，每个调用 `c.Next()` 才走到下一个。

请求链路示例：

```
请求进来 → 中间件1（认证）→ 中间件2（提取信息）→ 中间件3（权限校验）→ 业务路由
```

## fx（依赖注入框架）

fx 和 Fiber 是两个完全独立的库，各管各的事。

|      | fx               | Fiber                         |
| ---- | ---------------- | ----------------------------- |
| 谁做的  | Uber             | Fiber 团队                      |
| 解决什么 | 对象的创建、依赖注入、组装    | HTTP 路由、中间件、请求响应              |
| 类比   | Spring IoC（装配车间） | Spring MVC / Express.js（跑在路上） |

### 核心概念

| API                | 作用           | 执行时机         |
| ------------------ | ------------ | ------------ |
| `fx.Provide(fn)`   | 注册"怎么创建某个类型" | 懒执行，有人需要时才调用 |
| `fx.Invoke(fn)`    | 注册"启动时要执行什么" | 立即执行，触发依赖创建  |
| `fx.Supply(value)` | 直接提供一个现成的值   | —            |

### 函数签名 = 依赖声明

fx 通过反射读函数签名来推断依赖关系：

```go
// Provide：告诉 fx "我能提供 *fiber.App 和 fiber.Router"
//          参数是依赖（需要配置），返回值是提供的类型
fx.Provide(func(cfg *config.BasicConfiguration) (*fiber.App, fiber.Router) {
    app := fiber.New()
    return app, app.Group("/api/")
})

// Invoke：告诉 fx "启动时执行这个"
//         参数里需要什么类型，fx 自动从 Provide 里找并注入
fx.Invoke(func(app *fiber.App, api fiber.Router, log *zap.Logger) {
    api.Use(...)  // 用注入进来的 api 注册中间件
})
```

### 生命周期钩子

```go
func NewTemporalClient(lc fx.Lifecycle, cfg *Config) (client.Client, error) {
    c, _ := client.Dial(...)
    lc.Append(fx.Hook{
        OnStop: func(ctx context.Context) error {
            c.Close()  // 应用关闭时自动清理
            return nil
        },
    })
    return c, nil
}
```

`fx.Lifecycle` 由 fx 自动提供，用于注册启动/停止时的回调。

### 项目分层示例

| 文件                  | fx 角色        | 职责                           |
| ------------------- | ------------ | ---------------------------- |
| `infrastructure.go` | `fx.Provide` | 创建基础设施工具（DB、Redis、Fiber App） |
| `domain.go`         | `fx.Provide` | 创建领域服务                       |
| `ohs.go`            | `fx.Provide` | 创建控制器、中间件                    |
| `routers.go`        | `fx.Invoke`  | 使用上述东西，注册路由和中间件              |

Provide = 造东西，Invoke = 用东西。分开文件只是为了人看得清楚，fx 看的是类型匹配。
