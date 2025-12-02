# 自动报账系统 - 功能列表 (Mermaid图表版)

## 1. 功能模块结构图

```mermaid
mindmap
  root((自动报账系统))
    报账规则配置
      规则基本信息配置
        公司(非必填)
        部门(非必填)
        单据类型(必填)
        科目(必填)
        是否查询单据结果
      科目分录配置
        分录基本信息
          分录号
          借贷方向
          科目
          币种
          汇率
        辅助账配置
          是否需要辅助账
          辅助账科目
        现金流配置
          是否需要现金流
          现金流标记
          项目
      规则管理
        规则列表
        新增/编辑/删除
        规则校验
        启用/禁用
    报账数据查询
      查询条件设置
        基础查询条件
        分录信息查询
        查询操作
      查询结果展示
        结果列表
        结果统计
        结果操作
      数据导出
        Excel导出
        导出模板
      高级功能
        查询历史
        数据权限
```

## 2. 报账规则配置 - 字段结构表

```mermaid
flowchart TD
    A[报账规则配置] --> B[规则基本信息]
    A --> C[科目分录配置]
    
    B --> B1[公司<br/>非必填]
    B --> B2[部门<br/>非必填]
    B --> B3[单据类型<br/>必填]
    B --> B4[科目<br/>必填]
    B --> B5[是否查询单据结果]
    
    C --> C1[分录基本信息]
    C --> C2[辅助账配置]
    C --> C3[现金流配置]
    
    C1 --> C1A[分录号]
    C1 --> C1B[借贷方向<br/>必填]
    C1 --> C1C[科目<br/>必填]
    C1 --> C1D[币种]
    C1 --> C1E[汇率]
    
    C2 --> C2A{是否需要辅助账}
    C2A -->|是| C2B[辅助账科目<br/>必填]
    
    C3 --> C3A{是否需要现金流}
    C3A -->|是| C3B[现金流标记<br/>必填]
    C3A -->|是| C3C[项目<br/>必填]
```

## 3. 报账数据查询 - 查询条件结构

```mermaid
flowchart LR
    A[报账数据查询] --> B[基础查询条件]
    A --> C[分录信息查询条件]
    A --> D[查询操作]
    
    B --> B1[单据类型]
    B --> B2[单据号]
    B --> B3[公司]
    B --> B4[部门]
    B --> B5[凭证号]
    B --> B6[日期]
    B --> B7[状态]
    B --> B8[金额]
    
    C --> C1[分录号]
    C --> C2[借贷方向]
    C --> C3[科目]
    C --> C4[币种]
    C --> C5[辅助账科目]
    C --> C6[现金流标记]
    C --> C7[项目]
    
    D --> D1[查询]
    D --> D2[重置]
    D --> D3[保存查询条件]
```

## 4. 数据表结构 - ER图

```mermaid
erDiagram
    ACCOUNTING_RULE ||--o{ RULE_ENTRY : "contains"
    
    ACCOUNTING_RULE {
        int rule_id PK
        string company
        string department
        string document_type
        string subject
        boolean query_result
        timestamp create_time
        string creator
        timestamp update_time
        string updater
        string status
    }
    
    RULE_ENTRY {
        int entry_id PK
        int rule_id FK
        string entry_no
        string direction
        string subject
        string currency
        decimal exchange_rate
        boolean need_aux_account
        string aux_subject
        boolean need_cash_flow
        string cash_flow_mark
        string project
        int entry_order
        timestamp create_time
        timestamp update_time
    }
    
    DOCUMENT_INFO ||--o{ DOCUMENT_ENTRY : "contains"
    
    DOCUMENT_INFO {
        int document_id PK
        string document_type
        string document_no
        string company
        string department
        string voucher_no
        date document_date
        string status
        decimal original_amount
        decimal local_amount
        timestamp create_time
        string creator
    }
    
    DOCUMENT_ENTRY {
        int entry_id PK
        int document_id FK
        string entry_no
        string direction
        string subject
        string currency
        decimal exchange_rate
        decimal original_amount
        decimal local_amount
        string aux_subject
        string cash_flow_mark
        string project
    }
```

**字段说明：**
- PK = 主键 (Primary Key)
- FK = 外键 (Foreign Key)

**表名说明：**
- ACCOUNTING_RULE = 报账规则表
- RULE_ENTRY = 科目分录表
- DOCUMENT_INFO = 单据基本信息表
- DOCUMENT_ENTRY = 单据分录信息表

**关系说明：**
- 报账规则表包含多个科目分录（一对多关系）
- 单据基本信息表包含多个单据分录信息（一对多关系）

## 5. 报账规则配置 - 功能流程图

