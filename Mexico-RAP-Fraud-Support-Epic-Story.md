# RAP (Recepción Automática de Pagos) — Fraud Support
## Epic / Story 拆解交付物（终版 v3）

> 需求来源：HSBC Mexico — RAP Migration to Platform HUB
> 拆解依据：skill `jira-epic-story-breakdown`
> 状态：**Ready for Jira — 仅剩 2 项 OI 待确认**

---

## ⚠️ 版本演进（记录认知修正过程）

| 版本 | 范围认知 | 工作性质 |
|---|---|---|
| v1 | 4 个 event code 全做 | 平台注册 + market 配置 + 前端（❌ 过度建票） |
| v2 | 仅 `mTCN` | market source/routing 配置 + 前端 |
| **v3（终版）** | **仅 `mTCN`** | **仅前端处理**（Aface 注册 + Mexico market source/routing 均已配置完成） |

**关键结论**：`mTCN` 的 Aface 全局注册**及** Mexico market 的 source/routing 配置**均已完成** → 本需求 **Fraud 侧只需做前端处理**。

---

## 一、需求定性

1. **性质**：**迁移 + 功能扩展类**。RAP（自动收付款）从既有 Mobile Banking 迁移至 **Platform HUB**，并新增功能（支持支付新收款人）。当前 RAP 仅允许支付已通过 Internet Banking 注册的服务商。
2. **可枚举项**：需求表格列出 4 行，但**本需求范围仅 `mTCN`** —— Payment to New Beneficiary - Company (Me to Company), RBWM Only, Mobile。
3. **增强链路**：`mTCN` 需 **BIO（BioCatch）= Y** 和 **TMX（ThreatMetrix）= Y** → 需 complex mapping + profiling → **Journey Epic 必建**。
4. **配置复用状态**：`mTCN` 的 **Aface 全局注册** 与 **Mexico market source/routing** **均已完成** → 本需求**无平台配置工作**。
5. **本需求核心工作**：**前端处理**（Mobile 侧 BIO/TMX 数据采集与上报）。

**场景**：RAP = 收付款（Payment to New Beneficiary），**非 Logon**。DFF 基础字段为支付类（金额、收款人、账号）。

---

## 二、Event Code 归属汇总表

| Event Code | 场景 | 渠道 | BIO | TMX | Aface 注册 | Mexico market 配置 | **本需求工作** |
|---|---|---|---|---|---|---|---|
| **`mTCN`** | Payment to New Beneficiary - Company (Me to Company) (RBWM Only) | Mobile | ✓ | ✓ | ✅ 已完成 | ✅ 已完成 | **仅前端处理** |

**不在本需求范围**：`mTNE`（New Beneficiary Creation）、`mTNE`（Edit Beneficiary）、`TNE`（Edit Beneficiary）—— 需求表格虽有，但本次不处理。

---

## 三、Epic / Story 规划

### 📦 Epic A：RAP `mTCN` Front-End Enablement — Mexico

- **Issue Type**: Epic
- **Parent**: 待 link：`RAP (Recepción Automática de Pagos) - Fraud Support Request for Migration and New Functionalities`（Demand 阶段，按 R6 暂不 link）
- **Labels**: `RAP`, `Mexico`, `Fraud`, `BIO`, `TMX`, `PlatformHUB`, `Migration`, `mTCN`
- **Components**: Mobile App
- **Priority**: High（支持 HSBC Mexico Shift to Affluent 战略）
- **Story Points**: TBC

**Description**: Enable BIO (BioCatch) and TMX (ThreatMetrix) behavioral and device data capture for event code `mTCN` in the Mexico RAP journey, as RAP migrates from legacy Mobile Banking to Platform HUB. The event code is **already registered in Aface and its Mexico market source/routing is already configured**; this request therefore covers **mobile front-end processing only**.

---

#### 📄 Story A-1：Mobile front-end processing for `mTCN` — BIO & TMX data capture

- **Issue Type**: Story
- **Parent**: Epic A
- **Labels**: `RAP`, `Mexico`, `Mobile`, `BIO`, `TMX`, `mTCN`, `FrontEnd`
- **Components**: Mobile App
- **Priority**: High
- **Story Points**: TBC
- **Sprint**: TBC

**Description**:

**AS A** Mobile Banking customer (Mexico, RBWM)
**I WANT** the RAP payment-to-new-beneficiary journey to capture my BIO behavioral data and TMX device data
**SO THAT** Feedzai receives enriched signals to detect fraud on RAP transactions migrated from branch to mobile

**Context / Background**
RAP (Recepción Automática de Pagos) is being migrated from legacy Mobile Banking to Platform HUB. Currently RAP allows paying only services pre-registered via Internet Banking; this initiative adds the ability to pay **new Company beneficiaries**. Event code `mTCN` fires when a Mexico RBWM customer makes such a payment on Mobile.

