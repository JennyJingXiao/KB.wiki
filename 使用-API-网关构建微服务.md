blog 地址
http://blog.daocloud.io/microservices-2/

## 不使用API网关存在的问题
1. 需求与API粒度不匹配  
2. 协议不友好，thrift、grpc、dubbo 等协议
3. 服务重构难
## 使用 API网关 构建微服务
1. Facade 的模型
2. 构建在 支持异步、非阻塞IO 基础上，netty
3. 响应式编程
4. 简单路由+适配不同的客户端（adapter）
5. 负载均衡+监控+计费+协议转换+访问控制

**优点**：  
**缺点**：保证高可用；成为开发瓶颈  







## 当前科技云 API 网关待完善的地方：
1. 支持异步、I/O 非阻塞
采用 **响应式编程** 优于 NIO  
2.