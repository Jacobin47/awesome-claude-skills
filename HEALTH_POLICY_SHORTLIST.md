# Health Policy Analyst Shortlist

The skills in this repo that are worth installing for health policy work: research, briefs and memos, regulatory tracking, data analysis, and stakeholder communication.

The repo holds 864 `SKILL.md` files: 832 Composio app connectors under `composio-skills/` and 32 standalone skills. Most are built for developers, marketers or sales teams. About 20 fit policy work. They are listed below, roughly in order of how often you will reach for them.

## Tier 1: Core skills (most weeks)

| Skill | Use it for | Notes |
|---|---|---|
| [`content-research-writer`](content-research-writer/) | Issue briefs, explainers, op-eds and blog posts: outline, research, citations, then feedback on each section | Treat its citations as leads, not proof. Check every figure against the primary source (CMS, CBO, KFF, the Federal Register) before anything goes out. |
| [`document-skills/docx`](document-skills/docx/) | Memos, comment letters and white papers, including **tracked changes and comments** when you review someone else's draft | The most useful skill if your work ends in a Word file. |
| [`document-skills/pdf`](document-skills/pdf/) | Pulling text and **tables** out of agency reports, CBO cost estimates and proposed rules; merging and splitting PDFs; filling forms | Saves retyping impact tables from a 300-page rule. |
| [`document-skills/xlsx`](document-skills/xlsx/) | Enrollment, spending and coverage tables; formulas, pivots and charts; editing a colleague's model without breaking it | Your main data-analysis tool for back-of-envelope cost and coverage estimates. Reads CSV exports from CMS, Census and KFF. |
| [`internal-comms`](internal-comms/) | Status reports, leadership updates, Progress/Plans/Problems updates, FAQs | The templates in `internal-comms/examples/` are generic. Swap in your organization's formats so drafts match what leadership expects. |

## Tier 2: Data, research and monitoring connectors (Composio)

Every Composio skill needs the Rube MCP server connected (`https://rube.app/mcp`) and a one-time sign-in per app. They are thin wrappers that follow the same pattern: search for the right tool, connect, run. Install only the ones you will use.

| Skill | Use it for |
|---|---|
| [`census-bureau-automation`](composio-skills/census-bureau-automation/) | ACS and other Census data: uninsured rates, income and poverty, demographics by state or county |
| [`semanticscholar-automation`](composio-skills/semanticscholar-automation/) | Searching the academic literature for evidence reviews and the citations behind a brief |
| [`googlebigquery-automation`](composio-skills/googlebigquery-automation/) | Running SQL on datasets too large for a spreadsheet, such as claims or provider files your team has loaded into BigQuery. It queries BigQuery through Metabase, so it also needs a Metabase instance connected to your BigQuery data. |
| [`news-api-automation`](composio-skills/news-api-automation/) | Regulatory and legislative watch: pulling recent coverage of a proposed rule, bill or state action by keyword |
| One web-research tool: [`tavily`](composio-skills/tavily-automation/), [`exa`](composio-skills/exa-automation/), [`perplexityai`](composio-skills/perplexityai-automation/) or [`firecrawl`](composio-skills/firecrawl-automation/) | Fast scans of agency guidance, state actions and stakeholder statements. Pick one; they overlap heavily. Firecrawl is best when you need the full text of a specific page, such as a CMS fact sheet. |
| Your office suite: [`googledocs`](composio-skills/googledocs-automation/), [`googledrive`](composio-skills/googledrive-automation/), [`googleslides`](composio-skills/googleslides-automation/), [`googlecalendar`](composio-skills/googlecalendar-automation/) **or** [`excel`](composio-skills/excel-automation/), [`share_point`](composio-skills/share_point-automation/) | Reading and filing work where it already lives |
| [`survey-monkey-automation`](composio-skills/survey-monkey-automation/) | Stakeholder and coalition surveys |
| [`fireflies-automation`](composio-skills/fireflies-automation/) | Pulling meeting transcripts; pairs with `meeting-insights-analyzer` below |

There is no dedicated Composio skill here for Gmail, Outlook or Notion. The general [`connect-apps`](connect-apps/) skill reaches those apps and Slack, but it sets up separately from Rube: it needs the `composio-toolrouter` plugin and a free Composio API key. [`connect`](connect/) is the same idea for developers building their own agent with the Composio SDK.

## Tier 3: Occasional skills

| Skill | Use it for |
|---|---|
| [`document-skills/pptx`](document-skills/pptx/) + [`theme-factory`](theme-factory/) | Briefing decks, hearing and testimony slides, conference talks |
| [`meeting-insights-analyzer`](meeting-insights-analyzer/) | Feedback on how you run stakeholder meetings and briefings |
| [`file-organizer`](file-organizer/) | Sorting a large archive of downloaded reports, rules and PDFs into a structure you can search |
| [`twitter-algorithm-optimizer`](twitter-algorithm-optimizer/) | Sharpening posts on X that promote a new brief. The advice is specific to X's ranking system and does not carry over to Bluesky, Threads or LinkedIn. |
| [`skill-creator`](skill-creator/) | Building the missing skills listed under "Gaps" below |

## Skip these

These don't fit policy work: `artifacts-builder`, `brand-guidelines` (Anthropic's own branding), `canvas-design`, `changelog-generator`, `competitive-ads-extractor`, `developer-growth-analysis`, `domain-name-brainstormer`, `image-enhancer`, `invoice-organizer`, `langsmith-fetch`, `lead-research-assistant`, `mcp-builder`, `raffle-winner-picker`, `skill-share`, `slack-gif-creator`, `tailored-resume-generator`, `template-skill`, `video-downloader`, `webapp-testing`, and the other 816 Composio connectors (CRMs, ad platforms, dev tools and so on).

## Gaps: build these with `skill-creator`

Nothing in this repo connects to the core primary sources of health policy work. These are the most useful skills to write yourself:

1. **Federal Register and Regulations.gov**: track proposed rules from CMS, HHS and Treasury and their comment deadlines, then hand off to `docx` for the comment letter.
2. **Congress.gov bill tracker**: bill text, status, cosponsors and the matching CBO cost estimate.
3. **CMS and Medicaid data**: enrollment snapshots, the National Health Expenditure (NHE) accounts, and state Section 1115 waivers.
4. **PubMed evidence review**: a structured search that outputs an evidence table in `xlsx`. Semantic Scholar covers some of this but misses much of the clinical and health services literature.
5. **House style**: your organization's brief and memo templates, citation style and banned phrases, so every draft starts in the right format.

## Four workflows to try first

- **Comment letter on a proposed rule**: `pdf` (extract the rule's text and impact tables) → `content-research-writer` (outline and argument) → `docx` (draft in your template, with tracked changes for internal review).
- **State coverage data brief**: `census-bureau-automation` (pull ACS uninsured rates) → `xlsx` (table and chart) → `content-research-writer` (two-page brief) → `pptx` + `theme-factory` (three-slide summary for leadership).
- **Weekly regulatory watch**: `news-api-automation` and your web-research tool (new rules, bills and state actions on your issues) → `firecrawl` (full text of anything that matters) → `internal-comms` (a short digest for your team).
- **Weekly leadership update**: `internal-comms` (Progress/Plans/Problems format), with links pulled through your office-suite connector.
