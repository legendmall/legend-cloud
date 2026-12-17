# RabbitMQ 队列清单

> 本文整理 `legend-cloud` 后端使用的 RabbitMQ 交换机、队列、路由键及消费者，供部署、排查和二次开发参考。
> 名称均摘自代码中的常量接口（`AmqpConst` / `PayAmqpConst` / `RabbitConstants` / `ProductConst`），属于编译期常量，与实际运行值一致。
> 消费端绑定关系摘自各 `*Listener` 类的 `@RabbitListener` 注解。个别常量只在生产者侧出现、未找到对应 `@RabbitListener` 的，已在表中标注，具体以实际代码为准。

## 1. 连接配置

连接参数不在代码里，而在 Nacos 配置中心的 `application-dev.yml`（`db/legend_cloud_nacos.sql` 中 `DEFAULT_GROUP` 的种子数据）。各微服务通过 `bootstrap.yml` 加载，不单独配置 RabbitMQ。关键项：

| 配置项 | 说明 |
| --- | --- |
| `spring.rabbitmq.host` / `port` | 种子里写的是内网地址与 `5672`，部署时按实际环境改 |
| `spring.rabbitmq.virtual-host` | `${VIRTUAL_HOST:/legend-cloud}`，默认 vhost `legend-cloud` |
| `spring.rabbitmq.username` / `password` | 环境变量注入，种子里是默认值，**上线必须修改** |
| `spring.rabbitmq.listener.simple.acknowledge-mode` | `manual`（手动确认，消费端必须显式 ack/nack，见第 5 节） |
| `spring.rabbitmq.listener.simple.prefetch` | `1`，每个消费者一次只取 1 条 |
| `spring.rabbitmq.listener.simple.retry.*` | 开启重试，`max-attempts=3`，初始间隔 2s、上限 20s、乘子 2 |
| `spring.rabbitmq.listener.simple.default-requeue-rejected` | `false`，重试耗尽的消息不自动回队列，需要代码自行处理（入死信/落库），否则消息丢失 |

> 注：`spring.rabbitmq.template.retry.enabled` 为 `false`（生产者端不重试），消费者端 `retry.enabled` 为 `true`。两者不冲突，别改反。

## 2. 公共约定

- 公共模块 `common/legendshop-common-rabbitmq` 提供统一发送工具 `AmqpSendMsgUtil` 和配置 `RabbitMqConfig`。
- `RabbitMqConfig` 注册 `Jackson2JsonMessageConverter`，消息体走 JSON 序列化（注释说明是为兼容 Spring AMQP 反序列化漏洞）。因此生产者发对象、消费者收 DTO/基本类型，不要用 Java 原生序列化。
- `AmqpSendMsgUtil.convertAndSend(...)` 有两个重载：普通发送，和带 `delayTime + ChronoUnit` 的延迟发送。延迟发送通过消息头 `x-delay`（毫秒）实现，依赖 **rabbitmq_delayed_message_exchange 插件**。延迟上限 `0xffffffff` 毫秒，超出会抛异常。
- 同一工具支持 `afterCommit` 参数：传 `true` 时注册事务同步，本地事务提交后再发消息，避免"库还没提交、消息先到"导致消费端读不到数据。调用方必须确保在事务上下文内使用。
- 延迟交换机统一声明为 `x-delayed-type=direct`、`delayed=true`。因此延迟队列的路由是 direct 精确匹配，一个路由键对应一个队列。
- 死信相关常量：`x-dead-letter-exchange`、`x-dead-letter-routing-key`（定义在 `AmqpConst`）。是否有队列实际挂了死信交换机，以实际代码为准——配置里 `default-requeue-rejected=false`，重试失败的消息需要消费端自行 ack 或转死信，不要假设框架会兜底。

## 3. 交换机清单

