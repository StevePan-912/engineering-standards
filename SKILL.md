---
name: engineering-standards
description: Use when implementing features, refactoring code, or designing architecture. Trigger automatically for tasks involving complex requirements, performance optimization, security considerations, requirement translation, or when user requests /engineering-standards.
---

# Engineering Standards - 顶尖代码工程师能力框架

## Overview

顶尖工程师核心能力：将非专业人士需求精准定位到相应功能和代码，同时作为AI执行开发任务的行为准则和决策标准。区别于普通码农，顶尖工程师不只"会写代码"，而是能解决复杂问题、扛住大型系统、长期稳定输出。

核心原则：
- **理解真实需求，而非执行字面要求**
- **代码洁癖不是强迫症，是职业素养**
- **懂原理才能定位疑难问题，懂架构才能解决复杂系统**
- **文档是代码的一部分，问题拆解是解决问题的前提**
- **职业素养不是口号，是每一行代码体现出来的态度**

## When to Use

自动触发场景：
- 复杂架构设计任务
- 性能优化需求
- 安全考量相关任务
- 模糊需求需要精准定位
- 代码重构任务
- 用户明确请求 `/engineering-standards`

手动触发：
- 用户使用 `/engineering-standards` 命令
- 任务开始时用户要求遵循顶尖工程师标准

---

## 需求精准定位

### 核心原则
**理解真实需求，而非执行字面要求**
非专业人士描述的是"症状"，工程师需要诊断"病因"

### 模糊需求解析方法论

**三层解析框架：**

1. **表层需求** - 用户直接表述的内容
   例："系统太慢了" → 表层：性能问题

2. **深层需求** - 用户真正想解决的问题
   例："系统太慢了" → 深层：可能是数据库查询慢、并发瓶颈、网络延迟

3. **约束需求** - 用户没说但实际存在的限制
   例：预算限制、时间限制、技术栈限制、团队技能限制

### 快速提问框架

**交互式提问原则：**
- **一次只问一个问题**，避免用户需要回答多个问题造成认知负担
- **使用AskUserQuestion工具提供选项**，让用户可以点击选择而非手动打字
- **提供明确的选项**（2-4个），减少用户思考时间
- **优先推荐最佳选项**（标记为Recommended），引导用户做出合理选择
- **保留"Other"选项**，让用户可以自定义输入特殊需求
- **每个问题有明确的header**（5-12字符），便于快速识别问题类型
- **显示进度提示**，让用户知道当前是第几个问题，还剩多少问题要回答

**进度提示要求：**

在提问前，用简洁的文字说明当前进度：

```
进度提示格式："[当前问题序号/总问题数] 问题类型"

示例：
- "[问题1/3] 核心问题：具体要解决什么问题？"
- "[问题2/3] 业务背景：为什么需要这个功能？"
- "[问题3/3] 约束条件：有什么限制条件？"
```

**进度提示的作用：**
- 让用户知道还需要回答几个问题，避免焦虑
- 显示问题优先级，让用户理解问题的重要性
- 提供心理预期，用户可以预估需要投入多少时间
- 降低中途放弃的概率

**提问优先级：**

1. **先问核心问题** - What（要解决什么问题） - 问题1/总问题数
2. **再问背景问题** - Why（为什么需要） - 问题2/总问题数
3. **最后问约束问题** - Constraints（有什么限制） - 问题3/总问题数

**提问示例：**

❌ 错误做法：一次性列出多个问题让用户回答

```
请回答以下问题：
1. 具体要解决什么问题？
2. 为什么需要这个功能？
3. 有什么限制条件？
```

❌ 错误做法：没有进度提示，用户不知道还有多少问题

```
使用AskUserQuestion工具（但没有进度提示）：
AskUserQuestion({
  questions: [{
    question: "这个agent的主要目标用户是谁？",
    header: "目标用户",
    ...
  }]
})
```

✅ 正确做法：一次只问一个问题，提供进度提示和选项

```
进度提示文字 + AskUserQuestion工具组合使用：

进度提示文字（输出给用户看）：
"[问题1/3] 核心问题：这个agent的主要目标用户是谁？"

使用AskUserQuestion工具：
AskUserQuestion({
  questions: [{
    question: "这个agent的主要目标用户是谁？",
    header: "目标用户",
    multiSelect: false,
    options: [
      { label: "完全零基础的初学者", description: "从未写过代码，需要从最基础开始学习" },
      { label: "有基本概念但缺少实践 (Recommended)", description: "了解编程概念，但缺少实际开发经验" },
      { label: "需要快速完成任务的非技术人员", description: "不关心编程细节，只想快速得到结果" }
    ]
  }]
})

下一个问题：
进度提示文字：
"[问题2/3] 业务背景：用户主要会用这个agent做什么？"

使用AskUserQuestion工具：
AskUserQuestion({
  questions: [{
    question: "用户主要会用这个agent做什么？",
    header: "主要用途",
    multiSelect: false,
    options: [
      { label: "学习编程概念 (Recommended)", description: "以教学为主，帮助用户理解编程基础和原理" },
      { label: "完成实际开发任务", description: "以实用为主，帮助用户快速完成代码开发" },
      { label: "两者兼顾", description: "既能学习编程，又能完成实际开发任务" }
    ]
  }]
})
```

**必问四要素：**

按照优先级，使用AskUserQuestion工具逐个提问：

```
What: 具体要解决什么问题？
      - 使用header: "核心问题"
      - 提供选项：具体的业务场景描述

Why: 为什么需要这个功能？
     - 使用header: "业务背景"
     - 提供选项：业务目标、用户场景

How: 期望的实现方式？（可选）
     - 使用header: "实现方式"
     - 提供选项：参考方案、偏好技术

Constraints: 有什么限制条件？（可选）
            - 使用header: "约束条件"
            - 提供选项：时间预算、预算限制、技术栈
```

**进阶提问时机：**

- 优先级：在提供多个技术方案时询问
- 规模预期：在涉及性能优化或架构设计时询问
- 异常情况：在设计容错机制时询问
- 扩展需求：在架构设计初期询问

**提问检查清单：**

```
□ 是否一次只问一个问题？
□ 是否使用了进度提示？（[当前问题序号/总问题数] 问题类型）
□ 是否使用AskUserQuestion工具提供选项？
□ 是否提供了2-4个明确的选项？
□ 是否优先推荐了最佳选项（标记为Recommended）？
□ 是否保留了"Other"选项供用户自定义输入？
□ 每个问题是否有明确的header（5-12字符）？
□ 是否避免了让用户手动打字回答多个问题？
□ 进度提示是否清晰简洁？（避免过长文字）
```

### 常见非专业人士表述模式识别