**Configuration reuse status**:
- `mTCN` Aface global registration: **completed**（复用）
- Mexico market source/routing at Aface: **completed**（复用）
- Therefore: **no platform configuration work is required** — this story covers front-end processing only.

**Event Code 映射表**

| Event Code | 场景 | 渠道 | DFF | BIO (complex mapping) | TMX (profiling) | 备注 |
|---|---|---|---|---|---|---|
| `mTCN` | Payment to New Beneficiary - Company (Me to Company) | Mobile, **RBWM Only** | TBC | ✓ | ✓ | 见 OI-2（RBWM 限定） |

**Scope**
- **In scope**: Mobile 侧 `mTCN` 事件的 BIO/TMX 数据采集与上报
- **Out of scope**: Aface 注册与 market 配置（均已完成）；Platform HUB 迁移本身；其他 event code（不在本需求范围）

**Assumptions & Dependencies**
- [ ] 假设：Aface 注册与 Mexico market 配置**已完成并可复用** —— 已确认
- [ ] 假设：Mobile 前端埋点由 **Mobile team** 实现，Fraud 侧负责配置与验证 —— **待确认职责边界**（见 OI-1）
- [ ] 依赖：Platform HUB 迁移完成（RAP 上线时间）
- [ ] 依赖：BIO / TMX vendor 侧 Mexico 配置就绪

**Acceptance Criteria**（Gherkin）

- GIVEN a Mexico RBWM customer initiates a payment to a new Company beneficiary on Mobile Banking
  WHEN the RAP payment is submitted
  THEN event `mTCN` fires
  AND BIO behavioral data is captured and transmitted
  AND TMX device data is captured and transmitted
  AND the payload reaches DFF via Aface/PAPI with the Mexico source correctly identified

- GIVEN event `mTCN` has fired and data was transmitted
  WHEN the fraud analyst reviews the transaction
  THEN the BIO and TMX signals are visible for that transaction

- GIVEN the integration is deployed to test
  WHEN a tester completes a RAP payment to a new Company beneficiary
  THEN Splunk logs show the `mTCN` payload containing both BIO and TMX data

---

### 📦 Epic B：Testing Support

- **Issue Type**: Epic
- **Parent**: 待 link：`RAP - Fraud Support Request for Migration and New Functionalities`
- **Labels**: `RAP`, `Mexico`, `Testing`, `Splunk`
- **Priority**: Medium
- **Story Points**: TBC

#### 📄 Story B-1：Auto Testing Support — Splunk log evidence for `mTCN`

- **Issue Type**: Story
- **Parent**: Epic B
- **Labels**: `RAP`, `Testing`, `Splunk`, `AutoTestSupport`
- **Priority**: Medium
- **Story Points**: TBC

**Description**:

**AS A** QA / Test engineer
**I WANT** the Fraud team to provide Splunk log screenshots confirming BIO and TMX data flow for `mTCN`
**SO THAT** end-to-end data transmission can be verified before production release

**Context / Background**
After dev configures the integration, the Fraud team provides testing support by supplying Splunk log evidence showing the `mTCN` event payload. Standard ticket per team convention.

**Acceptance Criteria**（Gherkin）
- GIVEN the integration is deployed to the test environment
  WHEN a tester triggers event `mTCN` (Mobile payment to new Company beneficiary, Mexico RBWM)
  THEN Splunk logs show the `mTCN` payload with both BIO and TMX data
  AND screenshots are attached to this ticket as evidence

---

### 📦 Epic C：Journey

- **Issue Type**: Epic
- **Parent**: 待 link：`RAP - Fraud Support Request for Migration and New Functionalities`
- **Labels**: `RAP`, `Mexico`, `Journey`, `BIO`, `TMX`, `mTCN`
- **Priority**: High
- **Story Points**: TBC

**Description**: Journey story for event code `mTCN`, which requires BIO/TMX front-end work. Per the granularity rule: **1 event code = 1 Story**, split by platform/channel dimension.

> ⚠️ **平台拆分**：需求表格中 `mTCN` 标注为 **Mobile**，**未区分 iOS / Android**。按 R4 先建 1 条 "Mobile" 并标 TBC（见 OI-3）。

#### 📄 Story C-1：Journey — `mTCN` (Payment to New Beneficiary - Company) — Mobile

- **Issue Type**: Story
- **Parent**: Epic C
- **Labels**: `RAP`, `Journey`, `mTCN`, `Mobile`, `Mexico`
- **Priority**: High
- **Story Points**: TBC

**Description**:

**AS A** Fraud Operations analyst
**I WANT** to see the full journey of a Mobile payment to a new Company beneficiary in the fraud monitoring view
**SO THAT** I can assess BIO behavioral and TMX device risk signals inline with the transaction

**Context / Background**
The fraud analyst's journey view must display the BIO/TMX signals captured for `mTCN` at the point of the RAP payment, enabling inline risk assessment for the journey migrated from branch to mobile. The journey should follow the existing UK/global template structure for RAP payment journeys.