```mermaid
flowchart TD
    Start([开始]) --> A[进入规则配置页面]
    A --> B{选择操作}
    
    B -->|新增规则| C[填写规则基本信息]
    B -->|编辑规则| D[选择要编辑的规则]
    B -->|查看规则| E[查看规则详情]
    B -->|删除规则| F[选择要删除的规则]
    
    C --> C1[填写公司/部门]
    C1 --> C2[选择单据类型 必填]
    C2 --> C3[选择科目 必填]
    C3 --> C4[设置是否查询单据结果]
    C4 --> C5[添加科目分录]
    
    C5 --> C5A[填写分录号]
    C5A --> C5B[选择借贷方向 必填]
    C5B --> C5C[选择科目 必填]
    C5C --> C5D[选择币种]
    C5D --> C5E[输入汇率]
    C5E --> C5F{是否需要辅助账}
    C5F -->|是| C5G[选择辅助账科目 必填]
    C5F -->|否| C5H{是否需要现金流}
    C5G --> C5H
    C5H -->|是| C5I[选择现金流标记 必填]
    C5I --> C5J[选择项目 必填]
    C5H -->|否| C5K[保存分录]
    C5J --> C5K
    C5K --> C5L{是否继续添加分录}
    C5L -->|是| C5
    C5L -->|否| C6[规则校验]
    
    C6 --> C6A{校验通过?}
    C6A -->|否| C6B[显示错误信息]
    C6B --> C5
    C6A -->|是| C7[保存规则]
    
    D --> C
    E --> End([结束])
    F --> F1[确认删除]
    F1 --> F2[删除规则]
    F2 --> End
    C7 --> End
```

## 6. 报账数据查询 - 功能流程图

```mermaid
flowchart TD
    Start([开始]) --> A[进入数据查询页面]
    A --> B[设置查询条件]
    
    B --> B1[基础查询条件]
    B --> B2[分录信息查询条件]
    
    B1 --> B1A[选择单据类型]
    B1 --> B1B[输入单据号]
    B1 --> B1C[选择公司]
    B1 --> B1D[选择部门]
    B1 --> B1E[输入凭证号]
    B1 --> B1F[选择日期范围]
    B1 --> B1G[选择状态]
    B1 --> B1H[输入金额范围]
    
    B2 --> B2A[输入分录号]
    B2 --> B2B[选择借贷方向]
    B2 --> B2C[选择科目]
    B2 --> B2D[选择币种]
    B2 --> B2E[选择辅助账科目]
    B2 --> B2F[选择现金流标记]
    B2 --> B2G[选择项目]
    
    B1A & B1B & B1C & B1D & B1E & B1F & B1G & B1H & B2A & B2B & B2C & B2D & B2E & B2F & B2G --> C{选择操作}
    
    C -->|查询| D[执行查询]
    C -->|重置| E[清空所有条件]
    C -->|保存查询条件| F[保存为模板]
    
    E --> B
    F --> G[输入模板名称]
    G --> H[保存成功]
    H --> B
    
    D --> D1[显示查询结果]
    D1 --> D2[结果列表展示]
    D2 --> D3[结果统计]
    D3 --> I{选择操作}
    
    I -->|查看详情| J[展开分录详情]
    I -->|导出Excel| K[选择导出选项]
    I -->|刷新| D
    
    J --> J1[显示完整分录信息]
    J1 --> I
    
    K --> K1[选择导出范围]
    K1 --> K2[选择导出字段]
    K2 --> K3[选择导出模板]
    K3 --> K4[生成Excel文件]
    K4 --> K5[下载文件]
    K5 --> End([结束])
    
    I -->|返回| B
```

## 7. 功能优先级矩阵

```mermaid
flowchart TB
    subgraph Q1["第一象限：重要且紧急 (P0)"]
        Q1A[规则基本信息配置]
        Q1B[科目分录配置]
        Q1C[基础查询条件设置]
        Q1D[查询结果展示]
    end
    
    subgraph Q2["第二象限：紧急但不重要"]
        Q2A[规则列表和基本操作]
        Q2B[规则校验]
        Q2C[Excel导出功能]
    end
    
    subgraph Q3["第三象限：不重要不紧急 (P2)"]
        Q3A[复杂条件组合查询]
        Q3B[查询结果统计分析]
        Q3C[数据权限精细控制]
    end
    
    subgraph Q4["第四象限：重要但不紧急 (P1)"]
        Q4A[规则复制功能]
        Q4B[规则启用/禁用]
        Q4C[规则详情查看]
        Q4D[查询条件保存]
        Q4E[导出模板管理]
        Q4F[查询历史记录]
    end
    
    style Q1 fill:#ffcccc
    style Q1A fill:#ff9999
    style Q1B fill:#ff9999
    style Q1C fill:#ff9999
    style Q1D fill:#ff9999
    style Q2 fill:#ffffcc
    style Q2A fill:#ffff99
    style Q2B fill:#ffff99
    style Q2C fill:#ffff99
    style Q3 fill:#ccccff
    style Q3A fill:#9999ff
    style Q3B fill:#9999ff
    style Q3C fill:#9999ff
    style Q4 fill:#ccffcc
    style Q4A fill:#99ff99
    style Q4B fill:#99ff99
    style Q4C fill:#99ff99
    style Q4D fill:#99ff99
    style Q4E fill:#99ff99
    style Q4F fill:#99ff99
```