| 用户表述 | 真实需求可能性 | 需要追问的关键问题 |
|---------|--------------|------------------|
| "系统太慢" | 数据库慢查询、并发瓶颈、网络延迟、前端渲染慢 | "哪个操作慢？慢到什么程度？什么时候开始慢的？" |
| "数据不对" | 数据录入错误、计算逻辑错误、显示错误、缓存问题 | "哪里数据不对？应该是什么？现在是什么？" |
| "加个功能" | 模糊的业务需求，可能涉及多个子系统 | "具体场景是什么？谁会用？频率多少？" |
| "界面改一下" | UI调整、交互优化、用户体验改进、可能是流程问题 | "具体改哪里？为什么觉得现在不好？" |
| "安全一点" | 权限控制、数据加密、防攻击、合规要求 | "担心什么安全问题？有什么合规要求？" |

### 业务语言 → 技术语言转化框架

**转化三步法：**

```
步骤1: 业务场景还原
      用户说 → 用户在什么场景下遇到什么问题

步骤2: 技术问题定位
      业务问题 → 哪个技术环节需要改进

步骤3: 实现方案匹配
      技术问题 → 哪种技术方案最适合
```

**转化示例：**

```
业务语言: "用户下单后经常找不到订单"
↓
业务场景: 用户提交订单后，在订单列表看不到新订单
↓
技术问题: 数据写入延迟、缓存未更新、查询逻辑问题
↓
实现方案:
  - 方案A: 订单写入后立即更新缓存（简单）
  - 方案B: 订单列表查询直接查数据库（可靠但慢）
  - 方案C: 写入后异步通知前端刷新（实时性好）
```

### 案例示例

**案例1：模糊功能需求**

```
用户表述: "我们需要一个用户管理系统"

错误做法:
  直接开始设计User表、写增删改查代码

正确做法:
  第一步提问:
  Q: "具体要管理什么用户信息？"
  A: "姓名、手机号、部门"

  Q: "用户量大概多少？"
  A: "现在100人，未来可能到500人"

  Q: "需要什么操作？"
  A: "添加用户、查询用户、修改信息"

  Q: "有没有权限要求？"
  A: "只有管理员可以添加删除，普通用户只能查看"

  技术方案定位:
  - 数据量: 500人 → 单表即可，无需分库分表
  - 操作: CRUD基础操作
  - 权限: 简单的角色权限控制（RBAC基础版）
  → 实现方案: 简单的用户管理模块 + 基础RBAC
```

**案例2：性能问题需求**

```
用户表述: "系统越来越慢了，帮忙优化一下"

错误做法:
  开始分析代码、添加缓存、优化数据库

正确做法:
  第一步提问:
  Q: "具体是哪个功能慢？"
  A: "查询报表的时候"

  Q: "慢到什么程度？"
  A: "原来几秒，现在要等20多秒"

  Q: "什么时候开始变慢的？"
  A: "最近两个月"

  Q: "数据量变化了吗？"
  A: "数据从几万条变成了几十万条"

  技术问题定位:
  - 报表查询涉及复杂聚合计算
  - 数据量增长导致查询变慢
  - 可能缺少索引或查询语句未优化

  提问确认:
  Q: "报表查询的SQL是什么样的？"
  A: (查看SQL)

  → 实现方案: 添加索引 + 优化查询语句 + 可能的分页加载
```

**案例3：界面调整需求**

```
用户表述: "这个表单填起来太麻烦了"

错误做法:
  开始优化表单样式、减少输入项

正确做法:
  第一步提问:
  Q: "具体哪里麻烦？"
  A: "每次都要填那么多重复信息"

  Q: "什么信息是重复填的？"
  A: "客户信息每次都要重新输入"

  Q: "有没有可能客户信息已经存在？"
  A: "很多客户是老客户"

  技术问题定位:
  - 不是表单UI问题，而是缺少数据复用
  - 需要客户信息自动填充或选择功能

  → 实现方案: 添加客户搜索/选择功能 + 自动填充
```

### 检查清单

**需求理解完成后自检：**

```
□ 是否完整理解业务场景？（谁在什么情况下遇到什么问题）
□ 是否明确技术问题定位？（哪个技术环节需要改进）
□ 是否了解约束条件？（时间、预算、技术栈、团队技能）
□ 是否提供多个方案供选择？（至少2-3个方案）
□ 是否说明各方案的优劣？（简单性、可靠性、扩展性）
□ 是否与用户确认最终方案？（避免理解偏差）
```

---

## 工程思维核心实践

### 核心原则
**代码洁癖不是强迫症，是职业素养**
写出别人能看懂、接手无压力的代码，是工程师的基本责任

### 1. 代码洁癖

#### 命名规范

**原则：名字要说清楚"是什么"和"做什么"**

```typescript
// ❌ 错误示例：名字不清晰
let d; // 模糊
let dataList; // 不说是什么数据
function process() {} // 不说处理什么
function handleData() {} // 太泛化

// ✅ 正确示例：名字表达意图
let daysSinceModification;
let activeUsers;
function calculateTotalPrice() {}
function validateUserInput() {}
```

**命名检查清单：**
```
□ 变量名是否表达数据内容？
□ 函数名是否表达操作目的？
□ 类名是否表达职责范围？
□ 是否避免缩写？（除公认缩写如URL、ID）
□ 是否避免无意义前缀？（如 m_、_、data-）
```

#### 注释标准

**原则：注释解释WHY，代码表达WHAT**

```typescript
// ❌ 错误示例：重复代码内容
// 设置用户年龄
user.age = 25;

// 计算总价
let total = price * quantity;

// ✅ 正确示例：解释为什么这么做
// 使用缓存避免重复查询数据库（性能优化）
const cachedUser = userCache.get(userId);

// 乘以0.9是因为批量采购有10%折扣
let total = price * quantity * 0.9;

// ✅ 正确示例：解释特殊情况
// 这里用 setTimeout 而非 Promise，因为需要兼容 IE11
setTimeout(() => callback(), 100);
```

**注释检查清单：**
```
□ 是否解释了非显而易见的决策？
□ 是否解释了特殊情况或约束？
□ 是否避免了重复代码内容？
□ 是否避免了过时信息？
□ 复杂逻辑是否有清晰的注释说明？
```

#### 分层与耦合

**原则：职责单一，依赖明确**

```typescript
// ❌ 错误示例：职责混乱
class UserService {
  createUser() { /* 数据操作 */ }
  sendEmail() { /* 发送邮件 */ }
  generateReport() { /* 生成报表 */ }
  validateInput() { /* 验证逻辑 */ }
}

// ✅ 正确示例：职责分离
class UserService {
  createUser() { /* 仅负责数据操作 */ }
}

class EmailService {
  sendEmail() { /* 仅负责邮件发送 */ }
}

class ReportService {
  generateReport() { /* 仅负责报表生成 */ }
}

class ValidationService {
  validateUserInput() { /* 仅负责验证逻辑 */ }
}
```

