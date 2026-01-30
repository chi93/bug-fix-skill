# Root Cause Analysis: [BUG_DESCRIPTION]

**Bug ID:** #[NUMBER]
**Analyst:** [NAME]
**Date:** [DATE]
**Severity:** [CRITICAL / HIGH / MEDIUM / LOW]

---

## Executive Summary

[2-3 sentence summary of the bug, root cause, and impact]

---

## Problem Statement

### What Happened
[Detailed description of the bug and its symptoms]

### When It Happened
- **First Occurrence:** [DATE/TIME]
- **Last Occurrence:** [DATE/TIME]
- **Frequency:** [DESCRIPTION]

### Who Was Affected
- **User Count:** [NUMBER or PERCENTAGE]
- **User Segments:** [DESCRIPTION]
- **Geographic Distribution:** [IF RELEVANT]

### Business Impact
- **Revenue Impact:** [IF APPLICABLE]
- **User Experience Impact:** [DESCRIPTION]
- **Operational Impact:** [DESCRIPTION]

---

## Timeline

| Time | Event | Action Taken |
|------|-------|--------------|
| [TIME] | [EVENT] | [ACTION] |
| [TIME] | [EVENT] | [ACTION] |
| [TIME] | [EVENT] | [ACTION] |

---

## Investigation Process

### Initial Hypothesis
[What we initially thought was causing the bug]

### Investigation Steps
1. **[STEP_1]**
   - Method: [DESCRIPTION]
   - Finding: [RESULT]

2. **[STEP_2]**
   - Method: [DESCRIPTION]
   - Finding: [RESULT]

3. **[STEP_3]**
   - Method: [DESCRIPTION]
   - Finding: [RESULT]

### Evidence Collected
- **Logs:** [DESCRIPTION]
- **Metrics:** [DESCRIPTION]
- **User Reports:** [DESCRIPTION]
- **Code Analysis:** [DESCRIPTION]

---

## Root Cause

### Primary Cause
**Category:** [Logic Error / State Management / Data Issue / Integration Issue / Configuration / Infrastructure / Other]

**Description:**
[Detailed explanation of the root cause]

**Location:** `[FILE_PATH]:[LINE_NUMBER]`

**Code Snippet:**
```[LANGUAGE]
[PROBLEMATIC_CODE]
```

**Why This Caused the Bug:**
[Explanation of the causal chain]

### Contributing Factors

#### Factor 1: [DESCRIPTION]
- **Type:** [Technical / Process / Human]
- **Impact:** [HIGH / MEDIUM / LOW]
- **Explanation:** [DESCRIPTION]

#### Factor 2: [DESCRIPTION]
- **Type:** [Technical / Process / Human]
- **Impact:** [HIGH / MEDIUM / LOW]
- **Explanation:** [DESCRIPTION]

---

## Why It Wasn't Caught Earlier

### Testing Gaps
- [ ] Missing test coverage
- [ ] Inadequate test scenarios
- [ ] Test environment differences
- **Details:** [DESCRIPTION]

### Code Review Gaps
- [ ] Missed during code review
- [ ] Insufficient review depth
- [ ] Reviewer unfamiliar with area
- **Details:** [DESCRIPTION]

### Monitoring Gaps
- [ ] No monitoring for this scenario
- [ ] Alerts not configured
- [ ] Metrics not tracked
- **Details:** [DESCRIPTION]

---

## The Five Whys

1. **Why did [SYMPTOM] occur?**
   - Because [REASON_1]

2. **Why did [REASON_1] happen?**
   - Because [REASON_2]

3. **Why did [REASON_2] happen?**
   - Because [REASON_3]

4. **Why did [REASON_3] happen?**
   - Because [REASON_4]

5. **Why did [REASON_4] happen?**
   - Because [ROOT_CAUSE]

**Root Cause:** [FINAL_ROOT_CAUSE]

---

## Impact Analysis

