# Health Policy Analyst Shortlist

A curated pick of the skills in this repo for health policy work: research, analysis, memos and briefs, data, and stakeholder communication.

The repo holds 865 `SKILL.md` files. 832 are Composio app connectors under `composio-skills/`, and 33 are standalone skills. Most are built for developers, marketers or sales teams. About 15 are worth keeping for policy work. They are listed below, ranked by how often they are likely to be used.

## Tier 1: Core skills (most weeks)

| Skill | Use it for | Notes |
|---|---|---|
| [`content-research-writer`](content-research-writer/) | Issue briefs, explainers, op-eds and blog posts: outline, research, citations, then feedback on each section | The skill adds citations but does not verify them. Check every figure against the primary source (CMS, CBO, KFF, the Federal Register) before publishing. |
| [`document-skills/docx`](document-skills/docx/) | Memos, comment letters and white papers, including **tracked changes and comments** when you review someone else's draft | The most important skill for anyone whose work ends in a Word file. |
| [`document-skills/pdf`](document-skills/pdf/) | Pulling text and **tables** out of agency reports, CBO cost estimates and proposed rules; merging and splitting PDFs; filling forms | Saves you retyping tables from 300-page rules. |
| [`document-skills/xlsx`](document-skills/xlsx/) | Enrollment, spending and coverage tables; building models without breaking existing formulas; charts | Use it for back-of-envelope cost and coverage estimates you need to hand to colleagues. |
| [`internal-comms`](internal-comms/) | Status reports, leadership updates, Progress/Plans/Problems updates, FAQs | The templates in `internal-comms/examples/` follow one company's house style. Replace them with your organization's formats so the output matches what leadership expects. |

## Tier 2: Data and research connectors (Composio)

Every Composio skill needs the Rube MCP server connected (`https://rube.app/mcp`) and a one-time sign-in per app. The skills are thin wrappers that all follow the same pattern: search tools, connect, run. Install only the ones you will use.

| Skill | Use it for |
|---|---|
| [`census-bureau-automation`](composio-skills/census-bureau-automation/) | ACS and other Census data: uninsured rates, income and poverty, demographics by state or county |
| [`semanticscholar-automation`](composio-skills/semanticscholar-automation/) | Searching the academic literature for evidence reviews and the citations behind a brief |
| One web-research tool: [`tavily`](composio-skills/tavily-automation/), [`exa`](composio-skills/exa-automation/), [`perplexityai`](composio-skills/perplexityai-automation/) or [`firecrawl`](composio-skills/firecrawl-automation/) | Fast scans of news, state actions and agency guidance. Pick one; they overlap heavily. Firecrawl is best when you need the full text of a specific page. |
| Your office suite: [`googledocs`](composio-skills/googledocs-automation/), [`googledrive`](composio-skills/googledrive-automation/), [`googleslides`](composio-skills/googleslides-automation/), [`googlecalendar`](composio-skills/googlecalendar-automation/) **or** [`excel`](composio-skills/excel-automation/), [`share_point`](composio-skills/share_point-automation/) | Reading and filing work where it already lives |
| [`survey-monkey-automation`](composio-skills/survey-monkey-automation/) | Stakeholder and coalition surveys |
| [`fireflies-automation`](composio-skills/fireflies-automation/) | Pulling meeting transcripts; pairs with `meeting-insights-analyzer` below |

For Gmail, Outlook, Notion or Slack, there is no dedicated Composio skill in this repo. Use the general [`connect`](connect/) / [`connect-apps`](connect-apps/) skill, which reaches those apps through the same Composio connection.

## Tier 3: Occasional skills

| Skill | Use it for |
|---|---|
| [`document-skills/pptx`](document-skills/pptx/) + [`theme-factory`](theme-factory/) | Briefing decks, hearing and testimony slides, conference talks |
| [`meeting-insights-analyzer`](meeting-insights-analyzer/) | Feedback on how you run stakeholder meetings and briefings |
| [`file-organizer`](file-organizer/) | Sorting a large archive of downloaded reports, rules and PDFs into a structure you can search |
| [`twitter-algorithm-optimizer`](twitter-algorithm-optimizer/) | Sharpening posts on X that promote a new brief. The advice is specific to X's algorithm and does not apply to Bluesky, Threads or LinkedIn. |
| [`skill-creator`](skill-creator/) | Building the missing skills listed under "Gaps" below |

## Skip these

These do not fit policy work: `artifacts-builder`, `brand-guidelines` (Anthropic's own branding), `canvas-design`, `changelog-generator`, `competitive-ads-extractor`, `developer-growth-analysis`, `domain-name-brainstormer`, `image-enhancer`, `invoice-organizer`, `langsmith-fetch`, `lead-research-assistant`, `mcp-builder`, `raffle-winner-picker`, `skill-share`, `slack-gif-creator`, `tailored-resume-generator`, `template-skill`, `video-downloader`, `webapp-testing`, and the other ~815 Composio connectors (CRMs, ad platforms, dev tools and so on).

## Gaps: build these with `skill-creator`

Nothing in this repo covers the core sources of health policy work. These are the most useful skills to write yourself:

1. **Federal Register and Regulations.gov**: track proposed rules from CMS, HHS and the Treasury and the deadlines for comments on them, then draft a comment letter with `docx`.
2. **Congress.gov bill tracker**: bill text, status, cosponsors and the matching CBO cost estimate.
3. **CMS and Medicaid data**: enrollment snapshots, the National Health Expenditure (NHE) accounts, and state Medicaid waivers.
4. **PubMed evidence review**: a structured search with an evidence table in `xlsx`.
5. **House style**: a skill that holds your organization's brief and memo templates, citation style, and banned phrases, so every draft starts in the right format.

## Three workflows to try first

- **Comment letter on a proposed rule**: `pdf` (extract the rule's text and impact tables) → `content-research-writer` (outline and argument) → `docx` (draft in your template, with tracked changes for internal review).
- **State coverage data brief**: `census-bureau-automation` (pull ACS uninsured rates) → `xlsx` (table and chart) → `content-research-writer` (two-page brief) → `pptx` + `theme-factory` (three-slide summary for leadership).
- **Weekly leadership update**: `internal-comms` (Progress/Plans/Problems format), with links pulled through your office-suite connector.