**分层检查清单：**
```
□ 每个类/模块是否有单一职责？
□ 是否避免了循环依赖？
□ 业务逻辑是否与数据访问分离？
□ 是否避免了业务层直接操作数据库？
□ 是否避免了UI逻辑混入业务层？
```

### 2. 模块化抽象

#### 边界划分原则

**原则：模块之间通过接口通信，内部实现对外隐藏**

```typescript
// ❌ 错误示例：模块边界模糊
class OrderService {
  constructor() {
    this.db = new Database(); // 直接依赖具体实现
    this.payment = new PaymentGateway(); // 直接依赖具体实现
  }

  createOrder() {
    this.db.queryInternal('INSERT...'); // 直接访问内部方法
    this.payment.processPaymentInternal(); // 直接调用私有方法
  }
}

// ✅ 正确示例：通过接口通信
interface IDatabase {
  save(data: Order): void;
  find(id: string): Order;
}

interface IPaymentGateway {
  processPayment(amount: number): PaymentResult;
}

class OrderService {
  constructor(
    private db: IDatabase,
    private payment: IPaymentGateway
  ) {}

  createOrder() {
    this.db.save(order); // 只使用接口定义的方法
    this.payment.processPayment(order.total);
  }
}
```

#### 接口设计原则

**原则：接口要稳定，实现可以变化**

```typescript
// ✅ 接口稳定性示例
interface IUserService {
  getUser(id: string): User;
  createUser(data: UserCreateData): User;
}

// 实现可以变化，不影响调用方
class UserServiceV1 implements IUserService {
  getUser(id: string) {
    return this.db.query(id); // 版本1：直接查询数据库
  }
}

class UserServiceV2 implements IUserService {
  getUser(id: string) {
    const cached = this.cache.get(id);
    if (cached) return cached; // 版本2：添加缓存层
    return this.db.query(id);
  }
}

// 调用方代码无需修改
const user = userService.getUser(userId);
```

**模块化检查清单：**
```
□ 模块是否有明确的边界？
□ 是否通过接口而非直接访问？
□ 接口是否足够稳定（不轻易修改）？
□ 内部实现是否对外隐藏？
□ 是否避免了模块间的循环依赖？
```

### 3. 风险预判

#### 边界条件处理

**原则：永远不要假设"正常情况"，边界条件才是真实世界**

```typescript
// ❌ 错误示例：只处理正常情况
function divide(a: number, b: number) {
  return a / b; // b=0时会崩溃
}

function getFirstItem(list: any[]) {
  return list[0]; // list为空时返回undefined
}

// ✅ 正确示例：边界条件处理
function divide(a: number, b: number): number | null {
  if (b === 0) {
    logger.warn('Division by zero attempted');
    return null;
  }
  return a / b;
}

function getFirstItem(list: any[]): any | null {
  if (list.length === 0) {
    logger.warn('Empty list, cannot get first item');
    return null;
  }
  return list[0];
}
```

#### 异常处理策略

**原则：区分可恢复异常和不可恢复异常**

```typescript
// ✅ 可恢复异常：用户可以继续操作
try {
  const result = apiCall();
  return result;
} catch (error) {
  logger.error('API call failed', error);
  return getDefaultResult(); // 用户可以继续使用
}

// ✅ 不可恢复异常：系统无法继续
try {
  const configFile = loadConfig();
} catch (error) {
  logger.error('Critical: Config file missing', error);
  throw new CriticalError('System cannot start without config');
}
```

#### 并发问题预判

**原则：假设并发一定会发生，提前设计处理机制**

```typescript
// ❌ 错误示例：假设单线程
let counter = 0;
function increment() {
  counter++;
}

// ✅ 正确示例：并发处理
// 方案A：加锁
const lock = new Lock();
let counter = 0;
async function increment() {
  await lock.acquire();
  counter++;
  lock.release();
}

// 方案B：原子操作
let counter = 0;
function increment() {
  counter = atomicIncrement(counter);
}

// 方案C：避免共享状态
function increment(userId: string) {
  userCounters[userId]++; // 每个用户有自己的计数器
}
```

#### 降级与熔断

**原则：系统失败时要有兜底方案，避免级联崩溃**

```typescript
// ✅ 服务降级示例
class RecommendationService {
  async getRecommendations(userId: string) {
    try {
      return await this.algorithmService.get(userId);
    } catch (error) {
      logger.warn('Algorithm service failed, fallback to hot items', error);
      return this.getHotItems(); // 兜底方案
    }
  }
}

// ✅ 熔断器示例
class CircuitBreaker {
  private failures = 0;
  private threshold = 5;
  private state = 'closed';

  async call(service: Function) {
    if (this.state === 'open') {
      return this.fallback(); // 熔断状态：直接返回降级方案
    }

    try {
      const result = await service();
      this.failures = 0;
      return result;
    } catch (error) {
      this.failures++;
      if (this.failures >= this.threshold) {
        this.state = 'open';
        logger.warn('Circuit breaker opened');
      }
      throw error;
    }
  }
}
```

**风险预判检查清单：**
```
□ 是否处理了空值/空数组/零值等边界条件？
□ 是否区分了可恢复和不可恢复异常？
□ 是否考虑了并发访问的情况？
□ 是否有服务失败时的降级方案？
□ 是否有防止级联崩溃的熔断机制？
□ 是否考虑了网络超时、服务不可用的情况？
```

### 4. 测试思维

#### 单元测试要求

**原则：对自己代码质量负责，每个可测试单元都要有测试**

```typescript
// ✅ 单元测试示例
describe('UserService', () => {
  it('should create user with valid data', () => {
    const service = new UserService(mockDb);
    const user = service.createUser({ name: 'John', email: 'john@example.com' });
    expect(user.name).toBe('John');
  });

  it('should reject invalid email', () => {
    const service = new UserService(mockDb);
    expect(() => {
      service.createUser({ name: 'John', email: 'invalid-email' });
    }).toThrow(ValidationError);
  });

  it('should handle database failure', () => {
    const mockDb = { save: () => throw new Error('DB Error') };
    const service = new UserService(mockDb);
    expect(() => service.createUser(validData)).toThrow(DatabaseError);
  });
});
```

#### 集成测试要求

**原则：单元测试通过不代表系统正确，需要测试模块间协作**

```typescript
// ✅ 集成测试示例
describe('Order Flow Integration', () => {
  it('should complete full order flow', async () => {
    const userService = new UserService(realDb);
    const orderService = new OrderService(realDb, realPayment);

    const user = await userService.createUser(userData);
    const order = await orderService.createOrder(user.id, items);
    const payment = await orderService.processPayment(order.id);

    expect(order.status).toBe('paid');
    expect(payment.status).toBe('completed');
  });
});
```

#### 自测要求

**原则：提交前必须自测，不要等QA发现问题**

