# AI Career Ops for India · AIMLJobs

Find AI work hidden behind generic job titles, compare what teams actually build, and turn recurring employer requirements into a portfolio project.

> Find three Bengaluru software engineering jobs that involve building RAG applications. Show the original titles, explain the evidence for each match, and link to the employers.

## 1. Connect the live tools

Choose **one** setup below. No local server is needed. The hosted service works independently of the skills.

**Codex**
```sh
codex mcp add aimljobs --url https://www.aimljobs.in/api/v1/mcp
```

**Claude Code**
```sh
claude mcp add --transport http aimljobs https://www.aimljobs.in/api/v1/mcp
```

**Other clients** — Add a remote MCP server named `aimljobs` using Streamable HTTP and `https://www.aimljobs.in/api/v1/mcp`. Use [mcp.json](mcp.json) as a reference and follow your client's configuration format. Preserve existing servers.

The endpoint uses OAuth dynamic client registration; clients that support the AIMLJobs OAuth flow can connect an account when needed. Public market insights and job search can be available without sign-in; detailed listing access, saved preferences, and new-match tracking may require authentication and account entitlements. Follow the client’s normal connection flow. This package does not include credentials.

## 2. Add the six workflows (optional)

With Node.js installed, run this from your project. Select the skills, agents and installation scope when prompted.

```sh
npx skills add khandelwalsumit/ai-career-ops
```

To preview the six skills before installing, append `--list`. From a local clone, run `npx skills add .`. The [Skills CLI](https://github.com/vercel-labs/skills) installs instructions. Configure the MCP connection separately for live data.

**Manual installation**

Copy the included `skills/<name>/SKILL.md` files into the compatible agent's skill directory or import them through its skill manager. Keep each skill's folder name and YAML `name` aligned. The skills are plain Markdown with YAML frontmatter, so they can also be read as workflow guidance by agents without native skill support. Tool names in the instructions refer to tools exposed by the AIMLJobs MCP server; availability depends on the client's connection and account access.

## Troubleshoot live access

Ask “Can AIMLJobs run a live search for one AI Engineer opening?” A successful search checks public access. For account access, ask to read your saved job target.

If the instructions load but the tools are missing, check the agent's MCP connections. In Codex, run `codex mcp list`. If the server is absent, run `codex mcp add aimljobs --url https://www.aimljobs.in/api/v1/mcp`. If an account feature requests sign-in, run `codex mcp login aimljobs` or use the host's connection flow. When already enabled, refresh the tool list or try the request in a fresh chat. [Setup guide](https://www.aimljobs.in/mcp)

## Choose a workflow

- `market-intelligence`: compare role and skill demand, experience requirements, time windows, employer segments, company domains, cities, and remote cohorts.
- `career-navigator`: map a person's stated skills and experience to realistic roles, transferable strengths, gaps, and a learning roadmap.
- `job-discovery`: find and assess current openings against a candidate's constraints.
- `role-intelligence`: understand role responsibilities, requirements, and differences using employer postings.
- `project-advisor`: shape a portfolio project around recurring employer work and clear evaluation.
- `application-coach`: tailor application materials and preparation to a selected role or listing.

Skills can be combined when the agent has them installed. For example, use career navigation to choose a target, market intelligence to validate demand, project advising to build evidence for a skill gap, then job discovery and application coaching for a suitable opening. Each skill remains usable on its own; optional handoffs are not required.

## Example requests

- “Compare AI Engineer and ML Engineer demand in Bengaluru this week, including shared skills and work focus.”
- “I have Python, SQL, and one year of analytics experience. Which AI or data roles should I target, and what should I learn next?”
- “Find recent remote-in-India ML Engineer openings that ask for at most two years of experience.”
- “Suggest a small portfolio project for AI Engineer roles and show how I can evaluate it.”

## Privacy and evidence boundaries

The MCP client sends tool requests to AIMLJobs. Share only the candidate details needed for the requested comparison or advice; never send private résumé content or full application documents to MCP tools. Use a minimal skills and experience summary, and use the client’s OAuth flow rather than sharing account credentials in chat. Review the AIMLJobs [privacy policy](https://www.aimljobs.in/privacy) and the client’s own data controls for details about account and conversation handling.

Answers describe postings returned for the selected roles, filters, dates, and available coverage; they are not a census of all hiring. Posting counts do not prove hiring outcomes or guarantee role fit. Short windows cannot establish long-term trends. Skill mention counts do not prove skill co-occurrence or proficiency. Employer experience fields may be missing, and search bands are filters that require checking against each listing. Available tools do not establish market-wide compensation, ghost-job intent, or application success. Use employer links to confirm details and apply directly.
