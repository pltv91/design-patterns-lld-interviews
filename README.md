# LLD 面试的设计模式：在 23 种 GoF 模式中，哪些真正会被问到？什么时候该用哪一个？如何在时间压力下练习？（附触发短语速查表）

在低层级设计（LLD）面试中，真正起作用的设计模式只有四种：**策略模式（Strategy）、观察者模式（Observer）、工厂模式（Factory）和状态模式（State）**。关于你总共需要学习多少种模式，不同来源给出了三种不同的答案（五种、十种或十二种），但每一个可靠的列表都将这四种置于核心地位。本指南将涵盖每种模式对应的触发短语、每种模式的最小可用代码、使用模式反而会带来负面影响的场景，以及 45 到 60 分钟的 LLD 面试是如何实际进行的，最后还提供了练习选项（包括结构化课程的费用）。

> **如果你想进行系统性的练习，而不是零散地阅读文章：** AlgoMonster 的 Pro 套餐中包含一门低层级设计课程，以及其核心的编程面试内容（Core Patterns、Company Question Banks、AI Coding Interviews）。没有月度套餐——只有年度和终身订阅选项，而且没有公开的退款政策，因此在付费前请先确认今日价格。👉 查看 AlgoMonster 当前的 Pro 套餐和价格

## AlgoMonster 套餐与价格速览

AlgoMonster 主要作为一个 coding-interview 模式平台而闻名（其决策流程图和代码模板内置在 Free 层级中），其 Pro 目录包含一门 LLD 课程。以下是官方定价页面上的全部三个层级：