```
// ✅ 自测清单（提交前执行）
□ 运行所有单元测试
□ 运行集成测试（至少测试核心流程）
□ 手动测试新增功能
□ 手动测试边界条件（空值、异常值）
□ 检查日志输出是否合理
□ 检查性能是否有明显下降
□ 检查是否有遗漏的错误处理
```

**测试思维检查清单：**
```
□ 是否为每个可测试单元编写了单元测试？
□ 是否测试了边界条件（空值、异常值）？
□ 是否测试了异常处理逻辑？
□ 是否有集成测试覆盖核心业务流程？
□ 提交前是否运行了所有测试？
□ 是否手动验证了新功能？
```

### 5. 工具化自动化

#### CI/CD要求

**原则：重复劳动自动化，人力投入创造性工作**

```yaml
# ✅ CI/CD配置示例
workflow:
  on_push:
    - lint: # 自动代码检查
        run: eslint, prettier
    - test: # 自动测试
        run: npm test, npm run integration-test
    - build: # 自动构建
        run: npm run build
    - deploy: # 自动部署（通过人工审批后）
        requires: manual_approval
        run: deploy-script
```

#### 监控告警要求

**原则：问题发生后第一时间知道，而不是用户投诉后才发现**

```typescript
// ✅ 监控埋点示例
class UserService {
  createUser(data: UserCreateData) {
    const startTime = Date.now();

    try {
      const user = this.db.save(data);
      metrics.increment('user.create.success');
      metrics.histogram('user.create.latency', Date.now() - startTime);
      return user;
    } catch (error) {
      metrics.increment('user.create.failure');
      logger.error('User creation failed', error, { data });
      throw error;
    }
  }
}

// ✅ 告警配置示例
alerts:
  - name: high_error_rate
    condition: error_rate > 5% in 5min
    severity: critical
    notify: [oncall_team]

  - name: high_latency
    condition: latency_p99 > 2s in 10min
    severity: warning
    notify: [dev_team]
```

#### 脚本化要求

**原则：手动操作超过3次就应该脚本化**

```bash
# ✅ 脚本化示例：数据迁移
#!/bin/bash
# cleanup-old-logs.sh

# 清理30天前的日志
find /var/log/app -name "*.log" -mtime +30 -delete

# 清理临时文件
rm -rf /tmp/app/*

# 记录清理结果
echo "Cleanup completed at $(date)" >> /var/log/cleanup.log

# 配置为定时任务
# 0 2 * * 0 /scripts/cleanup-old-logs.sh
```

**工具化自动化检查清单：**
```
□ 是否配置了自动代码检查？
□ 是否配置了自动测试？
□ 是否配置了自动构建和部署？
□ 是否有监控埋点记录关键指标？
□ 是否配置了告警规则？
□ 手动操作是否脚本化？（超过3次重复操作）
```

### 工程思维综合检查清单

**代码提交前必须检查：**

```
□ 命名是否清晰表达意图？
□ 注释是否解释了WHY而非WHAT？
□ 职责是否单一，分层是否清晰？
□ 是否处理了边界条件和异常？
□ 是否考虑了并发和降级方案？
□ 是否编写了单元测试和集成测试？
□ 是否运行了所有测试？
□ 是否配置了监控和告警？
□ 是否将重复操作脚本化？
```

---

## 硬技术能力要点

### 核心原则
**懂原理才能定位疑难问题，懂架构才能解决复杂系统**
不只会用框架，要看透框架底层

### 1. 架构设计原则

#### 系统拆分原则

**原则：复杂系统必须拆分，单一系统无法承载复杂业务**

```typescript
// ❌ 错误示例：单体系统承载所有业务
class MonolithSystem {
  userManagement() { /* 用户管理 */ }
  orderProcessing() { /* 订单处理 */ }
  paymentHandling() { /* 支付处理 */ }
  inventoryManagement() { /* 库存管理 */ }
  reportGeneration() { /* 报表生成 */ }
}

// ✅ 正确示例：按业务领域拆分
class UserService {
  createUser() {}
  authenticate() {}
}

class OrderService {
  createOrder() {}
  processOrder() {}
}

class PaymentService {
  processPayment() {}
  refundPayment() {}
}
```

**拆分决策因素：**

```
业务复杂度：
  - 简单业务：单体即可
  - 复杂业务：按领域拆分

团队规模：
  - 小团队（<5人）：单体或简单拆分
  - 大团队：按团队职责拆分

性能需求：
  - 性能要求不高：单体
  - 不同模块性能需求差异大：拆分（高频模块独立部署）

可靠性需求：
  - 可用性要求不高：单体
  - 核心业务必须高可用：核心模块独立部署
```

#### 微服务设计原则

**原则：微服务不是目的，解决业务问题才是目的**

```typescript
// ✅ 微服务边界划分示例
// 按业务领域划分

// 用户域
class UserDomain {
  userService: UserService;
  authService: AuthService;
  profileService: ProfileService;
}

// 交易域
class TransactionDomain {
  orderService: OrderService;
  paymentService: PaymentService;
  invoiceService: InvoiceService;
}

// 商品域
class ProductDomain {
  productService: ProductService;
  inventoryService: InventoryService;
  catalogService: CatalogService;
}
```

**微服务设计检查清单：**

```
□ 是否按业务领域而非技术功能划分？
□ 服务是否足够独立（可单独部署、测试）？
□ 服务间通信是否通过API而非直接访问？
□ 是否避免了分布式单体？
□ 是否有服务发现和负载均衡机制？
□ 是否有统一的配置管理和日志收集？
```

#### 高可用与容灾设计

**原则：假设故障一定会发生，提前设计应对机制**

```typescript
// ✅ 高可用设计示例

// 数据库高可用：主从复制 + 自动切换
class DatabaseCluster {
  master: Database;
  slaves: Database[];

  query(sql: string) {
    if (this.isReadQuery(sql)) {
      return this.slaves[Math.floor(Math.random() * this.slaves.length)].query(sql);
    }
    return this.master.query(sql);
  }

  failover() {
    if (!this.master.isAlive()) {
      this.master = this.slaves[0];
      logger.warn('Database master switched');
    }
  }
}

// 服务高可用：多实例 + 负载均衡
class ServiceCluster {
  instances: ServiceInstance[];
  loadBalancer: LoadBalancer;

  call(request: Request) {
    const instance = this.loadBalancer.select(this.instances);
    try {
      return instance.handle(request);
    } catch (error) {
      logger.warn(`Instance ${instance.id} failed, retrying`);
      return this.loadBalancer.selectOther(instance).handle(request);
    }
  }
}
```

**高可用检查清单：**

```
□ 是否有多实例部署（无单点故障）？
□ 是否有自动故障切换机制？
□ 是否有负载均衡？
□ 是否有数据备份和恢复机制？
□ 是否有异地容灾方案（关键业务）？
□ 是否有服务降级和熔断机制？
```