**说明：**
- **第一象限 (P0)**：重要且紧急的核心功能，必须优先实现
- **第二象限**：紧急但不重要的功能
- **第三象限 (P2)**：不重要不紧急的增强功能，可选实现
- **第四象限 (P1)**：重要但不紧急的功能，建议实现

## 8. 报账规则配置 - 字段详细表

### 8.1 规则基本信息字段表

```mermaid
graph LR
    subgraph 规则基本信息
        A1[字段名] --> A2[字段类型] --> A3[是否必填] --> A4[说明]
    end
    
    B1[公司] --> B2[下拉选择] --> B3[否] --> B4[支持多选/搜索]
    C1[部门] --> C2[下拉选择] --> C3[否] --> C4[支持多选/搜索]
    D1[单据类型] --> D2[下拉选择] --> D3[是] --> D4[支持自定义类型]
    E1[科目] --> E2[下拉选择] --> E3[是] --> E4[树形结构/搜索]
    F1[是否查询单据结果] --> F2[开关/复选框] --> F3[否] --> F4[默认值设置]
```

### 8.2 科目分录字段表

```mermaid
graph TB
    subgraph 分录基本信息
        A[分录号<br/>string<br/>必填] 
        B[借贷方向<br/>enum<br/>必填]
        C[科目<br/>string<br/>必填]
        D[币种<br/>string<br/>可选]
        E[汇率<br/>decimal<br/>可选]
    end
    
    subgraph 辅助账配置
        F{是否需要辅助账<br/>boolean}
        F -->|是| G[辅助账科目<br/>string<br/>必填]
    end
    
    subgraph 现金流配置
        H{是否需要现金流<br/>boolean}
        H -->|是| I[现金流标记<br/>string<br/>必填]
        H -->|是| J[项目<br/>string<br/>必填]
    end
```

## 9. 报账数据查询 - 导出字段表

```mermaid
flowchart LR
    A[Excel导出] --> B[单据基本信息]
    A --> C[分录详细信息]
    
    B --> B1[单据类型]
    B --> B2[单据号]
    B --> B3[公司]
    B --> B4[部门]
    B --> B5[凭证号]
    B --> B6[日期]
    B --> B7[状态]
    B --> B8[原币金额]
    B --> B9[本币金额]
    
    C --> C1[分录号]
    C --> C2[借贷方向]
    C --> C3[科目编码]
    C --> C4[科目名称]
    C --> C5[币种]
    C --> C6[汇率]
    C --> C7[原币金额]
    C --> C8[本币金额]
    C --> C9[辅助账科目]
    C --> C10[现金流标记]
    C --> C11[项目]
```

## 10. 系统功能模块关系图

```mermaid
graph TB
    subgraph 报账规则配置模块
        A1[规则基本信息配置]
        A2[科目分录配置]
        A3[规则管理功能]
        A1 --> A2
        A2 --> A3
    end
    
    subgraph 报账数据查询模块
        B1[查询条件设置]
        B2[查询结果展示]
        B3[数据导出功能]
        B1 --> B2
        B2 --> B3
    end
    
    A3 -.应用规则.-> B1
    B2 -.查询数据.-> A1
    
    style A1 fill:#e1f5ff
    style A2 fill:#e1f5ff
    style A3 fill:#e1f5ff
    style B1 fill:#fff4e1
    style B2 fill:#fff4e1
    style B3 fill:#fff4e1
```

---

## 表格说明

以上Mermaid图表展示了：

1. **功能模块结构图** - 使用思维导图展示整体功能结构
2. **字段结构图** - 使用流程图展示字段层级关系
3. **ER图** - 展示数据库表结构和关系
4. **功能流程图** - 展示用户操作流程
5. **优先级矩阵** - 展示功能优先级分布
6. **字段详细表** - 展示字段类型和约束
7. **导出字段表** - 展示Excel导出包含的字段
8. **模块关系图** - 展示模块间的关联关系

这些图表可以帮助开发团队更好地理解系统架构和功能设计。

