# loancalc 项目上下文

## 项目概述

**loancalc** 是一个基于 Go 语言开发的贷款计算核心库，采用领域驱动设计（DDD）模式构建。该库提供了完整的贷款生命周期管理能力，包括还款计划生成、多种还款方式支持、逾期处理、提前还款策略以及灵活的利息计算配置。

### 核心功能

- **还款计划生成**：支持等额本息和等额本金两种还款方式
- **利息计算**：支持多种日计数约定（ACT/360、ACT/365、30/360 等）
- **还款处理**：正常还款、提前还款（含缩期/减额策略）、逾期罚息计算
- **节假日处理**：支持多种展期约定（Following、Preceding、Modified Following 等）
- **插件扩展**：通过 Plugin 接口实现业务流程的可扩展性

### 技术栈

| 类别 | 技术选型 |
|------|----------|
| 开发语言 | Go 1.25+ |
| 精度计算 | github.com/shopspring/decimal |
| 构建工具 | Go Modules (go.mod/go.sum) |

---

## 项目结构

```
/home/soul/loancalc/
├── config.go          # 配置管理（时钟、节假日提供者、舍入策略）
├── daycount.go        # 日计数约定实现（年化利率转期别利率）
├── engine.go          # 核心引擎（产品注册、计划生成、还款入口）
├── errors.go          # 错误定义
├── module.go          # 领域模型（Loan、Schedule、Product、Fee 等）
├── repayment.go       # 还款逻辑（正常还款、提前还款、罚息处理）
├── roll.go            # 展期约定实现（节假日跳期处理）
├── schedule.go        # 还款计划生成（等额本息、等额本金算法）
├── types.go           # 类型定义与常量枚举
├── go.mod             # 模块依赖配置
├── go.sum             # 依赖校验
├── module.json        # 数据结构 JSON Schema（用于前端或其他系统）
└── .idea/             # GoLand IDE 配置
```

---

## 核心概念与模型

### 领域实体

| 实体 | 职责 |
|------|------|
| **Loan** | 贷款聚合根，包含合同本金、期数、产品引用 |
| **LoanExtra** | 完整贷款对象，包含还款计划、还款记录、逾期记录 |
| **Schedule** | 期供计划，每期的应还本金、利息、费用 |
| **Product** | 金融产品配置，定义利率、还款方式、费用等 |
| **Fee** | 费用定义（服务费、管理费等），支持比例或固定金额 |
| **Repayment** | 还款事件，记录用户实际还款金额和时间 |
| **OverdueRecord** | 逾期记录，管理罚息计算和还款状态 |

### 枚举常量

**还款方式 (RepayType)**
- `EQUAL_PRINCIPAL`：等额本金
- `EQUAL_INSTALLMENT`：等额本息

**期别类型 (PeriodType)**
- `DAY`、`BI_WEEK`、`MONTH`、`YEAR`

**日计数约定 (DayCountConv)**
- `BONDBASIS`（30/360 US）、`EUROBOND`（30E/360）
- `MONEYMARKET`（ACT/360）、`FIXED`（ACT/365）
- `ISDA`（ACT/ACT）、`AFB`（ACT/365.25）

**展期约定 (RollConvention)**
- `UNADJUSTED`：严格按日历
- `FOLLOWING`：节假日向后挪
- `PRECEDING`：节假日向前挪
- `MODIFIED_FOLLOWING`：向后挪但跨月则向前

**还款状态 (ScheduleStatus)**
- `UNPAID`、`PAID`、`INTEREST_PAID`、`FEE_PAID`、`PENDING`

---

## 快速开始

### 初始化

```go
import "github.com/riskmanagement123/loancalc"

// 初始化配置
err := loancalc.Start(loancalc.Config{
    IDGenerator: func() int64 { /* 生成唯一 ID */ },
    RoundStrategy: loancalc.BankRound, // 银行舍入（RoundBank）
    Clock: &systemClock{},             // 或自定义时钟
    Holiday: &ChinaHolidayProvider{},  // 中国节假日+周末
})
```