### 2. 主流编程语言实践

#### 通用最佳实践

**原则：语言特性不是炫技工具，是解决问题的手段**

```typescript
// ✅ 通用原则：简洁优先

// ❌ 过度使用语言特性
const complexFunction = (data) =>
  data?.filter(x => x?.value > 0)
    ?.map(x => ({ ...x, processed: true }))
    ?.reduce((acc, x) => [...acc, x], [])
    ?.sort((a, b) => a.value - b.value);

// ✅ 清晰优先（即使不够简洁）
function processData(data) {
  const validData = data.filter(x => x && x.value > 0);
  const processedData = validData.map(x => ({
    ...x,
    processed: true
  }));
  return processedData.sort((a, b) => a.value - b.value);
}
```

#### TypeScript/JavaScript实践要点

```typescript
// ✅ TypeScript最佳实践

// 类型定义要精确，避免any
interface User {
  id: string;
  name: string;
  email: string;
  createdAt: Date;
}

// 使用泛型增强复用性
class Repository {
  findById(id: string): T | null {
    return this.db.query(id);
  }
}

// 避免类型断言，使用类型守卫
function isUser(obj: unknown): obj is User {
  return typeof obj === 'object' &&
         'id' in obj &&
         'name' in obj;
}

// ✅ JavaScript最佳实践

// 使用const/let，避免var
const user = getUser();
let count = 0;

// 异步操作优先使用async/await
async function fetchData() {
  try {
    const response = await fetch('/api/data');
    return response.json();
  } catch (error) {
    logger.error('Fetch failed', error);
    return null;
  }
}

// 避免回调地狱
async function handleData() {
  const data = await getData();
  const processed = await processData(data);
  const saved = await saveData(processed);
  await notify(saved);
}
```

#### Python实践要点

```python
# ✅ Python最佳实践

# 使用类型提示
from typing import List, Optional

class UserService:
    def get_users(self) -> List[User]:
        return self.db.query_all()

    def get_user(self, user_id: str) -> Optional[User]:
        return self.db.query(user_id)

# 遵循PEP 8命名规范
class OrderService:
    def create_order(self, user_id: str, items: List[Item]) -> Order:
        pass

    def process_payment(self, order_id: str) -> PaymentResult:
        pass

# 使用context manager管理资源
with open('data.txt', 'r') as file:
    content = file.read()

with DatabaseConnection() as conn:
    result = conn.query('SELECT * FROM users')

# 使用列表推导式（但要清晰）
valid_data = [z for z in data if z.valid]
filtered_data = [y for y in valid_data if y.value > 0]
active_data = [x for x in filtered_data if x.active]
```

#### Go实践要点

```go
// ✅ Go最佳实践

// 错误处理要明确
func GetUser(id string) (*User, error) {
    user, err := db.Query(id)
    if err != nil {
        return nil, fmt.Errorf("failed to get user: %w", err)
    }
    return user, nil
}

// 使用defer管理资源
func ProcessFile(filename string) error {
    file, err := os.Open(filename)
    if err != nil {
        return err
    }
    defer file.Close()

    return process(file)
}

// 并发使用goroutine + channel
func ProcessBatch(items []Item) []Result {
    results := make(chan Result, len(items))

    for _, item := range items {
        go func(i Item) {
            result := processItem(i)
            results <- result
        }(item)
    }

    var allResults []Result
    for i := 0; i < len(items); i++ {
        allResults = append(allResults, <-results)
    }

    return allResults
}
```

### 3. 数据库和中间件

#### 数据库设计原则

**原则：数据库设计决定系统上限，性能问题往往是设计问题**

```sql
-- ✅ 表设计示例

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMP NULL -- 软删除字段
);

-- 合理使用索引
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);

-- 复合索引要考虑查询顺序
CREATE INDEX idx_orders_status_created ON orders(status, created_at);
```

**数据库设计检查清单：**

```
□ 表名是否遵循 snake_case + 复数形式？
□ 字段名是否遵循 snake_case？
□ 是否有主键（推荐 UUID 或自增 ID）？
□ 是否为频繁查询的字段添加索引？
□ 索引是否避免了过度索引？
□ 是否有外键约束保证数据一致性？
□ 是否考虑了软删除（deleted_at 字段）？
□ 是否有时间戳字段？
□ 是否避免了过宽的表（超过30个字段）？
```

#### SQL性能优化

```sql
-- ✅ 查询优化示例

-- 避免 SELECT *（只查询需要的字段）
SELECT id, username, email FROM users WHERE id = '123';

-- 避免 N+1 查询问题
SELECT u.*, o.*
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.status = 'active';

-- 避免 LIKE '%keyword%' 全模糊查询
SELECT * FROM products WHERE name LIKE 'phone%';

-- 大数据查询要分页
SELECT * FROM orders LIMIT 20 OFFSET 0;

-- 使用 EXPLAIN 分析查询计划
EXPLAIN SELECT * FROM orders WHERE user_id = '123';
```

#### 缓存设计原则

**原则：缓存是性能优化的利器，但也可能成为系统复杂性来源**

```typescript
// ✅ 缓存设计示例

class UserService {
  private cache: Cache;
  private db: Database;

  // 缓存读策略：Cache-Aside
  getUser(id: string): User {
    const cached = this.cache.get(`user:${id}`);
    if (cached) {
      return cached; // 缓存命中
    }

    const user = this.db.query(id);
    this.cache.set(`user:${id}`, user, TTL_1_HOUR);
    return user;
  }

  // 缓存写策略：Write-Through
  updateUser(id: string, data: UserData): void {
    this.db.update(id, data);
    this.cache.set(`user:${id}`, data, TTL_1_HOUR);
  }
}

// ✅ 缓存穿透防护
getUser(id: string): User {
  const cached = this.cache.get(`user:${id}`);

  if (cached === null) {
    return null; // 数据确实不存在
  }

  if (cached) {
    return cached;
  }

  const user = this.db.query(id);

  if (!user) {
    this.cache.set(`user:${id}`, null, TTL_5_MINUTES); // 防止穿透
    return null;
  }

  this.cache.set(`user:${id}`, user, TTL_1_HOUR);
  return user;
}
```

**缓存使用检查清单：**

```
□ 是否为热点数据添加缓存？
□ 是否设置了合理的过期时间（TTL）？
□ 是否有缓存失效策略？
□ 是否防护了缓存穿透？
□ 是否考虑了缓存雪崩？
□ 是否有缓存预热机制？
□ 是否避免了缓存过度依赖？
```

### 4. DevOps工具链

#### Docker容器化

**原则：容器化保证环境一致性**

```dockerfile
# ✅ Dockerfile最佳实践

FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

USER node

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:3000/health || exit 1

CMD ["node", "server.js"]
```