| 套餐 | 包含内容 | 计费周期 | 最后查询价格 | 链接 |
| --- | --- | --- | --- | --- |
| **Free** | 决策流程图、部分入门课程；模板、公司特定的 OA 以及大部分课程保持锁定 | Free | $0 | [ 从免费计划开始](https://algo.monster?fpr=li69) |
| **Pro Yearly** | 所有 Pro 内容：Core Patterns、Company Question Banks、AI Coding Interviews、**Low-Level Design**、Foundation、LLM Fundamentals、Agentic Workflows，以及免费更新 | 每年 | 官方定价页显示为 $99，立享 50% 折扣；另一官方页面和第三方追踪器曾列出 $119 或更高 | [ 获取 Pro 年付计划](https://algo.monster/subscribe?fpr=li69) |
| **Pro Lifetime** | 相同的 Pro 内容，一次性付款，含免费更新 | 一次性 | 根据第三方细分数据（2026年3月）为 $459 | [ 获取 Pro 终身计划](https://algo.monster/subscribe?fpr=li69) |

购买前有三点值得了解：

- **价格随季节性促销波动。** AlgoMonster 自己的页面曾出现过不一致的情况：一篇平台对比文章列出的年度价格为 $119，而定价页面显示为 $99。第三方追踪器记录的年度价格在 $119 到 $299 之间。请将你看到的任何数字视为当天的价格。
- **没有月度套餐。** 全额访问意味着至少需要预付一年费用。
- **结算是最薄弱的环节。** 截至 2026 年 10 月中旬，条款页面没有关于退款、取消或续订的部分；定价页面仅显示“随时取消或升级”。论坛用户反映有意外续订的情况，一位用户表示取消订阅仅停止了下一个计费周期，而没有退还已扣除的费用。另一位用户通过发送邮件至 support@algo.monster 获得了退款，而第三位用户表示该地址从未回复。如果你选择 Pro Yearly，请在续订日期前设置日历提醒。

与外部合作伙伴开发的课程（例如 Quant SWE Interview Prep）是单独出售的，会员仅能获得 live bootcamps 的折扣。

👉 打开 AlgoMonster 的定价页面，查看今天的实际数据。

## 在 23 种设计模式中，你真正需要多少种？

Gang of Four 的书于 1994 年为 C++ 和 Smalltalk 编写，定义了 23 种模式，这些模式一度成为软件工程师的必读书目。这些模式中的大多数在今天已经不再重要。迭代器现在是语言原语，而不是模式；从重继承 OOP 转向组合和函数式编程也使得其他几种模式变得过时。Hello Interview 对面试官实际考核内容的估计是：“大概五种模式，而不是二十三种。”

其他来源统计的数字则更高。lldhub 声称，在 Amazon、Flipkart、Swiggy 和 Google，90% 的 LLD 问题都需要 10 种相同模式中的一种或多种。GrindEngineer 列出了 12 种，并称策略（Strategy）、观察者（Observer）、工厂（Factory）和状态（State）是其“四大金刚”，覆盖了 80% 的面试（该文章后来在处理同一组内容时提到了 90%）。这些数字无法完全调和。但它们的交集是稳定的，这也是你实际学习计划的基础：**深入学习这四种模式，并且能够熟练编写第二梯队的内容**，包括 Singleton、Decorator、Adapter、Command、Chain of Responsibility 和 Template Method。

一个地区性的说明会改变你的准备方式。在美国，大多数 LLD 面试并没有明确测试你是否能说出模式的名称；你将根据设计的质量来接受评估。在世界其他地方，特别是印度，面试官更有可能直接询问模式名称。同时为这两种情况做好准备：首先要设计出正确的机制，然后命名它，并用一句话来解释其合理性。

## LLD 面试中真正起作用的四种模式

### 1. Strategy：最常见的模式

当基于类型的条件判断堆砌成 pile of if/else 或 switch 语句时，Strategy 就是潜在的解决方案。它直接测试你是否理解多态（polymorphism）以及组合优于继承（composition over inheritance），这也是为什么它是 LLD 面试中最常被问到的单一模式。它出现在定价规则、分摊类型、限流算法、分配策略和通知渠道中。

最小可用版本如下：

python
class FareStrategy:
    def calculate(self, distance): pass

class PoolFare(FareStrategy):
    def calculate(self, distance): return distance * 5

class PremierFare(FareStrategy):
    def calculate(self, distance): return distance * 20

class Ride:
    def __init__(self, strategy: FareStrategy):
        self.strategy = strategy
    def fare(self, distance):
        return self.strategy.calculate(distance)


面试官最想听到的是一句话：“我在这里使用了策略模式，因为定价算法需要在不修改 ParkingLot 的情况下进行替换。”那一句单句同时展示了 OCP 意识、模式知识和系统思维能力。

### 2. Observer：当需求提到“notify”时

当某些变化发生时，需要通知多个组件：股票价格更新多个显示屏，或者下单后的订单需要触达库存（inventory）、通知（notifications）和分析（analytics）。上下文类保存了一个监听器列表并进行广播：

python
class EventManager:
    def __init__(self):
        self.listeners = {}
    def subscribe(self, event_type, listener):
        self.listeners.setdefault(event_type, []).append(listener)
    def notify(self, event_type, data):
        for listener in self.listeners.get(event_type, []):
            listener.update(data)


同样的想法在更大的尺度上也会出现。webhook 是一种跨系统的 observer，而在分布式系统中，它变成了 pub/sub。知道这一点可以让你获得额外的加分。

### 3. Factory：了解你实际在编写哪种模式

当需求提到“支持不同的通知类型”或“处理多种支付方式”时，就会用到 Factory。在实践中，你将编写一个 Simple Factory，而不是 Gang of Four 的 Factory Method：

java
public class NotificationFactory {
    public static Notification create(String type) {
        return switch (type) {
            case "EMAIL" -> new EmailNotification();
            case "SMS"   -> new SMSNotification();
            default      -> throw new IllegalArgumentException();
        };
    }
}


GoF 版本使用带有子类的抽象工厂类来重写工厂方法。这更复杂，并且在真实代码或面试中很少出现；当面试官说“使用工厂”时，上面的 Simple Factory 才是他们所期望的。要知道工厂是有争议的：一些工程师认为它们是过度设计的例子。如果你实现了它，要注意面试官是否皱眉。何时跳过它：当调用者知道确切类型且创建过程很简单时，直接使用构造函数。当对象类型依赖于运行时数据，或者创建涉及实际逻辑时，才使用 Factory。

### 4. State：当“状态从 X 变为 Y”时

自动售货机、电梯、ATM、红绿灯、订单生命周期。与其在每个方法中检查状态标志，不如将每个状态做成一个实现相同接口的类，而对象则委托给当前状态：

java
class ConfirmedState implements OrderState {
    public void next(Order order) { order.setState(new ShippedState()); }
    public void cancel(Order order) {
        throw new IllegalStateException("Confirmed orders cannot be cancelled");
    }
}


这种结构的好处在于，非法操作会被自然地拒绝，因为它们所属的状态根本不允许该操作，所以你不需要 if-guard。

## 第二梯队：熟练掌握，但不要以此为主导

**Singleton。** 默认答案是不。三个独立的来源对此达成了一致：Singleton 引入了全局状态，隐藏了依赖，并使测试和并发变得复杂。合理使用场景是 config manager、connection pool 或 logger，其中单一实例确实有意义。即便如此，显式传递一个实例通常也比使用全局访问点要好。如果面试官问“我应该在这里使用 Singleton 吗？”，通常的回答是否定的，除非需求明确要求全系统唯一实例。

**Decorator。** 当需求提到“可选功能”、“堆叠行为”或“为特定操作添加日志”时使用。Decorator 实现了与其包装对象相同的接口，因此可以进行分层：`new RetryingClient(new LoggingClient(new HttpClient()))`，每一层都可以独立测试。决策规则：当新行为依赖于运行时条件（例如，仅在调试模式下添加日志记录）时使用 Decorator；当差异是设计时固定的类型变化时使用普通子类。

**Adapter。** 当旧系统遇到新接口时使用。你的代码依赖于 `PaymentGateway.charge(amount, token)`；Adapter 将其映射到第三方 SDK 不同的方法名称和类型。更换供应商只涉及一个类。

**Command。** 当需求提到 undo、queue 或 log actions 时使用。将请求封装为一个对象，这使得编辑器 undo/redo 和 job queues 变得轻而易举。在更大的尺度上，job queue 就是 command 模式。

**Chain of Responsibility。** 中间件管道（auth → rate limit → logging）和审批链（manager → director → VP）。在面试中解释它的方法：每个检查都是独立的，任何一个检查的拒绝都会导致链条短路，你可以在不改变支付处理逻辑的情况下添加、删除或重新排序检查。

**Template Method。** 在基类中定义算法骨架，并将特定步骤延迟到子类实现。面试中高频率的问题是如何区分它和 Strategy。Strategy 使用组合：可变算法是一个注入到上下文中的独立对象。Template Method 使用继承：可变步骤是基类中的抽象方法。Strategy 在运行时更灵活且更易于测试，因为你可以 mock 掉 strategy。Template Method 更简单，但通过继承将变体与基类耦合在一起。

**Builder。** 很少用到。它适用于具有许多可选字段的 API 客户端和复杂配置。大多数面试领域对象有两个到四个必填字段，使用普通构造函数读取效果更好。

**Facade。** 你可能已经在使用它了。在 LLD 面试中编写的编排类（例如 Tic Tac Toe 中的 Game 类）本身就是 facade，几乎没有人会这么命名它。该名称在你包装现有的混乱代码时最有用，而不是从头开始设计干净代码时。

## 触发短语速查表

| 需求提到... | 使用该模式 | 典型问题 |
| --- | --- | --- |
| “针对……的不同算法” | Strategy | Parking Lot, Payment System |
| “在……时通知” | Observer | Stock Ticker, Notification System |
| “创建不同类型的……” | Factory | Vehicle types, Document types |
| “状态从 X 变为 Y” | State | Vending Machine, Order System |
| “……的单例” | Singleton | Config Manager, DB Pool |
| “在……之上添加功能” | Decorator | Coffee Shop, Stream Processing |
| “包含许多选项的复杂对象” | Builder | Query Builder, Meal Builder |
| “旧系统遇到新接口” | Adapter | Payment Gateway Integration |
| “Undo, queue, or log actions” | Command | Text Editor, Task Queue |
| “遍历集合” | Iterator | Playlist, Feed Pagination |
| “相同的步骤，不同的细节” | Template Method | Data Pipeline, Game Loop |
| “通过多重检查” | Chain of Responsibility | Middleware, Approval Workflow |

迭代器值得注意，因为大多数语言已经内置了它们（Python 的 `__iter__`，Java 的 `Iterator`）。你很少会在面试中从头实现一个迭代器，但了解其概念至关重要。

## 模式在哪些地方会给你带来负面影响

最常见的失败模式就是强行使用它们。只有当问题本身需要某种模式时才使用它；强行套用一种模式标志着过度设计，而敏锐的面试官能一眼看出来。模式源于良好的设计决策，而不是驱动决策。

每当你引入一种模式时，说出它所带来的改变。如果“当类型不同时使用策略模式”只是增加了类的数量而没有带来任何改变，那就不应该添加。这一纪律是区分优秀答案和优秀答案之间的区别。

在出现共享状态的地方提及线程安全（thread safety）。经典案例：两个入口同时分配同一个停车位。提到锁机制或原子操作表明你知道现实世界中的代码不止是类图。

## 45–60 分钟的 LLD 面试是如何实际进行的

标准的流程是：大约 15 分钟澄清需求（核心功能、规模、API 与类图），大约 15 分钟草拟包含属性、公共方法、has-a/is-a 关系和扩展性接口的类图，15–20 分钟实现关键类（从主 orchestrator 开始、核心业务逻辑、边界情况），最后大约 5 分钟讨论改进。LLD 本身与 HLD 的区别在于范围：HLD 涵盖系统组件和数据流并以架构图结束，而 LLD 涵盖单个服务或模块中的类、接口和方法，并根据 OOP、模式和可扩展性进行评估。

一些常见问题有特定的细节，这些细节决定了成败：

- **Parking Lot。** 在 Vehicle 抽象上使用 `getRequiredSpotType`，扫描楼层寻找可用车位，当没有车位时抛出 `ParkingFullException`，并在 map 中跟踪活跃的 ParkingTicket。
- **LRU Cache。** 在恒定时间内实现 get 和 put，当达到容量时驱逐最近最少使用的条目。
- **Notification Service。** 具有状态和重试计数的 Notification 实体，一个使用 `computeIfAbsent` 实现基于客户端 token bucket 的 RateLimiter，以及在耗尽后移动到 FAILED 状态的 RetryPolicy。
- **Payment System。** 幂等键是细节。首先查找 IdempotencyStore；如果该键的交易已经存在，则返回它，而不是创建重复交易。退款要求交易状态为 COMPLETED 并通过 REFUND_PENDING 状态。

## 如何练习：免费路径和一个结构化选项

最便宜的测试是完全免费的。选三个 LLD 问题并在冷启动状态下尝试解决。如果你不能在十分钟内识别出需求描述中的模式，那么结构化课程将会很有用。如果你能做到，那就按需练习 Parking Lot、LRU Cache、Notification Service 和 Payment System，直到你可以即兴绘制类图为止。

为了系统性地进行训练，AlgoMonster 是一个受认可的选择：其决策流程图将问题陈述与算法联系起来，其代码模板和 Speedrun 博士生练习专注于识别正确的方法，而不是死记硬背一次性的解决方案。Pro 目录包含一门 Low-Level Design 课程，以及 Core Patterns、Company Question Banks、AI Coding Interviews、Foundation、LLM Fundamentals 和 Agentic Workflows。关于它的 Reddit 讨论倾向于赞扬模板和流程图，特别是针对递归、BFS、DFS 和记忆化（memoization）等主题。👍 浏览 AlgoMonster 的 Pro 内容和当前价格。

切合实际的一点是：它的优势在于 coding-interview 模式，LLD 材料是该更大目录的一部分，而不是一个独立的完整课程。Free 计划让你可以在承诺一年会员资格之前，检查文本加模板的风格是否适合你；流程图是免费的，而模板和公司特定的 OA 则是锁定的。

## 常见问题

**对于 LLD 面试，我应该学习多少种设计模式？** 深入学习四种（Strategy、Observer、Factory、State），熟悉第二梯队的六到七种。关于总确切数量的估计存在分歧，从五种到十二种不等，而 1994 年 GoF 目录中的大部分内容已经不再被考核。

**面试官会要求我说出模式的名称吗？** 在美国，通常不会：你是根据设计质量来评估的。在印度，经常会。无论哪种方式，你可以准备的最好的一句陈述是：“我在这里使用了 Strategy，因为算法需要在不修改使用它的类的情况下进行替换。”

**当只有两种类型时，Factory 是否显得有些大材小用？** 通常是的。对于调用者知道确切类型且创建过程简单的简单对象，直接使用构造函数。只有当类型依赖于运行时数据或创建涉及实际逻辑时，才引入 Factory。

## 按读者情况给出的最终建议

如果面试在接下来的一周内，请花时间在这四种核心模式以及这四个常见问题上（Parking Lot、LRU Cache、Notification Service、Payment System）。如果面试在印度公司进行，还要记住每个模式的名称以及一句话合理性陈述。如果你有更多时间，并希望以模板和流程图驱动的练习形式进行结构化训练，那么 AlgoMonster Pro 的目录中包含一门 LLD 课程以及其 coding-pattern 内容。

两个购买前的最后检查：确认当天的价格，因为该网站自己的页面曾显示过不同的数字，且价格随促销而变化；并决定如何处理仅限年度的计费。没有公开的退款政策，因此要么选择 Pro Lifetime，要么在续订日期前设置提醒。👉 查看 AlgoMonster 的当前价格和套餐。
