---
name: dogrula
description: Checks whether a fix the user already said is live holds in the newest AfterAudit crawl, and explains the result. Use when the user asks if a fix worked, wants a claimed AfterAudit task checked again, or asks why a task was reopened.
argument-hint: "[task key]"
---

# Doğrula

1. Call `islerim` and find the task ($ARGUMENTS is its `task_key`). Only a task somebody said is fixed, or a verified one, can be checked. For
   any other status say what the status is and stop.
2. Call `yeniden_kontrol_iste` with `task_key` and `version`, once. It compares the claim with the newest finished crawl. It starts no crawl
   and visits no page.
3. Explain the answer:
   - verified: the crawl no longer sees the problem on the claimed pages.
   - reopened: the crawl still sees it. Read `gorev` and show on which pages.
   - pending: no crawl that can answer has finished since the claim. This is waiting, not a failure. The user can start a crawl in AfterAudit.
4. Say nothing about rankings or traffic: this check does not measure them.