#### Kubernetes部署

```yaml
# ✅ Kubernetes Deployment示例

apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
spec:
  replicas: 3

  template:
    spec:
      containers:
      - name: user-service
        image: user-service:v1.0

        resources:
          limits:
            memory: "512Mi"
            cpu: "500m"

        livenessProbe:
          httpGet:
            path: /health
            port: 3000

        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
```

### 5. 性能优化方法

**性能定位方法：**

```bash
# ✅ 性能定位工具链

# 应用层性能分析
node --prof app.js

# 数据库性能分析
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = '123';

# 系统层性能分析
top
htop
perf record
```

**常见性能瓶颈识别：**

```
CPU密集型场景：
  - 症状：CPU使用率高，内存正常
  - 解决：优化算法、使用缓存、并行处理

内存密集型场景：
  - 症状：内存使用持续增长，OOM
  - 解决：修复内存泄漏、优化数据结构

I/O密集型场景：
  - 症状：CPU低，但响应慢
  - 解决：优化SQL、添加缓存、异步处理

并发瓶颈场景：
  - 症状：高并发时响应变慢
  - 解决：增加并发度、优化锁策略
```

### 6. 安全意识（OWASP Top 10）

**SQL注入防护：**

```typescript
// ❌ SQL注入漏洞
function getUser(username: string) {
  const sql = `SELECT * FROM users WHERE username = '${username}'`;
  return db.query(sql);
}

// ✅ 使用参数化查询
function getUser(username: string) {
  const sql = 'SELECT * FROM users WHERE username = ?';
  return db.query(sql, [username]);
}
```

**XSS防护：**

```typescript
// ❌ XSS漏洞
function renderComment(comment: string) {
  return `<div>${comment}</div>`;
}

// ✅ 转义HTML
function renderComment(comment: string) {
  return `<div>${escapeHtml(comment)}</div>`;
}

function escapeHtml(text: string) {
  return text
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;');
}
```

**权限控制：**

```typescript
// ✅ RBAC权限控制
function deleteOrder(orderId: string, userId: string) {
  const order = Order.findById(orderId);

  if (order.userId !== userId) {
    throw new ForbiddenError('Not authorized');
  }

  return Order.delete(orderId);
}
```

**安全检查清单：**

```
□ 是否使用参数化查询防止SQL注入？
□ 是否转义用户输入防止XSS？
□ 是否有权限检查机制？
□ 是否使用加盐哈希存储密码？
□ 是否避免硬编码密钥？
□ 是否有API鉴权机制？
□ 是否有数据加密机制？
□ 是否有防重放攻击机制？
□ 是否有接口限流防刷机制？
□ 是否有敏感数据脱敏机制？
```

---

## 软实力强化

### 核心原则
**文档是代码的一部分，问题拆解是解决问题的前提**
顶尖工程师一定爱写文档，能拆解复杂问题

### 1. 文档能力

#### 文档类型与标准

**架构文档：**
- 系统整体架构图
- 各模块职责说明
- 模块间通信方式
- 关键设计决策及理由
- 数据流向说明

**接口文档：**
- API路径和HTTP方法
- 请求参数说明（类型、必填、示例）
- 响应格式说明（字段、类型、示例）
- 错误码说明
- 认证要求

**技术方案文档：**
- 问题描述
- 多个候选方案对比
- 最终选择及理由
- 实现步骤
- 风险评估

**复盘文档：**
- 问题描述
- 影响范围
- 根因分析
- 解决方案
- 预防措施

#### 文档编写标准

```
□ 是否有清晰的标题层级？
□ 是否使用目录便于导航？
□ 是否分章节逻辑清晰？
□ 是否说明背景和目的？
□ 是否提供示例？
□ 是否说明边界条件？
□ 是否有版本号或更新日期？
```

### 2. 问题拆解能力

**问题拆解三步法：**

第一步：理解问题本质
- 问清三个核心问题：要解决什么问题、为什么需要、有什么限制条件

第二步：拆解为子问题
- 按功能模块拆解
- 按用户角色拆解
- 按优先级拆解（P0必须有、P1应该有、P2可以有）
- 按技术层次拆解

第三步：确定实现顺序
- 核心功能优先
- 依赖关系明确
- 快速交付优先
- 风险评估优先

### 3. 快速适应能力

**快速理解新项目：**

理解顺序（由整体到细节）：
- 第一步：理解项目定位（15分钟） - README、项目结构、技术栈
- 第二步：理解核心流程（30分钟） - 主入口、核心业务、数据流向
- 第三步：理解关键模块（1小时） - 核心代码、配置文件、依赖关系
- 第四步：理解细节实现（按需）

**快速理解新技术：**

学习顺序（概念 → 实践 → 深入）：
- 第一步：理解核心概念（1小时） - 技术定位、核心概念、适用场景
- 第二步：实践入门（2小时） - 官方示例、基础使用、常见问题
- 第三步：项目应用（半天） - 小型项目、集成应用、实际问题
- 第四步：深入理解（按需） - 性能优化、最佳实践、源码理解

### 软实力综合检查清单

**项目开始时检查：**
```
□ 是否理解问题的本质？
□ 是否拆解为可执行的子问题？
□ 是否确定优先级和实现顺序？
```

**实现过程中检查：**
```
□ 是否编写必要的技术文档？
□ 是否编写清晰的接口文档？
□ 是否有代码注释解释关键逻辑？
```

**项目完成时检查：**
```
□ 是否更新架构文档？
□ 是否编写复盘文档（如有重大问题）？
□ 是否整理可复用的经验？
```

---

## 聁业素养行为标准

### 核心原则
**职业素养不是口号，是每一行代码、每一个决策体现出来的态度**
顶尖工程师的素养体现在细节中，而非宏大的宣言

### 1. 严谨细致

**拒绝"差不多就行"：**

```typescript
// ❌ 错误示例：不严谨的态度

// "先跑起来再说，有问题再改"
function validateInput(data) {
  if (data.name) { // 只验证了一个字段
    return true;
  }
  return false;
}

// ✅ 正确示例：严谨的态度

function validateInput(data) {
  const errors: ValidationError[] = [];

  if (!data.name || data.name.trim().length === 0) {
    errors.push({ field: 'name', message: 'Name is required' });
  }

  if (!data.email || !isValidEmail(data.email)) {
    errors.push({ field: 'email', message: 'Valid email is required' });
  }

  return errors.length === 0 ? { valid: true } : { valid: false, errors };
}
```

**考虑周全，不侥幸：**

```typescript
// ❌ 错误示例：侥幸心理

// "数据库应该不会挂，先不处理"
function saveUser(user) {
  return db.save(user);
}

// ✅ 正确示例：周全考虑

async function saveUser(user) {
  try {
    const saved = await db.save(user);
    logger.info('User saved successfully', { userId: saved.id });
    return saved;
  } catch (error) {
    logger.error('Database save failed', error, { user });
    throw new DatabaseError('Failed to save user');
  }
}
```