| 交换机 | 定义位置 | 用途 |
| --- | --- | --- |
| `legendshop.message.exchange` | common `AmqpConst` | 站内消息推送 |
| `legendshop.system.log.exchange` | common `AmqpConst` | 系统日志、登录历史 |
| `legendshop.operator.log.exchange` | common `AmqpConst` | 操作日志 |
| `legendshop.system.export.excel.exchange` | common `AmqpConst` | Excel 导出任务状态更新（**常量值前面有一个空格**，见第 8 节） |
| `legendshop.logistic.exchange` | common `AmqpConst` | 物流订阅（发货 / 退货） |
| `legendshop.order.exchange` | common `AmqpConst` | 下单后续动作（历史、扣库存、快照） |
| `legendshop.delay.exchange` | common `AmqpConst` | 所有延迟消息的统一入口（延迟插件交换机） |
| `legendshop.pay.exchange` | common `PayAmqpConst` | 支付异常、提现、购买数更新 |
| `legendshop.user.wallet.exchange` | order-service `RabbitConstants` | 用户钱包入账 |
| `legendshop.data.exchange` | basic-api `data.AmqpConst` | 数据统计（搜索/订单/浏览/店铺） |
| `legendshop.coupon.data.exchange` | basic-api `data.AmqpConst` | 优惠券浏览统计 |
| `legendshop.shop.click.exchange` | basic-api `shop.AmqpConst` | 广告点击统计 |
| `legendshop.shop.put.exchange` | basic-api `shop.AmqpConst` | 广告投放统计 |
| `legendshop.index.exchange` | product-api `search.AmqpConst` | 搜索索引重建 / 增删 |
| `legendshop.product.exchange` | product-api `ProductConst` | 预售到期下架 |

## 4. 队列清单

### 4.1 通用 / 日志 / 导出（common）

| 队列 | 路由键 | 交换机 | 消费者 | 用途 |
| --- | --- | --- | --- | --- |
| `legendshop.message.push.queue` | `message.send` | message.exchange | 待确认（生产者见 `MessageProducerServiceImpl` / `AmqpTestController`） | 站内消息推送 |
| `legendshop.message.log.queue` | `system.log.save` | system.log.exchange | 待确认 | 系统日志落库 |
| `legendshop.message.log.login.queue` | `login.log.save` | system.log.exchange | `LoginHistoryListener`（user-service） | 登录历史落库 |
| `legendshop.operator.log.queue` | `operator.log.save` | operator.log.exchange | 待确认 | 操作日志落库 |
| `legendshop.system.export.excel.update.queue` | `legendshop.system.export.excel.update` | export.excel.exchange | `ExportExcelTaskListener` | 导出任务状态更新 |

> `SystemLogListener`（common-log 模块）本身不是 MQ 消费者：它监听进程内 `SystemLogEvent`（`@EventListener`），再把日志分别投递到 `system.log.save` 和 `login.log.save` 两个路由键。

### 4.2 数据统计（basic-service，`com.legendshop.data.mq`）

交换机统一为 `legendshop.data.exchange`，除优惠券外；消费者均在 basic-service 的 `data/mq` 包下。

| 队列 | 路由键 | 交换机 | 消费者 | 用途 |
| --- | --- | --- | --- | --- |
| `legendshop.data.search.queue` | `legendshop.data.search.log` | data.exchange | `SearchDataListener` | 搜索历史 |
| `legendshop.data.order.queue` | `legendshop.data.order.log` | data.exchange | `UserOrderDataListener` | 用户下单/成交统计 |
| `legendshop.data.product.view.queue` | `legendshop.data.product.view.log` | data.exchange | `ProductViewListener.viewListener` | 商品浏览 |
| `legendshop.data.product.view.cart.queue` | `legendshop.data.product.view.cart.log` | data.exchange | `ProductViewListener.cartListener` | 加入购物车 |
| `legendshop.data.shop.view.queue` | `legendshop.data.shop.view.log` | data.exchange | `ShopViewListener` | 店铺访问 |
| `legendshop.data.activity.view.queue` | `legendshop.data.activity.view.log` | data.exchange | `ActivityViewListener` | 活动浏览 |
| `legendshop.data.activity.coupon.view.queue` | `legendshop.data.activity.coupon.view.log` | coupon.data.exchange | `CouponViewListener` | 优惠券活动浏览 |

