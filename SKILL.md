---
name: bug-fix-workflow
description: Systematic bug diagnosis and fixing workflow from reproduction to prevention. Use when debugging issues, fixing bugs, diagnosing errors, or investigating unexpected behavior. Triggers include "fix bug", "debug issue", "investigate error", "diagnose problem", or when encountering reproducible failures.
---

# Bug Fix Workflow

A systematic 6-phase approach to diagnosing and fixing bugs effectively, from initial report to prevention.

## When to Use This Skill

Use this skill when:
- Investigating reported bugs or errors
- Debugging unexpected behavior
- Fixing test failures
- Diagnosing production issues
- Resolving customer-reported problems

Skip this skill for:
- Trivial typos or obvious fixes
- Well-understood issues with known solutions
- Emergency hotfixes requiring immediate action (use after the fix)

## Workflow Overview

This skill follows a 6-phase systematic approach:

1. **Bug Information Collection** - Gather all relevant information
2. **Bug Reproduction** - Reliably reproduce the issue
3. **Root Cause Analysis** - Identify the underlying cause
4. **Fix Solution Design** - Design and evaluate fix approaches
5. **Implementation & Verification** - Implement and test the fix
6. **Prevention & Summary** - Prevent similar bugs and document learnings

## Phase 1: Bug Information Collection

**Goal:** Gather comprehensive information about the bug

### Information to Collect

#### Error Details
- [ ] Error message (exact text)
- [ ] Stack trace (full trace)
- [ ] Error code or type
- [ ] Timestamp of occurrence

#### Environment Information
- [ ] Operating system and version
- [ ] Application version
- [ ] Browser/runtime version (if applicable)
- [ ] Configuration settings
- [ ] Environment variables

#### Reproduction Context
- [ ] Steps to reproduce
- [ ] Expected behavior
- [ ] Actual behavior
- [ ] Frequency (always, sometimes, rarely)
- [ ] User actions leading to bug

#### Impact Assessment
- [ ] Severity (critical, high, medium, low)
- [ ] Affected users (all, specific group, single user)
- [ ] Business impact
- [ ] Workaround available?

### Questions to Ask

1. **When did this start happening?**
2. **What changed recently?**
3. **Is this consistent or intermittent?**

### Document Initial Findings

Create a bug report using the template in `assets/BUG_REPORT.md`.

## Phase 2: Bug Reproduction

**Goal:** Reliably reproduce the bug in a controlled environment

### Reproduction Strategy

1. **Minimal Reproduction** - Create simplest case that triggers bug
2. **Local Reproduction** - Reproduce in local environment
3. **Automated Reproduction** - Create test that reproduces bug

### Reproduction Checklist

- [ ] Bug reproduced locally
- [ ] Minimal reproduction case identified
- [ ] Reproduction steps documented
- [ ] Test case created (if possible)
- [ ] Reproduction conditions understood

## Phase 3: Root Cause Analysis

**Goal:** Identify the underlying cause of the bug

### Analysis Techniques

1. **Code Inspection** - Read relevant code carefully
2. **Execution Tracing** - Follow execution path with debugger/logging
3. **Data Analysis** - Examine data involved
4. **Hypothesis Testing** - Form and test hypotheses

### Common Root Causes

- Logic errors (off-by-one, incorrect conditionals)
- State management issues (race conditions, uninitialized variables)
- Data issues (type mismatches, null values)
- Integration issues (API violations, dependency conflicts)

## Phase 4: Fix Solution Design

**Goal:** Design effective fix approaches and choose the best one

### Design Multiple Solutions

Design 2-3 different approaches and evaluate:

| Criterion | Solution 1 | Solution 2 | Solution 3 |
|-----------|-----------|-----------|-----------|
| Correctness | ✓ | ✓ | ✓ |
| Simplicity | ✓✓✓ | ✓ | ✓✓ |
| Risk | Low | High | Medium |
| Maintainability | ✓✓ | ✓✓✓ | ✓✓ |

### Get Approval

Before implementing:
- [ ] Solution addresses root cause
- [ ] Edge cases considered
- [ ] Performance impact acceptable
- [ ] Team/stakeholder approval obtained

## Phase 5: Implementation & Verification

**Goal:** Implement the fix and verify it works correctly

### Implementation Steps

1. Create branch: `git checkout -b fix/[BUG_DESCRIPTION]`
2. Implement fix with clear comments
3. Add regression tests
4. Run all tests
5. Manual verification
6. Code review

### Verification Checklist

- [ ] Fix implemented correctly
- [ ] Original bug no longer occurs
- [ ] Regression test added
- [ ] All existing tests still pass
- [ ] Edge cases tested
- [ ] No new bugs introduced

## Phase 6: Prevention & Summary

**Goal:** Prevent similar bugs and document learnings

### Prevention Measures

1. **Add Safeguards** - Linting rules, type safety, runtime checks
2. **Improve Testing** - Add coverage for this scenario
3. **Update Documentation** - Document edge cases and limitations
4. **Share Knowledge** - Write postmortem, update team wiki

### Bug Fix Summary

Create summary using `assets/BUG_FIX_SUMMARY.md` template.

## Best Practices

### Do
- Document everything as you go
- Test thoroughly before declaring fixed
- Consider edge cases and side effects
- Add regression tests
- Share learnings with team

### Don't
- Rush to implement without understanding root cause
- Fix symptoms instead of root cause
- Skip testing
- Forget to document the fix
- Ignore similar patterns in codebase

## Common Pitfalls

1. **Fixing Symptoms, Not Root Cause** - Always complete root cause analysis
2. **Insufficient Testing** - Comprehensive test coverage including edge cases
3. **Scope Creep** - Focus on one bug at a time
4. **No Regression Test** - Always add test that would have caught the bug

## Tools and Techniques

### Debugging Tools
- Debuggers: GDB, LLDB, Chrome DevTools, VS Code Debugger
- Profilers: Chrome Profiler, Python cProfile
- Logging: Winston, Log4j, Python logging
- Monitoring: Sentry, Datadog, New Relic

### Analysis Tools
- Static Analysis: ESLint, Pylint, SonarQube
- Code Coverage: Istanbul, Coverage.py, JaCoCo

## Example Workflow

**Scenario: "Cannot save document" error**

1. **Collection:** Error occurs with large documents (>10MB)
2. **Reproduction:** Created 15MB test document, reproduced timeout
3. **Root Cause:** Default 30s timeout insufficient for large files
4. **Solution:** Increased timeout to 60s (chosen over chunked upload)
5. **Implementation:** Fixed, added tests, all pass
6. **Prevention:** Added file size validation, documentation, monitoring

## Resources

### Templates (assets/)
- `BUG_REPORT.md` - Bug report template
- `BUG_FIX_SUMMARY.md` - Fix summary template
- `ROOT_CAUSE_ANALYSIS.md` - RCA template

### References (references/)
- `debugging_techniques.md` - Advanced debugging strategies
- `common_bug_patterns.md` - Catalog of common bugs and fixes