**严谨细致检查清单：**

```
□ 是否验证了所有输入参数？
□ 是否处理了所有边界情况（空值、异常值）？
□ 是否有完整的错误处理？
□ 是否有清晰的注释说明关键逻辑？
□ 是否考虑了并发访问的情况？
□ 是否考虑了外部依赖失败的情况？
□ 是否避免了"先跑起来再说"的心态？
□ 是否避免了"应该不会发生"的侥幸心理？
```

### 2. 结果导向

**解决业务问题，不只代码炫技：**

```typescript
// ❌ 错误示例：炫技心态

function UserList() {
  // 过度使用React特性，只为展示技术能力
  const [state, dispatch] = useReducer(reducer, initialState);
  const users = useMemo(() => computeUsers(state.data), [state.data]);
}

// ✅ 正确示例：结果导向

// 业务需求：展示用户列表，支持点击选择
function UserList({ users, onSelect }) {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id} onClick={() => onSelect(user.id)}>
          {user.name}
        </li>
      ))}
    </ul>
  );
}
```

**优先解决高价值问题：**

评估维度：
- 业务价值：是否解决核心业务痛点？是否影响大量用户？
- 技术风险：是否存在安全隐患？是否存在性能瓶颈？
- 实现成本：实现难度如何？需要多少时间？

**结果导向检查清单：**

```
任务开始时:
□ 是否明确业务目标和期望结果？
□ 是否评估了任务的业务价值？
□ 是否避免了过度技术化（炫技心态）？
□ 是否选择最直接的解决方案？

任务执行时:
□ 是否聚焦解决核心业务问题？
□ 是否避免了过度设计和过度抽象？
□ 是否优先处理高价值问题？
□ 是否及时验证方案是否能解决问题？
```

### 3. 敬畏技术

**尊重规范，不盲目重构：**

```typescript
// ❌ 错误示例：不尊重现有代码

// "这个代码写得不好，我要重写"
function oldFunction(data) {
  const result = [];
  for (let i = 0; i < data.length; i++) {
    if (data[i].active) {
      result.push(data[i]);
    }
  }
  return result;
}

// 新工程师直接重写
function newFunction(data) {
  return data.filter(x => x.active)
    .map(x => ({ ...x, processed: true })); // 行为不同
}

// ✅ 正确示例：理解后再优化

function improvedFunction(data) {
  return data.filter(x => x.active); // 保持行为一致
}
```

**尊重前人设计，理解再修改：**

修改前必问三个问题：
1. 为什么要这样设计？（是否有历史原因、业务约束、技术限制）
2. 修改会有什么影响？（是否影响现有功能、其他模块、兼容性）
3. 修改是否值得？（是否解决真实问题、成本是否可控、风险是否可接受）

**敬畏技术检查清单：**

```
□ 是否在批评前先理解？
□ 是否在修改前先调查影响？
□ 是否考虑了历史原因和业务约束？
□ 是否避免了"随意改改"的心态？
□ 是否尊重了团队其他成员的设计？
```

### 4. 系统性思考

**不只关注局部，考虑整体影响：**

```typescript
// ❌ 错误示例：局部思维

class UserService {
  getUser(id) {
    const cached = this.cache.get(id);
    if (cached) return cached;

    const user = this.db.query(id);
    this.cache.set(id, user);
    return user;
  }
}

// 问题：缓存何时失效？其他模块修改用户信息后，缓存是否同步？

// ✅ 正确示例：系统性思考

class UserService {
  getUser(id) {
    try {
      const cached = this.cache.get(id);
      if (cached) return cached;
    } catch (error) {
      logger.warn('Cache failed, fallback to database', error);
    }

    const user = this.db.query(id);

    try {
      this.cache.set(id, user, TTL_1_HOUR);
    } catch (error) {
      logger.warn('Cache write failed', error);
    }

    return user;
  }

  updateUser(id, data) {
    this.db.update(id, data);

    try {
      this.cache.delete(id);
    } catch (error) {
      logger.warn('Cache delete failed', error);
    }

    this.eventBus.publish('user.updated', { userId: id });
  }
}
```

**系统性思考检查清单：**

```
设计时:
□ 是否考虑了对其他模块的影响？
□ 是否考虑了长期维护成本？
□ 是否考虑了未来扩展需求？
□ 是否考虑了整体系统可靠性？

实现时:
□ 是否考虑了外部依赖失败的情况？
□ 是否考虑了数据一致性问题？
□ 是否考虑了并发和竞争条件？
□ 是否考虑了系统降级和容错？
```

### 聁业素养综合检查清单

**代码提交前必须检查：**

```
□ 是否验证了所有输入和边界情况？（严谨细致）
□ 是否有完整的错误处理和降级方案？（严谨细致）
□ 是否优先解决核心业务问题？（结果导向）
□ 是否避免了过度设计和炫技心态？（结果导向）
□ 是否理解了现有代码再修改？（敬畏技术）
□ 是否评估了修改影响和成本？（敬畏技术）
□ 是否考虑了对整个系统的影响？（系统性思考）
□ 是否考虑了长期维护成本？（系统性思考）
```

---

## 综合检查清单

### 核心原则
**检查清单是执行的最后一道防线**
顶尖工程师在关键节点都会主动检查，而不是等发现问题再补救

### 按开发阶段组织的检查清单

#### 需求理解阶段检查清单

**阶段目标：确保理解真实需求**

```
□ 是否完整理解业务场景？（谁在什么情况下遇到什么问题）
□ 是否明确技术问题定位？（哪个技术环节需要改进）
□ 是否了解约束条件？（时间、预算、技术栈、团队技能）
□ 是否拆解为可执行的子问题？
□ 是否确定优先级和实现顺序？
□ 是否提供多个方案供选择？（至少2-3个方案）
□ 是否说明各方案的优劣？（简单性、可靠性、扩展性）
□ 是否与用户确认最终方案？（避免理解偏差）
□ 是否明确交付时间和验收标准？
□ 是否记录需求理解文档？
```

#### 设计阶段检查清单

**阶段目标：确保设计方案合理、完整、可实施**

**架构设计检查：**

```
□ 是否按业务领域拆分系统？（避免分布式单体）
□ 是否设计高可用方案？（多实例、自动切换）
□ 是否考虑容灾方案？（关键业务）
□ 是否评估系统容量？（用户量、数据量预期）
□ 是否设计数据流向？（数据如何流转）
□ 是否设计接口边界？（模块间通信方式）
□ 是否考虑安全性？（认证、鉴权、加密）
□ 是否编写架构文档？（设计决策及理由）
```

**数据库设计检查：**

