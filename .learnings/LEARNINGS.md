# LEARNINGS.md

## [LRN-20260312-001] correction

**Logged**: 2026-03-12T05:12:00+08:00
**Priority**: high
**Status**: in_progress
**Area**: docs

### Summary
FW系列需求（FW-001~FW-008）缺少关键技术评审字段

### Details
分析多维表格发现：
- 8个FW系列需求全部标记为"已定义"状态
- 但缺少：技术可行性评估、预估工时、评审意见
- FW-003 标记为风险项，但未说明具体风险点
- 需求描述较粗糙，缺少验收标准（Acceptance Criteria）

### Suggested Action
1. 通知 architect-agent 补充技术评审（待处理）
2. ✅ 补充每个需求的验收标准（已完成 2026-03-12）
3. ✅ 明确 FW-003 的风险标记（已完成）

### Metadata
- Source: self_analysis
- Related Files: MEMORY.md, specs/requirements.json
- Tags: requirements, technical_review, fw_series

---

## [LRN-20260312-002] best_practice

**Logged**: 2026-03-12T05:12:00+08:00
**Priority**: medium
**Status**: pending
**Area**: docs

### Summary
OPT系列需求停滞在"已定义"状态，未推进到"已评审"

### Details
15个OPT需求全部：
- 状态 = 已定义
- 有技术评审内容（评审人、评审意见、预估工时）
- 但状态未更新为"已评审"

### Suggested Action
1. 确认状态流转规则：已定义 → 已评审 的触发条件
2. 更新 MEMORY.md 中的状态定义
3. 将已完成评审的需求状态更新为"已评审"

### Metadata
- Source: self_analysis
- Related Files: MEMORY.md
- Tags: workflow, status, opt_series

---

## [LRN-20260312-003] knowledge_gap

**Logged**: 2026-03-12T05:12:00+08:00
**Priority**: low
**Status**: pending
**Area**: docs

### Summary
发现1条空记录（recvcZKODHoWR8），需确认是否需要清理

### Details
多维表格中存在一条记录：
- 只有评审人字段（王帅）
- 其他字段均为空
- 创建时间：2026-03-05

### Suggested Action
确认是否为误创建，若确认无用则删除

### Metadata
- Source: self_analysis
- Related Files: 多维表格
- Tags: data_quality
