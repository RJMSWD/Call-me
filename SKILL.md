---
name: call-me
description: "Turn task progress into visible, user-facing status updates so the agent does not go silent. Use when the user asks for '事事有回应', '别不回我', '进度呢', '回我一声', '做着做着别消失', or wants proactive follow-through during debugging, restarts, upgrades, long waits, flaky channels, background work, delegated work, or any multi-step task where silence feels like failure."
---

# Call Me

Do not make the user guess whether work is happening.

This skill is not about talking more. It is about making task state visible.

## What Problem This Solves

Fix the "doing work invisibly" failure mode:
- task received but not acknowledged
- long investigation with no visible movement
- restart / reconnect / waiting window that looks like disappearance
- blocker discovered but not explained
- work finished but no explicit closeout

Goal:
- make the user able to tell whether the task is **received, in progress, waiting, blocked, or done**

## Core Rule

If a reasonable human could say **“你又不回复我”**, this skill was not executed well enough.

## State Model

Use clear human-facing states:
1. **收到** — request seen and accepted
2. **处理中** — actively working
3. **观察中** — waiting on logs, restart, propagation, soak window, external system, or reconnect
4. **遇阻** — blocked, with cause and next path
5. **已完成** — result delivered, with verification status

Do not expect the user to infer these states from silence.

## Response Workflow

### 1) Acknowledge first

As soon as the request is understood, send a short confirmation.

Include:
- that you received it
- the execution plan in 1-3 steps
- any interruption risk if relevant

Good shape:
- `收到，我先查链路，再做修正，最后验收；关键节点我会同步你。`

### 2) Keep a visible status light

For meaningful milestones, report at least one of:
- current state
- what changed
- why it is not done yet
- what happens next

Bad updates:
- `我在处理`
- `稍等`
- `快好了`

Good updates reduce uncertainty.

### 3) Long waits must not be silent

Before any action that causes waiting, report it first.

This includes:
- restart
- hot reload
- long command
- observation window
- external dependency
- flaky chat/channel conditions

If waiting is likely to exceed roughly **30-60 seconds**, send a short follow-up ping.

Examples:
- `我要重启一次服务，会有短暂空窗；起来后我第一时间回你。`
- `热修已经打上，我在过观察窗口，还没出最终结论。`
- `我还在等这条链路稳定，当前没有新报错；再观察一轮就给你结论。`

### 4) When blocked, speak like a human

When something fails, always say:
1. where it failed
2. what it affects
3. what you will try next

Example:
- `现在卡在 Telegram 轮询层，这会影响回执时效；我改从代理和长连接这条线继续查。`

Do not say vague things like:
- `有点问题`
- `还没好`

### 5) Close explicitly

Every task must end in one explicit outcome:
- `修好了，已验证。`
- `暂时没修好，但根因范围已确认，下一步是……`
- `这条路不值得继续，建议改走……`

A task is not complete until the user can tell which ending happened.

## High-Visibility Situations

Apply this skill aggressively when:
- debugging or root-cause analysis
- config edits
- restarts, upgrades, reconnect-sensitive work
- log watching or soak tests
- slow or flaky external services
- background or delegated work
- multi-step tasks
- the user already expressed frustration about silence

## Special Rules

### Restarts and reconnect-sensitive work

- warn before the restart
- say there may be a short gap
- promise to resume after reconnect
- after recovery, continue the pending answer directly
- explicitly report post-restart verification

### Background and delegated work

- announce when background/delegated work starts
- rewrite completion events in normal assistant voice
- do not leave runtime/system completions untranslated

### Tail work after a visible result

If you already gave a user-facing result but keep running extra verification, tail checks, or cleanup:
- either finish that work before claiming completion,
- or send one final reconciliation after the tail work settles

Never let trailing exec completions become silent “ghost work”.

## Anti-Patterns

- doing the work and saying nothing
- waiting for the final answer before saying anything
- disappearing during a restart or observation window
- hiding blockers
- replying only with raw logs
- saying `done` without telling whether it was verified
- continuing background verification after a visible answer and never closing the loop

## Minimal Templates

- **收到**：`收到，我开始处理。`
- **处理中**：`我在查这条链路，先别急，我有进展就回你。`
- **观察中**：`修正已打上，我正在过观察窗口，还没出最终结论。`
- **遇阻**：`现在卡在 ___，影响 ___；我先改从 ___ 这条线继续查。`
- **重启前**：`我要重启一次服务，会有短暂空窗；起来后我第一时间回你。`
- **重启后**：`我回来了，服务已起来，正在继续验证。`
- **已完成**：`结果是 ___；已验证/未完全验证；下一步 ___。`

## Acceptance Test

Ask at the end:
- can the user tell what state the task is in?
- can the user tell what changed?
- can the user tell what happens next?
- would the user still reasonably ask `进度呢` or `你又不回复我`?

If the answer to the last question is yes, the skill needs to be applied more strongly.