### Technical Impact
- **Systems Affected:** [LIST]
- **Data Integrity:** [AFFECTED / NOT AFFECTED]
- **Performance Impact:** [DESCRIPTION]

### User Impact
- **User Experience:** [DESCRIPTION]
- **Data Loss:** [YES/NO - DESCRIPTION]
- **Security Impact:** [YES/NO - DESCRIPTION]

### Business Impact
- **Revenue:** [IMPACT]
- **Reputation:** [IMPACT]
- **SLA Violations:** [YES/NO]

---

## Corrective Actions

### Immediate Fix
**Action:** [DESCRIPTION]
**Implemented:** [DATE]
**Verified:** [DATE]

### Short-term Actions (1-2 weeks)
1. **[ACTION_1]**
   - Owner: [NAME]
   - Due Date: [DATE]
   - Status: [NOT STARTED / IN PROGRESS / COMPLETE]

2. **[ACTION_2]**
   - Owner: [NAME]
   - Due Date: [DATE]
   - Status: [NOT STARTED / IN PROGRESS / COMPLETE]

### Long-term Actions (1-3 months)
1. **[ACTION_1]**
   - Owner: [NAME]
   - Due Date: [DATE]
   - Status: [NOT STARTED / IN PROGRESS / COMPLETE]

2. **[ACTION_2]**
   - Owner: [NAME]
   - Due Date: [DATE]
   - Status: [NOT STARTED / IN PROGRESS / COMPLETE]

---

## Prevention Measures

### Process Improvements
1. **[IMPROVEMENT_1]**
   - Description: [DETAILS]
   - Expected Impact: [DESCRIPTION]

2. **[IMPROVEMENT_2]**
   - Description: [DETAILS]
   - Expected Impact: [DESCRIPTION]

### Technical Improvements
1. **[IMPROVEMENT_1]**
   - Description: [DETAILS]
   - Expected Impact: [DESCRIPTION]

2. **[IMPROVEMENT_2]**
   - Description: [DETAILS]
   - Expected Impact: [DESCRIPTION]

### Monitoring Improvements
1. **[IMPROVEMENT_1]**
   - Metric: [DESCRIPTION]
   - Alert Threshold: [VALUE]

2. **[IMPROVEMENT_2]**
   - Metric: [DESCRIPTION]
   - Alert Threshold: [VALUE]

---

## Lessons Learned

### What Worked Well
- [LESSON_1]
- [LESSON_2]

### What Didn't Work Well
- [LESSON_1]
- [LESSON_2]

### What We'll Do Differently
- [LESSON_1]
- [LESSON_2]

---

## Similar Incidents

### Historical Incidents
- **[DATE]** - #[INCIDENT_NUMBER] - [DESCRIPTION]
- **[DATE]** - #[INCIDENT_NUMBER] - [DESCRIPTION]

### Pattern Analysis
[Are there patterns across these incidents?]

---

## Recommendations

### High Priority
1. **[RECOMMENDATION_1]**
   - Rationale: [DESCRIPTION]
   - Effort: [LOW / MEDIUM / HIGH]
   - Impact: [LOW / MEDIUM / HIGH]

2. **[RECOMMENDATION_2]**
   - Rationale: [DESCRIPTION]
   - Effort: [LOW / MEDIUM / HIGH]
   - Impact: [LOW / MEDIUM / HIGH]

### Medium Priority
1. **[RECOMMENDATION_1]**
   - Rationale: [DESCRIPTION]
   - Effort: [LOW / MEDIUM / HIGH]
   - Impact: [LOW / MEDIUM / HIGH]

---

## Appendices

### Appendix A: Detailed Logs
```
[RELEVANT_LOG_ENTRIES]
```

### Appendix B: Metrics
[CHARTS, GRAPHS, OR DATA]

### Appendix C: Code Diff
```diff
[CODE_CHANGES]
```

---

## Sign-off

**Prepared By:** [NAME] - [DATE]
**Reviewed By:** [NAME] - [DATE]
**Approved By:** [NAME] - [DATE]
