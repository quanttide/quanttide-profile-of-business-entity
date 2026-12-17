# CHANGELOG

## [Unreleased]

### 新增

- `qtclass/big-data-practice.md`：量潮课堂大数据导论实践课任务书（CPP 背景、对象存储/ClickHouse/Python 技术栈、指数算法、验收与开发规范），自 quanttide-course 领域 gallery 迁入

## [0.2.1] - 2026-12-15

### 新增

- `qtclass/production-internship.md`：生产实习课程档案——课程意图与四周计划，自 context 归位
- `qtdata/market-management/`：营销管理类别的麦肯锡营销案例配方——`mckinsey.md` 写需求与配方全文（目标、本单接入、步骤、验收标准、输入与交付五列），`mckinsey.json` 是这条配方在上架载荷里的样子（与线上逐键同形）
- `qtdata/economic-modelling/`：经济建模类别的 PSID 变量可用性采集配方——`psid.md` 写需求与配方说明（输入两项、交付十列、数据流四步、验收五关），`psid.json` 是配方唯一定义：方案四段（目标、槽位、本单接入、步骤）与契约（输入、交付列、验收五关）合在同一份，不再按上下架两端各存一半
- `qtclass/vibe-coding/onboarding.md`：开课导览页——报名之后的下一步（导览视频、开课准备、本期节点、答疑渠道）
- `qtclass/vibe-coding/videos/index.mp4`：AI 编程教学视频——把官网内容做成 PPT 样式

### 变更

- `qtclass/vibe-coding.md` 改为 `qtclass/vibe-coding/enrollment.md`：招生公告收进同主题目录，与班级材料同处
- `qtclass/vibe-creating-free.md` 改名为 `qtclass/vibe-creating.md`、`qtclass/vibe-working-free.md` 改名为 `qtclass/vibe-working.md`：文件名去掉 free
- `qtdata/` 目录约定定下：每个文件夹是一个类别，每个文件是一条数据配方，同名 `.md` 是人读版、`.json` 是上架载荷

## [0.2.0] - 2026-12-01

### 新增

- `qtclass/vibe-coding.md`：AI 编程班招生公告——课程内容与来源、班级时间表、服务与价格、报名方式
- `qtclass/vibe-creating-free.md`：AI 创意班免费学员招募——从文字到图像的四步实践，交成品申请
- `qtclass/vibe-working-free.md`：AI 办公班免费学员招募——以总裁视角查运营，交付任职简报
- `qtcloud/qtcloud-market.md`：量潮营销云业务档案——四区结构（画像、内容、渠道、活动）、先做头脑不做手、三线共用一套结构、站点两面
- `qtconsult/README.md`：量潮咨询档案入口
- `qtcloud/README.md`：板块占位

### 变更

- qtclass 档案按班次重整：只保留三份班次材料，合作方式、教学细节、实训学习等中间稿撤出；课程体系与两篇课程文档归入 gallery 与 history
- qtdata 项目档案迁出：化妆品检测报告、服装厂问卷、ghtorrent、GitHub 活跃面板、司法文书、SEC 信贷协议、SEC 信贷清洗、USPTO 实体匹配八个项目迁至私有仓 `quanttide-tech/qtdata-private` 的 `data/profile`，并从本仓 git 历史中清除
- 营销云站点域名补全 `quanttide.com` 后缀

### 删除

- 已迁移或过时的 qtclass 数据：courses.json、project/zstu-big-data.md、business/quotation.md
- qtdata/business/quotation.md：数据服务报价档案迁出
- 空档案：`qtdata/datasets.json`、`qtcloud/resources.json`
- `qtconsult/self/`：自我客户档案占位移除

## [0.1.6] - 2026-08-31

### 新增

- 氛围编程实践课时 1 任务书（qtclass/course/vibe-coding/）

### 变更

- brand/ 迁移至独立仓库 quanttide-profile-of-brand-management（CC-BY-4.0）
- custom/persona.md 迁移至教程仓库（tutorial/qtdata/persona.md）
- connect、learn、product、delib、execute、knowl 归档至 data/archive/profile/
- business/quotation.md 归档至 data/archive/profile/business/

### 删除

- 删除 code、agent、human、mr、infra、enterpr、custom、qtconsult 目录
- 删除 iam/feishu.md、asset/quality.json、qtrecurit/criteria.json、course/ceo_assistant_bootcamp.md

## [0.1.5] - 2026-06-18

### 新增

- 全业务域配置数据：employees.json、departments.json、courses.json、resources.json、projects.json、datasets.json、interviews.json、resumes.json
- positions.json：岗位定义数据
- auth/users.json：用户认证数据
- .gitignore：排除构建和 IDE 产物

### 变更

- 笔试题统一归入 qtrecurit/questions/ 文件夹
- hr/ 目录更名为 human/
- 运行时认证数据移出版本控制
- 规则文档从 human/ 移至 connect/

## [0.1.4] - 2026-03-28

### 新增

- AGENTS.md、CONTRIBUTING.md、ROADMAP.md：项目管理与协作文档体系
- 招聘考核文档：HR 经理、销售经理、数据工程师、商务拓展、课程助教、项目经理岗位笔试题及邮件模板
- 报价档案：含人员分级、价格表、客户类型、溢价让利规则、审批层级
- 课程文档：量潮课堂大数据导论实践课
- 客户画像与交付清单
- GitHub 组织关系梳理文档

### 变更

- delib/ 目录重构：分拆议事档案、执行记录等子目录
- 许可证切换至 CC-BY-4.0
- 移入 founder 仓库中的招聘考核题和邮件模板

## [0.1.3] - 2026-03-05

### 新增

- 新增 mr/share/license.md：许可分享文档

## [0.1.2] - 2026-03-04

### 新增

- 新增 _config.yml：Jupyter Book 配置
- 新增 _toc.yml：目录结构（业务/职能分类）
- 新增 AGENTS.md：Agent 工作指南

### 变更

- 更新 connect/asset.md 版本信息

## [0.1.1] - 2026-03-04

### 变更

- 重构 delib/ 目录结构
- 重构 execute/ 目录结构
- 删除 delib/asset、delib/default、delib/public 目录
- 新增 delib/bylaw、delib/issue 目录
- 新增 execute/qtclass、execute/learn 目录

## [0.1.0] - 2026-03-03

### 新增

大规模目录重构，新增多个工作区模块。

- 新增 agent/：智能体工程
- 新增 brand/：品牌管理
- 新增 code/：编程
- 新增 delib/：议事
- 新增 enterpr/：企业
- 新增 execute/：执行
- 新增 hr/：人力资源
- 新增 iam/：身份与访问管理
- 新增 learn/：学习
- 新增 mr/：市场研究
- 新增 product/：产品
- 新增 qtclass/：量潮课堂（培训品牌）
- 新增 qtdata/：量潮数据（数据品牌）
- 新增 scm/：供应链