### 4.3 广告统计（basic-service，`com.legendshop.shop.mq`）

| 队列 | 路由键 | 交换机 | 消费者 | 用途 |
| --- | --- | --- | --- | --- |
| `legendshop.shop.advertise.click.queue` | `legendshop.shop.advertise.put.log` | shop.click.exchange | `AdvertiseListener.viewClickListener` | 广告点击统计 |
| `legendshop.shop.advertise.put.queue` | `legendshop.shop.advertise.put.log` | shop.put.exchange | `AdvertiseListener.viewPutListener` | 广告投放统计 |
| `legendshop.shop.advertise.end.queue` | `legendshop.shop.advertise.end.log` | delay.exchange | `AdvertiseListener.viewAdvertiseListener` | 广告到期结束（延迟） |
| `legendshop.shop.advertise.start.queue` | `legendshop.shop.advertise.start.log` | delay.exchange | `AdvertiseListener.viewAdvertiseStartListener` | 广告到点开始（延迟） |

> 点击和投放两个队列的路由键常量值相同，但挂在两个不同交换机上，靠交换机隔离。新增类似队列时别照抄这个写法，容易踩坑（见第 8 节）。

### 4.4 搜索索引（product-service，`com.legendshop.search.mq`）

交换机统一为 `legendshop.index.exchange`。

| 队列 | 路由键 | 消费者 | 用途 |
| --- | --- | --- | --- |
| `legendshop.index.create.queue` | `index.create` | `IndexRabbitListener.consumeCreateIndex` | 建商品索引 |
| `legendshop.index.delete.queue` | `index.delete` | `IndexRabbitListener.consumeDeleteIndex` | 删商品索引 |
| `legendshop.index.delete.by.category.queue` | `index.delete.by.category` | `IndexRabbitListener.consumeDeleteCategoryIndex` | 按分类删索引 |
| `legendshop.index.create.by.shop.queue` | `shop.index.create` | `IndexRabbitListener.consumeCreateShopIndex` | 按店铺建索引 |
| `rebuild_es_index_queue` | `rebuild_es_index_routing_key` | `IndexRabbitListener.rebuildIndex` | 全量重建 ES 索引 |

### 4.5 订单 / 支付 / 钱包（order-service）

| 队列 | 路由键 | 交换机 | 消费者 | 用途 |
| --- | --- | --- | --- | --- |
| `legendshop.pay.exception.history.queue` | `pay.exception.history` | pay.exchange | `PayExceptionRabbitListener` | 支付异常留痕 |
| `legendshop.delay.user.withdraw.queue` | `user.withdraw` | pay.exchange | `UserWithdrawRabbitListener` | 用户提现处理 |
| `legendshop.user.wallet.centre.queue` | `user.wallet.centre` | user.wallet.exchange | `WalletListener` | 用户钱包入账 |
| `legendshop.order.save.history.queue` | `order.save.history` | order.exchange | 待确认 | 下单存历史 |
| `legendshop.order.deduction.stock.queue` | `order.deduction.stock` | order.exchange | 待确认 | 下单扣库存 |
| `legendshop.order.save.product.snapshot.queue` | `order.save.product.snapshot` | order.exchange | 待确认 | 下单存商品快照 |
| `legendshop.delay.updateBuys.queue` | `delay.updateBuys` | 待确认 | 待确认 | 支付成功更新购买数 |
| `legendshop.delay.distribution.withdraw.queue` | `distribution.withdraw` | pay.exchange | 待确认 | 分销提现 |
| `legendshop.logistic.subscribe.queue` | `logistic.subscribe` | logistic.exchange | 待确认 | 物流订阅推送 |
| `legendshop.refund.logistic.subscribe.queue` | `refund.logistic.subscribe` | logistic.exchange | 待确认 | 退货物流订阅 |

