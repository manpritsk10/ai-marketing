# Mindful Marketing

**18 marketing specialists for Claude Code and Codex**  
By Manprit Kalsi · Mindful

Bring a brief, a page or a set of numbers. Get a campaign plan, finished copy, a measurement check or a client report. Start with [the coordinator](.claude/skills/market/SKILL.md) or call an individual specialist.

## Try your first analysis

With Git and a configured Claude Code installation, run these commands in a terminal.

```sh
git clone https://github.com/manpritsk10/ai-marketing.git
cd ai-marketing
claude
```

Review the project before accepting workspace trust. At the Claude Code prompt, enter the following example.

```text
/market funnel A closed cohort has 2400 visitors, 360 trial starts and 90 purchases. What would an 18% trial start rate mean at unchanged trial conversion?
```

The current start rate is **15%**. One in four trials converts. At 18%, the same traffic would generate 432 trials and 108 purchases if the downstream rate holds. That is 18 additional purchases in this scenario. Check trial quality before using it in a forecast.

Try `/market-funnel` for the same specialist directly. Use `/market help` to explore the full list.

## Use Codex

From a fresh clone on macOS or Linux, with Codex installed and configured, create a local project copy. The command stops if the destination already exists. Repeat the copy in a fresh clone when the source changes.

```sh
mkdir -p .agents && mkdir .agents/skills && cp -R .claude/skills/. .agents/skills/ && codex
```

At the Codex prompt, try `$market funnel` followed by the example data or invoke `$market-funnel` directly. The canonical files are in `.claude/skills/`. Keep the coordinator and specialists together. To reuse a single specialist, copy its entire folder into your project's skills directory.

## Choose a specialist

| [Marketing Audit](.claude/skills/market-audit/SKILL.md) | `/market audit` review a subscription website and rank three improvements. |
| [Brand Voice](.claude/skills/market-brand/SKILL.md) | `/market brand` compare an ad, a homepage and a welcome email for voice consistency. |
| [Conversion Copy](.claude/skills/market-copy/SKILL.md) | `/market copy` rewrite a course hero for visitors comparing live and recorded classes. |
| [Competitor Research](.claude/skills/market-competitors/SKILL.md) | `/market competitors` compare three mentoring offers for mid-career designers. |
| [Ad Creative](.claude/skills/market-ads/SKILL.md) | `/market ads` draft three mobile ad concepts for a live class. |
| [Email Sequences](.claude/skills/market-emails/SKILL.md) | `/market emails` build a three-email welcome series for opted-in course leads. |
| [Social Calendar](.claude/skills/market-social/SKILL.md) | `/market social` plan one week of design education posts for LinkedIn and Instagram. |
| [Funnel Analysis](.claude/skills/market-funnel/SKILL.md) | `/market funnel` analyse a funnel with 1000 visitors, 120 trials and 24 purchases. |
| [Landing Page Review](.claude/skills/market-landing/SKILL.md) | `/market landing` critique a webinar page that gets clicks but few signups. |
| [Launch Planning](.claude/skills/market-launch/SKILL.md) | `/market launch` plan a two-week launch for a cohort course with limited live seats. |
| [Client Proposals](.claude/skills/market-proposal/SKILL.md) | `/market proposal` draft a six-week marketing engagement with optional creative production. |
| [SEO Content Audit](.claude/skills/market-seo/SKILL.md) | `/market seo` review a collection page for commercial search intent. |
| [Creator Partnerships](.claude/skills/market-influencer/SKILL.md) | `/market influencer` plan a small creator pilot for a fragrance launch. |
| [Performance Marketing](.claude/skills/market-performance/SKILL.md) | `/market performance` compare acquisition costs across two campaigns using supplied spend and sales. |
| [E-commerce Growth](.claude/skills/market-ecommerce/SKILL.md) | `/market ecommerce` diagnose a mobile store with strong cart additions and weak checkout completion. |
| [Marketing Automation](.claude/skills/market-automation/SKILL.md) | `/market automation` map a signup-to-welcome workflow that prevents duplicate emails. |
| [Marketing Report](.claude/skills/market-report/SKILL.md) | `/market report` summarise monthly acquisition and conversion results for a founder. |
| [PDF Reports](.claude/skills/market-report-pdf/SKILL.md) | `/market report-pdf` turn a verified campaign summary into a two-page PDF. |

## Take a campaign from brief to review

1. **Set the brief.** Run `/market brief` with your offer, audience, proof, budget, timeline and success measure. Save the approved brief and provide it in later sessions.
2. **Develop the campaign.** Run `/market brand`, then `/market ads` and `/market landing` with the same brief. Confirm claims, pricing and deadlines before producing assets.
3. **Check before launch.** Give `/market check` the creative, destination and test results. Missing evidence stays unverified. Publishing, sending and ad spend require separate authorisation.
4. **Measure and report.** Run `/market performance` with comparable results. Pass the verified figures to `/market report` or `/market report-pdf`.

### Reusable experiment log

| Field | Example from a fictional trial |
| --- | --- |
| Hypothesis | A sample lesson helps visitors decide whether to start a trial. |
| Change | Show a sample above the trial button. Keep price and traffic allocation fixed. |
| Primary outcome | Unique trial starts per eligible visitor within seven days |
| Guardrail | Paid conversions per eligible visitor within thirty days |
| Decision rule | Define the minimum useful improvement and acceptable downside before enrolment. |
| Result | Record counts, dates, missing data and uncertainty after the window closes. |
| Decision | Adopt, revise or stop. Record the owner and next test. |

## What you need

These skills provide instructions to your assistant. They do not connect ad accounts, scrape private dashboards or run campaigns on installation. Live reviews require suitable browsing access. PDF delivery needs a renderer and inspection tools. Supply anonymised exports when integrations are unavailable. Never commit campaign data, credentials or real customer records.

## Contribute

With GitHub CLI authenticated, start in a separate directory. Fork the repository, create a branch and edit a skill in `.claude/skills/`.

```sh
gh repo fork manpritsk10/ai-marketing --clone
cd ai-marketing
git switch -c improve-market-funnel
```

After editing the funnel skill, run the example above, check the arithmetic and try a zero denominator. Review your changes before publishing your branch.

```sh
git diff -- .claude/skills/market-funnel/SKILL.md
git add .claude/skills/market-funnel/SKILL.md
git commit -m "Improve funnel analysis guidance"
git push -u origin improve-market-funnel
gh pr create --repo manpritsk10/ai-marketing --base main --web
```

Include a fictional example, the expected behaviour and a failure case. For design and research workflows, visit [Mindful Design](https://github.com/manpritsk10/ai-ux-design).