**Scope**
- **In scope**: Mexico Mobile journey view for `mTCN` displaying BIO + TMX signals
- **Out of scope**: 其他 event code 的 journey（不在本需求范围）

**Assumptions & Dependencies**
- [ ] 依赖：Story A-1 完成（数据采集就绪后 journey 才有信号可展示）
- [ ] 假设：Journey 展示遵循既有 RAP/Logon template —— 需确认

**Acceptance Criteria**（Gherkin）
- GIVEN a Mexico RBWM customer makes a Mobile payment to a new Company beneficiary
  WHEN the fraud analyst opens the journey view for that transaction
  THEN the `mTCN` event is displayed with BIO behavioral signals
  AND TMX device signals are displayed alongside the transaction
  AND the journey structure follows the existing RAP template

---

### 📦 Epic D：Production Release

- **Issue Type**: Epic
- **Status**: **OUT OF SCOPE** — 按团队惯例占位，不由本角色处理（R7）

---

## 四、Open Items（待确认清单）

| # | 问题 | 影响 | 找谁确认 | 优先级 |
|---|---|---|---|---|
| **OI-1** | **BIO/TMX 前端采集的职责边界** —— Mobile 前端埋点由 **Mobile team** 还是 **Fraud 侧**实现？ | 决定 Story A-1 是否为本角色 ticket、如何估点 | 前辈 | 🔴 高 |
| **OI-2** | `mTCN` 标注 **(RBWM Only)** —— 非 RBWM 客户的同类支付走哪个 event code？是否有遗漏？ | 可能存在遗漏的 event code / story | 需求方 | 🟡 中 |
| **OI-3** | Journey 是否需要**再按 iOS / Android 拆分**？（表格只标 Mobile） | 决定 Epic C 下是 1 条还是 2 条 Story | 前辈 | 🟡 中 |
| **OI-4** | 需求**未提及 DFF** —— `mTCN` 是否纳入 DFF？基础交易字段有哪些？ | 决定是否需要额外 DFF mapping 配置 | 需求方 | 🟡 中 |
| **OI-5** | 需求表格列出 4 行但只做 `mTCN` —— 确认其余 3 行由其他 ticket 覆盖，还是本次不涉及 | 便于在 ticket 中解释范围 | 前辈 | 🟢 低 |
| **OI-6** | 表格用 **BIO** 而非 **BC** —— 确认 BIO = BioCatch | 仅术语统一 | 前辈 | 🟢 低 |

---

## 五、Link 计划

- **目标需求 ticket**：`RAP (Recepción Automática de Pagos) - Fraud Support Request for Migration and New Functionalities`（当前 Demand Intake - Triage 阶段）
- **策略**：按 R6，**暂不 link**。待转为正式 Feature ticket 后，将 Epic A/B/C/D 统一 link。
- **原因**：避免需求方误判进度已推进而放慢提供确认。

---

## 六、自检清单核对

| # | 检查项 | 结果 |
|---|---|---|
| 1 | 需求定性做了？ | ✅ 5 条结论 |
| 2 | 每个 Item 的 DFF/BIO/TMX 都标了？ | ✅（DFF 标 TBC → OI-4） |
| 3 | 开发 Story 带映射表？ | ✅ A-1 |
| 4 | Journey Story 1 Item = 1 Story 且分平台？纯 DFF 误建？ | ✅ C-1 单条 |
| 5 | BIO complex mapping、TMX profiling 点明？ | ✅ 映射表列头 |
| 6 | 假设都标 TBC 并进 Open Items？ | ✅ 6 项 |
| 7 | Link 策略符合"默认不 link"？ | ✅ |
| 8 | AC 可验证（非"系统正常工作"）？ | ✅ Gherkin |
| 9 | 调用链完整？ | ✅ 注册与 market 配置均已完成，无需补建 |
| **10** | **Event code 复用状态查了吗？** | ✅ 已查，确认复用，无平台配置票（R9） |

---

## 七、交付物清单（落 Jira 用）

| # | Issue Type | Summary | Parent | Story Points |
|---|---|---|---|---|
| 0 | Demand（既有）| RAP - Fraud Support Request for Migration and New Functionalities | — | — |
| 1 | Epic | RAP `mTCN` Front-End Enablement — Mexico | 待 link | TBC |
| 2 | Story | Mobile front-end processing for `mTCN` — BIO & TMX data capture | Epic 1 | TBC |
| 3 | Epic | Testing Support — RAP Mexico | 待 link | TBC |
| 4 | Story | Auto Testing Support — Splunk log evidence for `mTCN` | Epic 3 | TBC |
| 5 | Epic | Journey — RAP `mTCN` Mexico | 待 link | TBC |
| 6 | Story | Journey — `mTCN` (Payment to New Beneficiary - Company) — Mobile | Epic 5 | TBC |
| 7 | Epic | Production Release — RAP Mexico | 待 link | — （out of scope）|