> 上表"待确认"的项：常量与生产者已定义/存在，但在本次扫描的 `*Listener` 类中未找到对应 `@RabbitListener`（可能由其他模块或动态消费者处理）。接入或排障前请先全仓搜索该常量，以实际代码为准。

### 4.6 延迟队列（统一走 `legendshop.delay.exchange`）

延迟队列按下单、售后、优惠券、预售等场景拆分，路由键为 direct 精确匹配。生产者通过 `AmqpSendMsgUtil.convertAndSend(exchange, routingKey, msg, delayTime, unit)` 设置 `x-delay`。

| 队列 | 路由键 | 消费者 | 用途 |
| --- | --- | --- | --- |
| `legendshop.delay.productAppointOnline.queue` | `delay.productAppointOnline` | `ProductRabbitListener` | 商品预约上架 |
| `legendshop.delay.OrderOfConfirmationReceiving.queue` | `delay.confirmationOfReceiving` | 待确认 | 订单自动确认收货 |
| `legendshop.delay.RefundConfirmDelivery.queue` | `delay.RefundConfirmDelivery` | 待确认 | 退货订单自动确认收货 |
| `legendshop.delay.OrderOfAgreeRefund.queue` | `delay.agreeRefund` | 待确认 | 订单自动同意售后 |
| `legendshop.delay.OrderofTreatComment.queue` | `delay.treatcomment` | 待确认 | 待评价转订单完成 |
| `legendshop.delay.admin.OrderOfAgreeRefund.queue` | `delay.admin.agreeRefund` | 待确认 | 平台自动同意售后 |
| `legendshop.delay.OrderOfCancelRefund.queue` | `delay.cancelRefund` | 待确认 | 订单自动取消售后 |
| `legendshop.delay.cancel.unPay.order.queue` | `delay.cancel.unPay.order` | 待确认 | 超时未支付自动取消 |
| `legendshop.delay.cancel.unPay.order.before.queue` | `delay.cancel.unPay.order.before` | 待确认 | 未支付取消前置提醒 |
| `legendshop.delay.cancel.unpaid.pre.sell.order.queue` | `delay.cancel.unpaid.pre.sell.order` | `PreSellOrderRabbitListener.unpaidBalancePreSellOrder` | 预售尾款未支付取消 |
| `legendshop.delay.pre.sell.order.final.payment.notice.queue` | `delay.pre.sell.order.final.payment.notice` | `PreSellOrderRabbitListener.preSellOrderFinalPaymentNotice` | 预售尾款支付提醒 |
| `legendshop.product.pre.sell.finish.queue` | `product.pre.sell.finish` | `ProductRabbitListener` | 预售到期下架（走 `legendshop.product.exchange`） |
| `legendshop.delay.coupon.delete.queue` | `delay.coupon.delete` | `CouponRabbitListener.cancelRefundDelay` | 超时删除无效优惠券商品 |
| `legendshop.delay.coupon.delete.platform.queue` | `delay.coupon.delete.platform` | `CouponRabbitListener.cancelRefundDelayPlatform` | 超时删除平台优惠券 |
| `legendshop.delay.coupon.online.queue` | `delay.coupon.online` | `CouponRabbitListener.couponDelayOnLine` | 优惠券到点生效 |
| `legendshop.delay.coupon.offline.queue` | `delay.offline.online` | `CouponRabbitListener.couponDelayOffLine` | 优惠券到点失效 |
| `legendshop.delay.usercoupon.online.queue` | `delay.usercoupon.online` | `CouponRabbitListener.userCouponValid` | 用户优惠券到点生效 |
| `legendshop.delay.usercoupon.offline.queue` | `delay.usercoupon.offline` | `CouponRabbitListener.userCouponInvalid` | 用户优惠券到点失效 |

> 延迟队列是否真正按预期触发，取决于 rabbitmq_delayed_message_exchange 插件是否安装。部署时若发现延迟消息立即被消费，先查插件。

## 5. 消费者编码约定

