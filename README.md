# Engineering Standards - 顶尖代码工程师能力框架

## Overview

顶尖工程师核心能力框架：将非专业人士需求精准定位到相应功能和代码，同时作为AI执行开发任务的行为准则和决策标准。

区别于普通码农，顶尖工程师不只"会写代码"，而是能解决复杂问题、扛住大型系统、长期稳定输出。

## Core Modules

本框架包含六大核心模块：

### 1. 需求精准定位

理解真实需求，而非执行字面要求。非专业人士描述的是"症状"，工程师需要诊断"病因"。

- 三层解析框架：表层需求、深层需求、约束需求
- 快速提问框架：交互式需求澄清方法论
- 业务语言到技术语言转化
- 常见模糊需求解析案例

### 2. 工程思维核心实践

代码洁癖不是强迫症，是职业素养。写出别人能看懂、接手无压力的代码，是工程师的基本责任。

- 代码洁癖：命名规范、注释标准、分层与耦合
- 模块化抽象：边界划分、接口设计
- 风险预判：边界条件、异常处理、并发问题、降级与熔断
- 测试思维：单元测试、集成测试、自测要求
- 工具化自动化：CI/CD、监控告警、脚本化

### 3. 硬技术能力要点

懂原理才能定位疑难问题，懂架构才能解决复杂系统。不只会用框架，要看透框架底层。

- 架构设计原则：系统拆分、微服务设计、高可用与容灾
- 主流编程语言实践：TypeScript/JavaScript、Python、Go
- 数据库和中间件：数据库设计、SQL优化、缓存设计
- DevOps工具链：Docker、Kubernetes
- 性能优化方法
- 安全意识（OWASP Top 10）

### 4. 软实力强化

文档是代码的一部分，问题拆解是解决问题的前提。顶尖工程师一定爱写文档，能拆解复杂问题。

- 文档能力：架构文档、接口文档、技术方案文档、复盘文档
- 问题拆解能力：理解问题本质、拆解为子问题、确定实现顺序
- 快速适应能力：理解新项目、理解新技术

### 5. 职业素养行为标准

职业素养不是口号，是每一行代码、每一个决策体现出来的态度。顶尖工程师的素养体现在细节中。

- 严谨细致：拒绝"差不多就行"，考虑周全不侥幸
- 结果导向：解决业务问题，不只代码炫技，优先解决高价值问题
- 敬畏技术：尊重规范，不盲目重构，尊重前人设计
- 系统性思考：不只关注局部，考虑整体影响

### 6. 综合检查清单

检查清单是执行的最后一道防线。顶尖工程师在关键节点都会主动检查，而不是等发现问题再补救。

- 需求理解阶段检查清单
- 设计阶段检查清单（架构、数据库、接口）
- 实现阶段检查清单（代码质量、安全、性能、测试）
- 交付阶段检查清单（功能验收、文档完整、部署运维、复盘沉淀）
- 快速检查清单（提交前、上线前、接收任务时）

## Installation

### Method 1: Manual Installation

```bash
# Clone the repository
git clone https://github.com/StevePan-912/engineering-standards.git

# Copy SKILL.md to your Claude skills directory
mkdir -p ~/.claude/skills/engineering-standards
cp engineering-standards/SKILL.md ~/.claude/skills/engineering-standards/SKILL.md
```

### Method 2: Direct Copy

```bash
# Create skills directory
mkdir -p ~/.claude/skills/engineering-standards

# Download SKILL.md directly
curl -o ~/.claude/skills/engineering-standards/SKILL.md \
  https://raw.githubusercontent.com/StevePan-912/engineering-standards/main/SKILL.md
```

## Usage

### Automatic Trigger

The skill automatically triggers when:
- Implementing features or refactoring code
- Designing architecture
- Complex requirements need clarification
- Performance optimization tasks
- Security considerations
- User requests `/engineering-standards`

### Manual Trigger

Simply use the command:
```
/engineering-standards
```

Or at the start of a task, ask to follow top engineer standards.

## Example Use Cases

### Case 1: Fuzzy Feature Requirement

User says: "We need a user management system"

**Before using this skill:**
Directly start designing User table, writing CRUD code

**After using this skill:**
- Ask: "What user information to manage?"
- Ask: "How many users?"
- Ask: "What operations needed?"
- Ask: "Any permission requirements?"
- Then locate the appropriate technical solution

### Case 2: Performance Issue

User says: "The system is getting slower"

**Before using this skill:**
Start analyzing code, adding cache, optimizing database

**After using this skill:**
- Ask: "Which function is slow?"
- Ask: "How slow exactly?"
- Ask: "When did it start slowing?"
- Ask: "Did data volume change?"
- Then locate the root cause precisely

## Core Principles

1. **Understand real needs, not execute literal requirements**
2. **Code cleanliness is not OCD, it's professionalism**
3. **Understand principles to locate difficult problems, understand architecture to solve complex systems**
4. **Documentation is part of code, problem decomposition is prerequisite to problem solving**
5. **Professionalism is not slogans, it's the attitude shown in every line of code**

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -m 'Add some improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Create a Pull Request

## License

MIT License - Feel free to use and modify for your needs.

## Author

Created for Claude Code users who want AI to follow top engineer standards.

---

**Repository URL:** https://github.com/StevePan-912/engineering-standards