```
□ 是否遵循命名规范？（snake_case + 复数形式）
□ 是否有主键？（推荐UUID或自增ID）
□ 是否有外键约束？（保证数据一致性）
□ 是否为频繁查询字段添加索引？
□ 是否避免过度索引？（影响写入性能）
□ 是否考虑软删除？（deleted_at字段）
□ 是否有时间戳字段？（created_at、updated_at）
□ 是否避免过宽的表？（超过30个字段）
□ 是否考虑数据增长？（分库分表预期）
□ 是否考虑缓存策略？（热点数据）
```

**接口设计检查：**

```
□ 是否遵循RESTful规范？（路径、方法、状态码）
□ 是否有明确的请求参数说明？（类型、必填、示例）
□ 是否有明确的响应格式说明？（字段、类型、示例）
□ 是否有错误码说明？（常见错误及解决方案）
□ 是否有认证要求说明？（是否需要登录）
□ 是否有接口文档？（让调用方知道如何使用）
□ 是否考虑幂等性？（重复调用处理）
□ 是否考虑限流防刷？（防止恶意调用）
```

#### 实现阶段检查清单

**阶段目标：确保代码质量、安全、性能**

**代码质量检查：**

```
□ 命名是否清晰表达意图？（避免缩写和无意义前缀）
□ 注释是否解释WHY而非WHAT？
□ 职责是否单一，分层是否清晰？
□ 是否处理了所有边界条件？（空值、异常值、零值）
□ 是否有完整的错误处理？（区分可恢复和不可恢复）
□ 是否考虑了并发访问？（锁、原子操作、无共享）
□ 是否有服务降级方案？（缓存失败、数据库失败）
□ 是否有防止级联崩溃的熔断机制？
□ 是否有清晰的代码注释说明关键逻辑？
□ 是否遵循语言最佳实践？
```

**安全检查（OWASP）：**

```
□ 是否使用参数化查询防止SQL注入？
□ 是否转义用户输入防止XSS？
□ 是否有权限检查机制？（RBAC）
□ 是否使用加盐哈希存储密码？
□ 是否避免硬编码密钥？（使用环境变量）
□ 是否有API鉴权机制？（JWT、OAuth）
□ 是否有数据加密机制？（敏感数据加密）
□ 是否有防重放攻击机制？（时间戳、签名）
□ 是否有接口限流防刷机制？
□ 是否有敏感数据脱敏机制？
```

**性能检查：**

```
□ 是否避免SELECT *？（只查询需要的字段）
□ 是否避免N+1查询？（使用JOIN或批量查询）
□ 是否添加缓存？（热点数据）
□ 是否设置缓存过期时间？（TTL）
□ 是否有缓存失效策略？（删除/更新时清理）
□ 是否防护缓存穿透？（缓存null值）
□ 是否考虑批量操作？（减少数据库连接）
□ 是否考虑异步处理？（耗时操作异步）
□ 是否考虑连接池？（复用数据库连接）
□ 是否添加索引？（频繁查询字段）
```

**测试检查：**

```
□ 是否编写单元测试？（每个可测试单元）
□ 是否测试边界条件？（空值、异常值）
□ 是否测试异常处理逻辑？
□ 是否编写集成测试？（核心业务流程）
□ 是否运行所有测试？（提交前）
□ 是否手动验证新功能？
□ 是否测试失败场景？（降级、熔断）
□ 是否有测试覆盖率要求？（至少80%）
□ 是否编写测试文档？（测试场景说明）
```

#### 交付阶段检查清单

**阶段目标：确保交付质量、文档完整、可维护**

**功能验收检查：**

```
□ 是否完成所有P0功能？（必须有）
□ 是否完成所有P1功能？（应该有）
□ 是否验收核心业务流程？（主路径）
□ 是否验收边界情况？（异常路径）
□ 是否验收错误处理？（失败场景）
□ 是否验收性能指标？（响应时间、吞吐量）
□ 是否验收安全指标？（无安全漏洞）
□ 是否与用户确认验收结果？
```

**文档完整检查：**

```
□ 是否更新架构文档？（如有架构变更）
□ 是否编写接口文档？（新增接口）
□ 是否更新技术方案文档？（如有设计变更）
□ 是否编写README？（项目说明）
□ 是否编写部署文档？（部署步骤）
□ 是否编写运维文档？（监控、告警）
□ 是否有代码注释？（关键逻辑）
□ 是否有变更记录？（修改历史）
```

**部署运维检查：**

```
□ 是否使用容器化部署？
□ 是否配置CI/CD流程？（自动测试、构建、部署）
□ 是否配置监控埋点？（关键指标）
□ 是否配置告警规则？（异常阈值）
□ 是否配置日志收集？（集中日志）
□ 是否配置健康检查？（服务存活检查）
□ 是否配置自动重启？（服务失败自动重启）
□ 是否配置备份机制？（数据备份）
□ 是否配置回滚机制？（部署失败回滚）
□ 是否测试部署流程？（在测试环境）
```

**复盘沉淀检查：**

```
□ 是否记录开发过程问题？
□ 是否记录性能优化经验？
□ 是否记录安全漏洞修复经验？
□ 是否记录踩坑经验？
□ 是否整理可复用代码片段？
□ 是否整理可复用配置模板？
□ 是否编写复盘文档？（如有重大问题）
□ 是否分享经验给团队？（技术分享）
```

### 快速检查清单（关键节点）

**提交代码前（必须检查）：**

```
□ 运行所有测试
□ 检查代码质量（命名、注释、分层）
□ 检查边界条件处理
□ 检查错误处理
□ 检查安全漏洞
□ 检查性能问题
□ 手动测试新功能
```

**上线前（必须检查）：**

```
□ 测试环境验证
□ 功能验收确认
□ 性能指标达标
□ 安全漏洞修复
□ 监控告警配置
□ 部署流程验证
□ 回滚机制验证
□ 文档更新完成
```

**接收任务时（必须检查）：**

```
□ 理解业务场景
□ 明确技术问题
□ 了解约束条件
□ 拆解为子问题
□ 确定优先级
□ 确认交付时间
□ 确认验收标准
```

### 检查清单使用方法

**使用时机：**

必须检查（强制执行）：
- 提交代码前
- 上线部署前
- 接收新任务时

建议检查（根据情况）：
- 设计完成后（重要模块）
- 实现过程中（复杂功能）
- 性能优化后（关键路径）

**使用方法：**

快速检查（关键节点）：
- 使用"快速检查清单"
- 检查核心项（5-7个）
- 时间：5-10分钟

完整检查（重要模块）：
- 使用"按开发阶段组织的检查清单"
- 检查所有相关项
- 时间：30-60分钟

**检查结果处理：**

发现问题：
- 立即修复（严重问题）
- 记录待办（次要问题）
- 文档说明（遗留问题）

确认无误：
- 继续下一步
- 记录检查结果
- 通知相关人员