1. **手动 ack**：`acknowledge-mode=manual`。消费成功后必须 `channel.basicAck(...)`；失败按策略 `basicNack(..., false)` 或转死信。不 ack 会导致消息一直 unacked（prefetch=1，等于该消费者被卡死）。
2. **重试**：消费者端开启重试（3 次，间隔 2s→20s）。重试期间不要重复写业务副作用；幂等要靠业务键去重，不要指望 MQ。
3. **重试耗尽**：`default-requeue-rejected=false`，不会自动回队列。要么在代码里转死信队列，要么落一张失败表，否则消息静默丢失。
4. **事务后发送**：涉及"先写库再发消息"的场景，用 `AmqpSendMsgUtil.convertAndSend(..., true)`，否则可能消费端读不到刚写的数据。
5. **幂等**：延迟队列（自动收货、自动取消、自动退款等）可能被重复投递，处理前先查业务状态，状态不符直接 ack 丢弃。

## 6. 本地联调 / 验证步骤

1. 启动 RabbitMQ，安装 `rabbitmq_delayed_message_exchange` 插件并启用（延迟队列依赖）。
2. 按第 1 节在 Nacos 的 `application-dev.yml` 配好连接（host / vhost / 账号），`VIRTUAL_HOST` 与 RabbitMQ 上建的 vhost 保持一致。
3. 启动微服务；队列和交换机由 `@QueueBinding` 在消费者启动时自动声明，无需手工建（前提是有消费者实例跑起来）。
4. 只发不消费的场景（如验证生产者），可在RabbitMQ管理后台手工建交换机/队列并按第 3、4 节绑定路由键。
5. 用 `AmqpTestController`（common-rabbitmq 模块的测试入口）向 `legendshop.message.exchange` 发一条测试消息，确认端到端连通。
6. 排障顺序：连接是否通 → vhost/账号对不对 → 交换机/队列是否声明 → 路由键是否一致 → 消费者是否 ack → 是否进了死信。

## 7. 新增一个业务队列的步骤

1. 在对应模块的常量接口里新增 `QUEUE` / `ROUTING_KEY`（交换机可复用已有的，或新增 `EXCHANGE`）。命名沿用 `legendshop.<域>.<用途>.queue` / `exchange` 小写点分风格。
2. 生产者用 `AmqpSendMsgUtil.convertAndSend(exchange, routingKey, msg[, delay, unit][, afterCommit])` 发送；延迟场景走 delay 交换机并设 `x-delay`。
3. 消费者写一个 `@Component`，方法上加 `@RabbitListener(bindings = @QueueBinding(value = @Queue(...), exchange = @Exchange(...), key = ...))`，按第 5 节处理 ack、幂等、失败。
4. 本地起服务验证队列被正确声明、消息能被消费。
5. 把新增的队列补进本文对应小节。

## 8. 已知需要注意的点

1. **Excel 导出交换机常量值前有空格**：`SYSTEM_EXPORT_EXCEL_EXCHANGE = " legendshop.system.export.excel.exchange"`（开头一个空格）。生产与消费用的是同一个常量所以能对上，但手工在后台建交换机时按字面量会带前导空格，容易对不上。以实际代码为准。
2. **广告点击/投放路由键同名**：两个不同交换机用了相同路由键常量值（见 4.3）。新增队列不要模仿。
3. **部分常量拼法不统一**：如 `legendshop.delay.OrderofTreatComment.queue`（`Orderof`）、`delay.offline.online`（离线却叫 online）等，均为历史命名，改动需同时改生产与消费两端并灰度。以实际代码为准。
4. **凭据不要写进仓库**：种子 SQL 与新配置里的 RabbitMQ 账号密码必须走环境变量，禁止明文提交。
5. **本文"待确认"项**：表示本次未在消费者代码中定位到 `@RabbitListener`，不代表没有消费者。排查相应业务时请全仓搜索队列常量名，以实际代码为准。

---

> 本文件由项目维护团队维护，如有错漏欢迎提 Issue 指正。
