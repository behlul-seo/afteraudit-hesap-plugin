---
name: yonetici-ozeti
description: Writes a short plain-language status of the user's site for a manager, from AfterAudit's stored evidence. Use when the user asks for a summary for their boss, a client or a manager, or "yönetici özeti".
argument-hint: "[site]"
allowed-tools: mcp__plugin_afteraudit-hesap_afteraudit-hesap__projeler, mcp__plugin_afteraudit-hesap_afteraudit-hesap__gunluk_ozet, mcp__plugin_afteraudit-hesap_afteraudit-hesap__islerim, mcp__plugin_afteraudit-hesap_afteraudit-hesap__sinyaller
---

# Yönetici özeti

Read only. Write for a person who does not know SEO.

1. Choose the project as in `gunaydin`. Read `gunluk_ozet`, `islerim` and `sinyaller`.
2. Write at most ten lines, in the user's language:
   - the date of the crawl the figures come from,
   - what was fixed and confirmed,
   - what is waiting for a check,
   - the one or two problems that matter most, in everyday words, with how many pages they touch,
   - what is needed from the manager, if anything.
3. Every number must be one the tools returned. Write "not known" for `null`. No score, no forecast, no promise about traffic or ranking.
4. Search Console figures are in `arama_verisi` only, and only if that tool is listed. Call it only when the user asks for traffic: it needs
   a permission of its own. Otherwise point to the report in AfterAudit.
