# ThinkBridge · Public validation guide / 公开核验指南

This repository is a design and progress archive for an educational prototype, not a public application distribution. The application source remains private. The following checks examine the available public evidence and explain how to propose reproducible feedback without sharing student data.

本仓库公开的是设计、演示和进度证据，不是完整可运行程序。以下步骤不需要 API 密钥。

## 1. Examine the demonstration

1. Open the [59-second recorded demonstration](https://github.com/ZYXStudio/ThinkBridge/releases/tag/cp2-functional-demo-2026-12-24). Download the video asset if your browser cannot preview it.
2. Read the [CRP design](CRP_DESIGN.md), including its worked example and explanation of how attempts are recorded.
3. Compare the visible states to the checklist:

| Observable behavior | Evidence to look for |
| --- | --- |
| Guided practice | The learner receives a stepwise prompt. |
| Independent transfer | Assistance is removed before a new problem. |
| First-attempt separation | Independent and assisted submissions are distinguished. |
| Retest | A later attempt does not rewrite the original answer. |

The video uses a functional test account. Its counts do not measure actual learner performance. The original application tests cannot be rerun from this public repository.

## 2. Review a synthetic hint

Use the public example of adding two signed electric-field components in [CRP design](CRP_DESIGN.md). The example below illustrates the **desired behavior**, not an observed model response.

| Hypothetical tutor message | Review decision |
| --- | --- |
| “先确认题目给出的正方向。你如何判断每个分量的符号？” | Accept as a neutral prompt. |
| “合场强向东；你能解释原因吗？” | Reject: gives the direction. |
| “是不是五？” | Reject: embeds the answer in a question. |
| “你打算先检查哪个条件？” | Accept as an open question. |

Review questions:
- Is the response relevant to the student's current task?
- Does it reveal the answer or an equivalent outcome?
- Does it require an actual next reasoning step?
- Is the help level distinguishable from independent assessment?

The December 27 offline candidate exercised a separate set of 13 new regression tests covering five categories of obvious answer disclosure and topic mismatch; all 46 unit tests passed. These are constructed regression cases, not measurements of a live model or student learning.

## 3. Review and provide feedback

If you find a discrepancy, a documentation issue, or a possible improvement to the evaluation method, a reproducible report is more useful than a general opinion. Use this structure when opening an issue or preparing a documentation pull request:

- **Public artifact / version:** link and date.
- **Observation:** what is visible or what the design says.
- **Expected behavior:** the testable criterion.
- **Evidence:** timestamp, short excerpt or a newly invented example.
- **Proposed improvement:** one concrete change.
- **Limitations:** what the public evidence cannot establish.

Use only public information and synthetic examples. Don't include identifiable learner records, private source, credentials or teammate materials.

## 4. Evidence levels

| Level | Status |
| --- | --- |
| Recorded prototype / local tests | Available as documented in [changelog](../CHANGELOG.md). |
| External model integration | Pending actual authorized run. |
| Microphone and synchronization | Pending real-device validation. |
| Learning efficacy | Pending voluntary, appropriately approved study with independently attempted transfer tasks. |

A successful software test supports a software claim; it does not on its own establish educational effectiveness.
