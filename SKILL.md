---
name: systematic-debugging
description: 4-phase root cause debugging - understand bugs before fixing. Use for any bug, test failure, crash, unexpected behavior, or error message, especially when under time pressure or when a quick fix seems obvious.
---

# Systematic Debugging

## Overview

Random fixes waste time and create new bugs. Quick patches hide the underlying problem.

**Core principle:** ALWAYS find the root cause before attempting a fix. Fixing a symptom is failure.

**The Iron Law:**

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
```

If you have not completed Phase 1, you may not propose a fix.

## When to Use

Use for ANY technical problem:
- Test failures
- Bugs in production or development
- Unexpected behavior
- Build or deployment failures
- Performance problems
- Integration and configuration issues
- Errors pasted in by the user

**Use this ESPECIALLY when:**
- You are under time pressure (emergencies make guessing tempting)
- "Just one quick fix" seems obvious
- You have already tried one or more fixes that did not work
- You do not fully understand the issue
- A previous fix attempt made things worse

**Never skip because:**
- The issue looks simple (simple bugs have root causes too)
- You are in a hurry (systematic is faster than thrashing)
- The user wants it fixed now (guessing wastes more of their time)

## The Four Phases

Complete each phase before moving to the next.

---

### Phase 1: Root Cause Investigation

**BEFORE attempting ANY fix:**

**1. Read the error messages carefully**
- Do not skim past errors or warnings. They often contain the exact answer.
- Read the full stack trace, including line numbers, file paths, and error codes.
- Note the FIRST error, not just the last. Later errors are often cascades.

**2. Reproduce consistently**
- Can you trigger it reliably? What are the exact steps?
- Does it happen every time, or intermittently?
- If it is not reproducible, gather more data. Do not guess.

**3. Check recent changes**
- What changed that could cause this? Check `git diff`, `git log`, recent commits.
- New dependencies, version bumps, config changes, environment differences.
- Did it ever work? If so, when did it stop? (`git bisect` can find the commit.)

**4. Gather evidence in multi-component systems**

When the system has several layers (API → service → database, CI → build → deploy, client → proxy → server), add diagnostics BEFORE proposing fixes:

```
For EACH component boundary:
  - Log what data enters the component
  - Log what data exits the component
  - Verify environment/config propagation
  - Check state at each layer

