# AfterAudit for Claude Code (with an account)

[Türkçe](README.tr.md)

Your AfterAudit projects in Claude Code: read a task and its evidence, apply the fix in your own repository with your approval, then let the
next crawl check it. Looking for the free check that needs no account? That is a separate plugin:
[behlul-seo/afteraudit-plugin](https://github.com/behlul-seo/afteraudit-plugin).

## What you need

- An AfterAudit account on a paid plan ([Radar or Pro](https://afteraudit.com/pricing)), with at least one project
- Claude Code
- For fix tasks and crawl evidence, a finished crawl of the site. You start it in AfterAudit; Radar starts one small
  crawl per site, once, of at most 25 pages. Full and repeated crawls are part of Pro

## Install

```bash
claude plugin install afteraudit-hesap --marketplace behlul-seo/afteraudit-hesap-plugin
```

The `--marketplace` flag needs Claude Code 2.1.292 or newer. Or, inside Claude Code: `/plugin marketplace add behlul-seo/afteraudit-hesap-plugin`,
then `/plugin install afteraudit-hesap@afteraudit-hesap`.

Then connect it to your account:

1. Open Claude Code in the folder with your site's files (if it is open, close it and open it again), type `/mcp`, choose `afteraudit-hesap`
   and sign in
2. On the AfterAudit page choose the projects and the permissions, then allow
3. Back in Claude Code type `/afteraudit-hesap:gunaydin`: it shows today's brief and changes nothing

Only the connection, without the skills: `claude mcp add --transport http --scope user afteraudit-hesap https://mcp.afteraudit.com/hesap`

Did you add that connection by itself before? Remove it first with `claude mcp remove afteraudit-hesap`: while it is there, Claude Code uses
it instead of the plugin's own.

AfterAudit never asks for or sees your Claude account. You end a connection at any time on https://app.afteraudit.com/projects/connections

## Skills

| Skill                                       | What it does                                                                                                |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `/afteraudit-hesap:projeyi-devral`          | Takes over a project your assistant has never seen: what is known, a plan, then one job at a time           |
| `/afteraudit-hesap:gunaydin`                | Today's brief: at most three fixes, and where past fixes stand                                              |
| `/afteraudit-hesap:gorev-uygula <task key>` | One task: evidence, plan, your yes, the edit, the checks and, if you want one, a draft pull request         |
| `/afteraudit-hesap:kart-uygula <card id>`   | One card: the same safe steps; on a card that asks for research it changes nothing and writes what it found |
| `/afteraudit-hesap:dogrula <task key>`      | Did a fix you made live hold in the newest crawl?                                                           |
| `/afteraudit-hesap:yayin-sonrasi`           | After a release: what the newest crawl found changed or broken, or that no crawl can tell yet               |
| `/afteraudit-hesap:yonetici-ozeti`          | A short status for a manager, in plain words                                                                |

The package you made on AfterAudit's Flu screen needs no skill of its own: say "apply my Flu package" and `gorev-uygula` follows it.

## Tools

| Tool                     | Permission     |                                                                                                |
| ------------------------ | -------------- | ---------------------------------------------------------------------------------------------- |
| `projeler`               | `proje:oku`    | the projects of this connection                                                                |
| `bu_hafta`               | `gorev:oku`    | the last seven days of all your projects, most urgent first                                    |
| `proje_devri`            | `proje:oku`    | the whole project handed over in one answer; each part with its own permission                 |
| `gunluk_ozet`            | `gorev:oku`    | the daily brief                                                                                |
| `islerim`                | `gorev:oku`    | the fix tasks with their status                                                                |
| `gorev`                  | `gorev:oku`    | one task's evidence file                                                                       |
| `url_kaniti`             | `kanit:oku`    | what the crawl stored about one address                                                        |
| `sinyaller`              | `kanit:oku`    | opportunity signals                                                                            |
| `kanit_ara`              | `kanit:oku`    | search the crawl's addresses and findings                                                      |
| `tarama_degisiklikleri`  | `kanit:oku`    | what the newest crawl found different from the one before                                      |
| `dizin_durumu`           | `kanit:oku`    | addresses that may not be indexed and why; Google's answer only with `gsc:oku`                 |
| `site_haritalari`        | `kanit:oku`    | sitemaps and robots.txt; Google's answer only with `gsc:oku`                                   |
| `sayfa_listeleri`        | `kanit:oku`    | the crawl's lists: titles, H1, images, links, redirects, structured data, JavaScript           |
| `site_mimarisi`          | `kanit:oku`    | sections, depth, least linked pages; orphan candidates only from a whole crawl                 |
| `site_hizi`              | `kanit:oku`    | speed for real visitors (Core Web Vitals); page by page only with `gsc:oku`                    |
| `yapay_zeka_gorunurlugu` | `kanit:oku`    | AI crawlers robots.txt shuts out; clicks from Google's AI surfaces only with `gsc:oku`         |
| `kartlar`                | `kanit:oku`    | the open cards: what was found, what to do (project owner only)                                |
| `kart`                   | `kanit:oku`    | one card as a job: addresses, today and proposed, what stays, what is unknown, its evidence    |
| `is_sonuclari`           | `gorev:oku`    | what past work led to; clicks only with `gsc:oku`                                              |
| `flu_paketi`             | `gorev:oku`    | your Flu package: page by page on Radar, the whole site too on Pro (project owner only)        |
| `arama_verisi`           | `gsc:oku`      | our Search Console evidence per task, and the signals behind it                                |
| `baglanti_plani`         | `gsc:oku`      | internal links ready to add, and the lists you approved                                        |
| `yenileme_plani`         | `gsc:oku`      | pages on Google's second page and the four steps to refresh them                               |
| `beyan_et`               | `gorev:beyan`  | say a task is fixed (project owner only)                                                       |
| `yeniden_kontrol_iste`   | `kontrol:iste` | check a claim against the newest crawl (project owner only)                                    |
| `not_birak`              | `is:bildir`    | leave a note on a task or card (project owner only)                                            |
| `kart_karari`            | `is:bildir`    | pass on your decision on a card: later, not for us; or mark it as applied (project owner only) |

`null` means unknown, never zero.

## Your data

The task and crawl data of the projects you choose goes to the application you connect, and so to the company behind it (Anthropic for
Claude Code), under that company's terms.

Search Console data leaves AfterAudit only with the `gsc:oku` permission: through its own tools, in the cards and Flu steps that rest on it, in the click results
of past work and where the table says "only with `gsc:oku`". Its box is never ticked for you, and the data comes only for a project you own and connected with your own Google account.

If you already use another Search Console tool, keep it: ask that tool for raw figures, and AfterAudit for the task, its evidence and what
happened after the fix. The two may show different numbers for the same page, because ours are stored figures for a fixed period; compare
them only for the same dates. Never add them together.

Notes and card decisions are written only with the `is:bildir` permission, whose box also comes unticked. They stay in your AfterAudit project with
the date and the application's name, and everybody with access to the project sees them. You can delete a note and take back a mark.

Details: [privacy policy](https://afteraudit.com/legal/privacy).

## Limits

A day's calls are 300 on Radar and 1,000 on Pro; the count starts again at midnight UTC. AfterAudit never writes to your site: Claude Code
edits your own repository, and only after your yes.

MIT licensed.
