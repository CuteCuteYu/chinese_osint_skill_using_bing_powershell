---
name: chinese-osint-search
description: 中国网络OSINT搜索工具 - 使用websearch进行中国公开信息收集。当用户需要搜索中国公司、人物、政府记录、采购信息、法律案件等公开信息时使用此skill。支持使用中文关键词、查询转换词和Bing搜索语法来发现中国互联网上的公开记录和信息。
---

# 中国网络 OSINT 搜索

使用 websearch 进行中国网络开源情报（OSINT）收集的实用工具。

## 核心原则

1. **使用源生态系统的语言**：使用中文关键词和术语进行搜索
2. **搜索公式**：`"[目标]" [中文转换词] site:[域名] filetype:[扩展名]`
3. **从搜索引擎到主要门户**：先用搜索引擎发现，再验证官方记录
4. **保持原始中文文本**：记录原始中文并提供英文翻译
5. **视搜索结果为线索**：重要声明需要验证

## 工作流程

### 步骤 1：确定目标的中文名称

搜索目标的规范中文名称和相关标识符：

**查询关键词：**
- `中文名` - Chinese name
- `英文名` - English name  
- `全称` - full name
- `简称` - abbreviation
- `曾用名` - former name
- `官网` - official website
- `统一社会信用代码` - Unified Social Credit Identifier

### 步骤 2：构建别名矩阵

收集以下信息：
- 完整的注册中文名称
- 官方英文名称
- 简体和繁体中文形式
- 曾用名
- 缩写和品牌名称
- 统一社会信用代码
- 股票代码
- 官方域名和 ICP 备案号
- 注册地址
- 法定代表人

### 步骤 3：使用 Web Search 搜索

使用中文关键词直接搜索：

```text
搜索词示例：[目标公司全称] 中标公告
```

### 步骤 4：添加中文转换词

根据搜索目标类型添加相应的中文关键词：

**公司和所有权：**
- `股东` - shareholder
- `法定代表人` - legal representative
- `实际控制人` - actual controller
- `股权结构` - equity structure
- `注册资本` - registered capital
- `经营范围` - business scope
- `变更记录` - change history

**采购和合同：**
- `招标公告` - tender notice
- `中标公告` - award notice
- `采购合同` - procurement contract
- `项目编号` - project number

**法律和执行：**
- `判决书` - judgment
- `裁定书` - ruling
- `案号` - case number
- `被执行人` - subject to enforcement
- `失信被执行人` - dishonest judgment debtor

**政府记录：**
- `公示` - public notice
- `公告` - announcement
- `行政处罚` - administrative penalty
- `批复` - official approval

**人物信息：**
- `简历` - résumé/biography
- `个人简介` - personal profile
- `现任` - currently serves as
- `曾任` - formerly served as

**文档和报告：**
- `年度报告` - annual report
- `白皮书` - white paper
- `社会责任报告` - CSR report
- `审计报告` - audit report

### 步骤 5：限制搜索范围

使用 Bing 搜索操作符：

```text
site:[域名]          - 限制在特定域名
filetype:[扩展名]     - 限制文件类型
intitle:[关键词]      - 关键词在标题中
"确切短语"            - 精确匹配
-排除词              - 排除特定词汇
```

**常用域名限制：**
- `site:gov.cn` - 中国政府域名
- `site:edu.cn` - 中国教育域名
- `site:ccgp.gov.cn` - 中国政府采购网
- `site:ggzy.gov.cn` - 全国公共资源交易平台
- `site:cninfo.com.cn` - 上市公司披露
- `site:court.gov.cn` - 法院域名

### 步骤 6：验证和记录

对于重要发现：
1. 记录确切的查询词
2. 保存结果 URL
3. 记录发布者和发布日期
4. 保存原始中文文本
5. 提供英文翻译
6. 评估置信度
7. 标注需要额外验证的内容

## 常用搜索模板

### 公司信息收集