### 创建贷款产品

```go
product := &loancalc.Product{
    ID:             1,
    Name:           "个人消费贷",
    Interest:       loancalc.Decimal.NewFromFloat(0.12), // 年化 12%
    RepayType:      loancalc.RepayTypeEqualInstallment,
    PeriodType:     loancalc.PeriodMonth,
    DayCountConv:   loancalc.MONEYMARKET,
    RollConvention: loancalc.Following,
    GraceTerm:      0,
    Penalty:        loancalc.Decimal.NewFromFloat(0.0005), // 日罚息 0.05%
    DefaultRate:    loancalc.Decimal.NewFromFloat(0.03),   // 提前还款违约金 3%
    Fees: []loancalc.Fee{
        {Name: "服务费", Rate: loancalc.Decimal.NewFromFloat(0.01)},
    },
}
```

### 生成还款计划

```go
engine := loancalc.NewEngine(cfg)
engine.RegisterProduct(product)

// 创建贷款
loan, _ := loancalc.NewLoan(userID, principal, periods, product)

// 生成计划
loanExtra, err := engine.BuildSchedules(*loan)
```

### 执行还款

```go
// 正常还款
remaining, err := engine.Repay(loanExtra, loancalc.RepayInfo{
    Amount:          amount,
    PrepayStrategy:  loancalc.PrepayNot,
})

// 提前还款（缩期）
remaining, err := engine.Repay(loanExtra, loancalc.RepayInfo{
    Amount:          amount,
    PrepayStrategy:  loancalc.PrepayTermReduction,
})

// 提前还款（减额）
remaining, err := engine.Repay(loanExtra, loancalc.RepayInfo{
    Amount:          amount,
    PrepayStrategy:  loancalc.PrepayPaymentReduction,
})
```

---

## 开发规范

### 代码风格

- **命名约定**：类型使用 PascalCase，常量使用全大写下划线分隔，局部变量使用 camelCase
- **错误处理**：使用具名错误变量（`var ErrXxx = errors.New("...")`）
- **精度处理**：所有金额计算使用 `decimal.Decimal`，通过 `BankRound` 保持两位小数

### 可测试性设计

- **依赖注入**：Clock、HolidayProvider、IDGenerator 均可替换为 mock 实现
- **纯函数优先**：利息计算、日计数转换等核心逻辑设计为无状态函数
- **插件扩展**：通过 `Plugin` 接口在还款计划生成前后插入自定义逻辑

### 扩展点

| 扩展方式 | 说明 |
|---------|------|
| **自定义 Handler** | 通过 `SetHandlerFuncs` 替换产品的计划生成或还款逻辑 |
| **Plugin 插件** | 实现 `BeforeCreate`/`AfterCreate` 钩子注入业务流程 |
| **自定义 DayCount** | 扩展 `DayCountConv` 枚举并实现对应计算逻辑 |
| **自定义 Holiday** | 实现 `HolidayProvider` 接口支持特定地区节假日 |

---

## 构建与测试

```bash
# 运行测试
go test ./...

# 查看测试覆盖率
go test -cover ./...

# 代码格式化
go fmt ./...

# 静态分析
go vet ./...
```

---

## 关键算法

### 等额本息计算

```go
每期还款额 = 本金 × [年利率÷12 × (1+年利率÷12)ⁿ] ÷ [(1+年利率÷12)ⁿ - 1]
```

### 等额本金计算

```go
每期本金 = 本金 ÷ 期数
每期利息 = 剩余本金 × 期利率
```

### 日计数转换

```go
期利率 = 年利率 × (计息天数 ÷ 年基数)
```

---

## 注意事项

1. **精度问题**：始终使用 `decimal.Decimal` 进行金融计算，避免使用 float64
2. **节假日缓存**：系统启动时会自动拉取当年中国法定节假日数据
3. **插件执行顺序**：`BeforeCreate` 正序执行，`AfterCreate` 逆序执行（类似洋葱模型）
4. **状态流转**：Schedule 状态从 UNPAID → INTEREST_PAID → FEE_PAID → PAID
