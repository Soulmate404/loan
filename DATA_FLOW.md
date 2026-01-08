# 贷款核心数据流转图

## 整体架构

```mermaid
flowchart TD
    subgraph 产品配置层
        P[Product 产品配置<br/>- 利率<br/>- 还款方式<br/>- 日计数<br/>- 展期规则<br/>- 费用配置]
    end

    subgraph 核心引擎
        E[Engine 引擎<br/>- RegisterProduct<br/>- BuildSchedules<br/>- Repay]
    end

    subgraph 贷款聚合
        L[Loan 贷款<br/>- 本金<br/>- 期数<br/>- 产品引用]
        LE[LoanExtra 扩展贷款<br/>- Schedules 还款计划<br/>- Repayments 还款记录<br/>- OverdueRecords 逾期记录]
    end

    subgraph 计划生成
        A[AnnuitySchedule<br/>等额本息]
        B[EqualPrincipalSchedule<br/>等额本金]
        S[Schedule 期供<br/>- Principal 本金<br/>- Interest 利息<br/>- Fees 费用<br/>- Status 状态]
    end

    subgraph 还款处理
        NR[NormalRepay<br/>正常还款]
        PR[PreRepay<br/>提前还款<br/>- 缩期/减额]
        OR[OverdueRecord<br/>逾期记录<br/>- 罚息计算]
    end

    P --> |注册产品| E
    E --> |创建| L
    L --> |扩展为| LE
    LE --> |生成计划| A
    LE --> |生成计划| B
    A --> S
    B --> S
    LE --> |执行| NR
    LE --> |执行| PR
    NR --> |产生| OR
```

---

## 还款状态流转

```mermaid
stateDiagram-v2
    [*] --> ScheduleUnpaid: 生成还款计划
    
    ScheduleUnpaid --> ScheduleInterestPaid: 还清利息
    ScheduleInterestPaid --> ScheduleFeePaid: 还清费用
    ScheduleFeePaid --> SchedulePaid: 还清本金
    SchedulePaid --> [*]: 计划结清
    
    ScheduleUnpaid --> SchedulePaid: 一次性全额还款
    ScheduleInterestPaid --> SchedulePaid: 继续还款
    ScheduleFeePaid --> SchedulePaid: 继续还款
    
    note right of ScheduleUnpaid
        当前期应还未还
    end note
    
    note right of ScheduleInterestPaid
        利息已还，待还本金和费用
    end note
    
    note right of ScheduleFeePaid
        利息和费用已还，待还本金
    end note
```

---

## 提前还款策略

```mermaid
flowchart LR
    A[用户发起提前还款] --> B{剩余金额 >=<br/>本金 × 违约金比例?}
    
    B -->|是| C[一次性结清所有计划]
    B -->|否| D{选择策略}
    
    D -->|缩期 TERM_REDUCTION| E[从最后一期往前冲本金<br/>整期抹掉]
    D -->|减额 PAYMENT_REDUCTION| F[保持期数<br/>重新计算剩余计划]
    
    E --> G[更新剩余计划]
    F --> G
    
    G --> H[标记原计划为已删除<br/>追加新计划]
```

---

## 金额计算流向

```mermaid
flowchart TB
    subgraph 输入
        Principal[合同本金]
        Rate[年化利率]
        Periods[还款期数]
    end
    
    subgraph 利率转换
        RC[AnnualToPeriodRate<br/>日计数约定转换]
        Rate --> |年化| RC
        RC -->|期利率| PeriodRate
    end
    
    subgraph 计划生成
        AP[AnnuityPayment<br/>等额本息每期还款额]
        EP[EqualPrincipalPayment<br/>等额本金每期还款额]
        
        PeriodRate --> AP
        PeriodRate --> EP
        
        AP --> S1[Schedule<br/>Principal + Interest]
        EP --> S2[Schedule<br/>Principal + Interest]
    end
    
    subgraph 费用计算
        F[Fee<br/>Rate × 本金 + Fix]
        S1 --> F
        S2 --> F
    end
    
    subgraph 输出
        Total[TotalPayment<br/>本金 + 利息 + 费用]
    end
    
    F --> Total
```

---

## 数据结构关系

```mermaid
erDiagram
    PRODUCT ||--o{ LOAN : defines
    LOAN ||--o{ LOAN_EXTEND : becomes
    LOAN_EXTEND ||--o{ SCHEDULE : generates
    LOAN_EXTEND ||--o{ REPAYMENT : records
    LOAN_EXTEND ||--o{ OVERDUE_RECORD : tracks
    SCHEDULE ||--o{ FEE : contains
    
    PRODUCT {
        int64 id PK
        string name
        decimal interest
        RepayType repay_type
        PeriodType period_type
        DayCountConv day_count_conv
        RollConvention roll_convention
        int grace_term
        decimal penalty
        decimal default_rate
    }
    
    LOAN {
        int64 id PK
        int64 user_id
        decimal principal
        int total_periods
        int64 product_id FK
        time created_at
        LoanStatus status
    }
    
    LOAN_EXTEND {
        int64 loan_id PK
    }
    
    SCHEDULE {
        int64 id PK
        int64 loan_id FK
        int period
        time due_date
        decimal principal
        decimal interest
        decimal total_payment
        ScheduleStatus status
    }
    
    FEE {
        int64 id PK
        int64 schedule_id FK
        string name
        decimal rate
        decimal fix
        FeeStatus status
    }
    
    REPAYMENT {
        int64 id PK
        int64 loan_id FK
        decimal total_amount
        time repay_at
        RepayStatus status
    }
    
    OVERDUE_RECORD {
        int64 id PK
        int64 loan_id FK
        int period
        int days_over
        decimal penalty_accrued
        decimal penalty_paid
        OverdueStatus status
    }
```

---

## 核心流程时序

```mermaid
sequenceDiagram
    participant U as 用户/业务层
    participant E as Engine
    participant L as Loan
    participant P as Product
    participant S as Schedule
    participant R as Repayment
    
    U->>E: RegisterProduct(product)
    E->>P: 保存产品配置
    
    U->>E: BuildSchedules(loan)
    E->>L: ToLoanExtra()
    L->>P: 获取产品配置
    P-->>L: 返回利率/还款方式等
    L->>S: 生成还款计划<br/>AnnuitySchedule /<br/>EqualPrincipalSchedule
    S-->>L: 返回计划列表
    L-->>E: 返回 LoanExtra
    E-->>U: 返回还款计划
    
    U->>E: Repay(loanExtra, RepayInfo)
    E->>L: 执行还款<br/>NormalRepay / PreRepay
    L->>R: 记录还款事件
    L->>S: 更新计划状态
    R-->>L: 还款记录
    L-->>E: 返回剩余金额
    E-->>U: 返回更新后的LoanExtra
```