```text
# 查找公司基本信息
"[目标公司全称] 法定代表人"

# 查找股东信息
"[目标公司全称] 股东"

# 查找采购记录
"[目标公司全称] 中标公告 site:ccgp.gov.cn"

# 查找行政处罚
"[目标公司全称] 行政处罚 site:gov.cn"

# 查找年度报告
"[目标公司全称] 年度报告 filetype:pdf"
```

### 人物信息收集

```text
# 查找简历
"[目标人物姓名] 简历"

# 查找现任职位
"[目标人物姓名] 现任 site:gov.cn"

# 查找学术背景
"[目标人物姓名] 毕业 site:edu.cn"

# 查找与公司的关联
"[目标人物姓名] [目标公司全称]"
```

### 法律信息收集

```text
# 查找案件
"[目标公司全称] 判决书"

# 查找执行记录
"[目标公司全称] 被执行人"

# 查找案号
"[案号]"
```

### 技术信息收集

```text
# 查找ICP备案
"[目标域名] ICP备案"

# 查找软件著作权
"[目标公司全称] 软件著作权"

# 查找招聘信息（了解技术栈）
"[目标公司全称] 招聘 Java"
```

## 状态词汇解读

注意区分表示不同状态的词汇：

| 中文词 | 含义 |
|---|---|
| `拟` | proposed/intends to - 计划中的，未完成 |
| `征求意见稿` | draft for public comment - 草案，非最终 |
| `草案` | draft - 草案版本 |
| `试行` | trial implementation - 试行 |
| `暂行` | interim - 临时/暂行 |
| `废止` | repealed - 已废止 |
| `涉嫌` | suspected/alleged - 涉嫌，非认定 |
| `立案调查` | investigation opened - 立案调查，非最终结果 |
| `中标候选人` | winning-bid candidate - 候选人，非最终中标 |

## 常见陷阱

1. **法定代表人 ≠ 所有者/CEO**：法定代表人是法律上的授权代表，不一定是实际控制人
2. **注册资本 ≠ 实缴资本**：注册资本是法律注册的资本，不一定已缴纳
3. **中标公告 ≠ 已完成合同**：中标只表示赢得招标，不代表合同已履行
4. **战略合作 ≠ 有约束力**：战略合作可能是非约束性的谅解备忘录
5. **行政处罚 ≠ 刑事判决**：行政处罚和刑事判决是不同的法律程序

## 验证层级

1. **主要官方记录**：注册处、法院文档、采购通知、交易所披露
2. **直接实体来源**：官方网站、验证的账户、年度报告
3. **独立专业来源**：新闻编辑室、学术研究、行业出版物
4. **聚合商**：商业数据平台、抓取的网站
5. **用户生成内容**：论坛、社交帖子（需要验证）

## 使用示例

**场景：研究一家中国公司**

```text
# 步骤1：查找规范名称
"公司简称 中文名"

# 步骤2：查找注册信息
"[公司全称] 统一社会信用代码"

# 步骤3：查找采购记录
"[公司全称] 中标公告 site:ccgp.gov.cn filetype:pdf"

# 步骤4：查找法律记录
"[公司全称] 行政处罚 site:gov.cn"

# 步骤5：查找关联关系
"[公司全称] 子公司"
```

## 重要提醒

- 仅使用故意公开的信息
- 不要绕过访问控制或 CAPTCHA
- 尊重版权和重新分发限制
- 记录访问限制对研究完整性的影响
- 明确陈述不确定性
- 保留原始中文文本并提供英文翻译
- 将搜索结果视为线索，重要声明需要验证

## 官方高价值来源

- **国家企业信用信息公示系统**：gsxt.gov.cn
- **中国政府采购网**：ccgp.gov.cn
- **全国公共资源交易平台**：ggzy.gov.cn
- **中国裁判文书网**：wenshu.court.gov.cn
- **工业和信息化部ICP备案**：beian.miit.gov.cn
- **巨潮资讯网**（上市公司披露）：cninfo.com.cn