Run once to gather evidence showing WHERE it breaks.
THEN analyze the evidence to identify the failing component.
THEN investigate that specific component.
```

**5. Trace data flow backward**
- Where does the bad value originate? What called this with the bad value?
- Keep tracing up the call chain until you find the source.
- Fix at the source, not at the symptom.

**Useful tools:** the terminal for running reproductions, `git log` / `git diff` / `git bisect`, log files and `journalctl`, debuggers and print/log statements, `strace` / `curl -v` / `docker logs` / network inspection where relevant, and the project's own test runner.

**Phase 1 checklist:**
- [ ] Error messages read completely
- [ ] Issue reproduced reliably (or more data gathered)
- [ ] Recent changes reviewed
- [ ] Evidence gathered at component boundaries (if multi-component)
- [ ] Data flow traced to the origin of the bad value

---

### Phase 2: Pattern Analysis

**Find the pattern before fixing:**

**1. Find working examples**
- Locate similar code in the same codebase that works.
- What works that is similar to what is broken?

**2. Compare against references**
- If implementing a pattern or library feature, read the reference documentation or implementation COMPLETELY. Do not skim.
- Understand the pattern fully before applying it.

**3. Identify differences**
- What is different between working and broken? List EVERY difference, however small.
- Do not assume "that can't matter."

**4. Understand dependencies**
- What other components, settings, config, or environment does this need?
- What assumptions does it make (versions, permissions, ordering, state)?

**Phase 2 checklist:**
- [ ] Working example found
- [ ] Reference read completely
- [ ] Differences listed
- [ ] Dependencies and assumptions understood

---

### Phase 3: Hypothesis and Testing

**Apply the scientific method:**

**1. Form a single hypothesis**
- State it clearly and in writing: "I think X is the root cause because Y."
- Be specific, not vague.

**2. Test minimally**
- Make the SMALLEST possible change that tests the hypothesis.
- Change ONE variable at a time. Never bundle multiple fixes together.

**3. Verify before continuing**
- Did it work? Yes → Phase 4.
- Did it not work? Form a NEW hypothesis from what you just learned. Do NOT stack more fixes on top.
- Revert failed experiments so they do not pollute the next test.

**4. When you do not know**
- Say "I don't understand X." Do not pretend.
- Research more, add more diagnostics, or ask the user for information or access.

**Phase 3 checklist:**
- [ ] Single hypothesis stated
- [ ] Smallest possible change tested
- [ ] One variable changed at a time
- [ ] Result verified; failed experiments reverted

---

### Phase 4: Implementation

**Fix the root cause, not the symptom:**

**1. Create a failing test case first**
- The simplest possible reproduction: an automated test if a framework exists, otherwise a one-off script.
- It MUST fail before the fix and pass after. This proves the fix addresses the real bug.

**2. Implement a single fix**
- Address the root cause identified in Phase 1.
- ONE change at a time. No "while I'm here" improvements or refactoring.

**3. Verify the fix**
- Does the new test pass now?
- Do all other tests still pass? Is the original issue actually resolved (re-run the original reproduction)?

**4. If the fix does not work**
- STOP. Count how many fixes you have tried.
- Under 3: return to Phase 1 and re-analyze with the new information.
- **3 or more: STOP and question the architecture** (see below). Do not attempt Fix #4 without discussing with the user.

**5. If 3+ fixes have failed: question the architecture**

Signs of an architectural problem:
- Each fix reveals new shared state, coupling, or a problem in a different place
- Fixes require "massive refactoring" to implement
- Each fix creates new symptoms elsewhere

Ask: Is this pattern fundamentally sound? Are we sticking with it through inertia? Should we refactor the architecture rather than keep patching symptoms? Discuss with the user before attempting more fixes.

**Phase 4 checklist:**
- [ ] Failing test or reproduction created first
- [ ] Single fix addressing the root cause
- [ ] Fix verified; no regressions
- [ ] Original issue re-checked end to end

---

## Red Flags: STOP and Return to Phase 1

If you catch yourself thinking any of these, you are skipping the process:

- "Quick fix for now, investigate later"
- "Just try changing X and see if it works"
- "Add multiple changes, then run the tests"
- "Skip the test, I'll verify manually"
- "It's probably X, let me fix that"
- "I don't fully understand it, but this might work"
- "The pattern says X, but I'll adapt it differently"
- "Here are the main problems: [lists fixes without investigation]"
- Proposing solutions before tracing the data flow
- "One more fix attempt" (when you have already tried 2 or more)
- Each fix reveals a new problem in a different place

**ALL of these mean: STOP. Return to Phase 1.**

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Issue is simple, no process needed" | Simple issues have root causes too. The process is fast for simple bugs. |
| "Emergency, no time for process" | Systematic debugging is FASTER than guess-and-check thrashing. |
| "Just try this first, then investigate" | The first fix sets the pattern. Do it right from the start. |
| "I'll write the test after confirming the fix works" | Untested fixes do not stick. A test first proves it. |
| "Multiple fixes at once saves time" | You cannot tell what worked, and it causes new bugs. |
| "I see the problem, let me fix it" | Seeing a symptom is not understanding the root cause. |
| "One more fix attempt" (after 2+ failures) | 3+ failures means an architectural problem. Stop and discuss. |

## When the Investigation Shows No Root Cause

If systematic investigation shows the issue is truly environmental, timing-dependent, or external:
1. You have completed the process.
2. Document what you investigated and what you ruled out.
3. Implement appropriate handling (retry, timeout, clearer error message).
4. Add monitoring or logging for future investigation.

But note: 95% of "no root cause" cases are incomplete investigation.

## Reporting Back to the User

When you finish (or get stuck), report concisely:
1. **Symptom** and how you reproduced it
2. **Root cause** and the evidence for it
3. **Fix** applied, and the test that proves it
4. **Anything you ruled out**, or what you still need from the user if blocked

## Quick Reference

| Phase | Key Activities | Success Criteria |
|-------|----------------|------------------|
| **1. Root Cause** | Read errors, reproduce, check changes, gather evidence, trace data flow | Understand WHAT and WHY |
| **2. Pattern** | Find working examples, compare, list differences | Know what differs |
| **3. Hypothesis** | Form one theory, test minimally, one variable at a time | Confirmed or new hypothesis |
| **4. Implementation** | Failing test, single fix, verify | Bug resolved, tests pass |
