1、需求
  1.1 根据 userId 按weight路由
  1.2 指定 userId,直接路由
2、方案
  参考 SpringCloudGateway 之 WeightRoutePredicateFactory,实现 UserIdWeightRoutePredicateFactory 和 UserIdWeightCaculatorFilter







知识点总结：
1、ApplicationEvent
  Spring 的 事件机制
2、SpringWenFlux 的 WebFilter 和 GlobalFilter 的区别
   WebFilter 在 RoutePredicate 之前执行
   GlobalFilter 在 Route 执行转发前、后执行