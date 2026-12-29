# Company Contact List Finder - URL to Employee Emails & LinkedIn

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-246DFF?style=for-the-badge)](https://apify.com/anshumanatrey/company-contact-list?fpr=free-access) [![Add to Claude](https://img.shields.io/badge/Add%20to-Claude-D97757?style=for-the-badge)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Company%20Contact%20List%20Finder&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fcompany-contact-list) [![API examples](https://img.shields.io/badge/API-examples-24292F?style=for-the-badge)](examples)

This repo is the public home of the [Company Contact List Finder - URL to Employee Emails & LinkedIn](https://apify.com/anshumanatrey/company-contact-list?fpr=free-access) actor on Apify: its docs, API examples in [`examples/`](examples), MCP setup and issues. The actor runs on Apify; its source code is private.
In Gemini CLI: `gemini extensions install https://github.com/AnshumanAtrey/company-contact-list` (asks for your Apify API token). Links to apify.com on this page carry a referral code that credits the author.

Company Contact List Finder turns a company's website URL into a contact list of the people who work there: name, position, work email, phone, LinkedIn, X (Twitter) and GitHub, one row per person. It also returns the company's shared mailboxes, phone numbers, social profiles and email format. Add a person's name, and it looks for that one person only.

Use it to find the employees of a company, as a work email finder by domain or as a decision maker finder, for sales, recruiting, partnerships and research. The result is a company employee list, a company email list and a website contact list in one table. No contact database is behind it. Each run reads the company's website, LinkedIn's public pages, Google, GitHub and public email sources at that moment, and every email says where it was published or how it was built. No login, no cookies, no API key. Start it from the form, the API, Python, JavaScript, n8n, Make, Zapier or an AI assistant, and export JSON, CSV or Excel. It costs $0.005 per contact and $0.05 per company, and a company or a person that is not found is free.

**⚡ Start in 60 seconds**

**[1] → Get a free Apify account:** [Create account](https://apify.com/anshumanatrey/company-contact-list?fpr=free-access) (referral link: it credits this actor's author and costs you nothing). $5 of free usage every month, no card. That covers about 28 companies with 25 people each.

**[2] → Connect it to your AI**, signed in with that same Apify account.

One click:

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Company%20Contact%20List%20Finder&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fcompany-contact-list) [![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=company-contact-list&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9YW5zaHVtYW5hdHJleS9jb21wYW55LWNvbnRhY3QtbGlzdCJ9) [![Add to LM Studio](https://img.shields.io/badge/Add_to-LM_Studio-4338CA?style=for-the-badge&logo=lmstudio&logoColor=white)](https://lmstudio.ai/install-mcp?name=company-contact-list&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9YW5zaHVtYW5hdHJleS9jb21wYW55LWNvbnRhY3QtbGlzdCJ9) [![Add to Kiro](https://img.shields.io/badge/Add_to-Kiro-7C3AED?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTEyIDIuNWE3LjUgNy41IDAgMCAwLTcuNSA3LjV2MTAuNmwyLjUtMS42IDIuNSAxLjYgMi41LTEuNiAyLjUgMS42IDIuNS0xLjYgMi41IDEuNlYxMEE3LjUgNy41IDAgMCAwIDEyIDIuNXpNOS4zIDExLjVhMS4zIDEuMyAwIDEgMSAwLTIuNiAxLjMgMS4zIDAgMCAxIDAgMi42em01LjQgMGExLjMgMS4zIDAgMSAxIDAtMi42IDEuMyAxLjMgMCAwIDEgMCAyLjZ6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D&logoColor=white)](https://kiro.dev/launch/mcp/add?name=company-contact-list&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fcompany-contact-list%22%7D)

One command:

- ![Claude Code](https://img.shields.io/badge/Claude_Code-1_command-1F1A17?style=for-the-badge&logo=claude&logoColor=D97757) `/plugin install company-contact-list --marketplace AnshumanAtrey/company-contact-list` (the tool plus a skill with the plan below), or `claude mcp add --transport http company-contact-list "https://mcp.apify.com?tools=anshumanatrey/company-contact-list"`; then run `/mcp` to sign in
- ![Codex](https://img.shields.io/badge/Codex-1_command-111111?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTQgNmw2IDYtNiA2IiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIuNiIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPHBhdGggZD0iTTEyLjUgMThoNy41IiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIuNiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8%2BPC9zdmc%2B&logoColor=white) `codex mcp add company-contact-list --url "https://mcp.apify.com?tools=anshumanatrey/company-contact-list"`, then `codex mcp login company-contact-list`
- ![VS Code](https://img.shields.io/badge/VS_Code-1_command-0078D4?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTE3LjUgMi41IDkgMTAuMyA0LjcgNyAzIDcuOXY4LjJsMS43LjlMOSAxMy43bDguNSA3LjggMy41LTEuN1Y0LjJ6TTUgMTQuOVY5LjFsMyAyLjl6bTEyLjMgMS44TDEyIDEybDUuMy00Ljd6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D&logoColor=white) `code --add-mcp '{"name":"company-contact-list","type":"http","url":"https://mcp.apify.com?tools=anshumanatrey/company-contact-list"}'`, then start it from MCP: List Servers and sign in
- ![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-1_command-1A56DB?style=for-the-badge&logo=googlegemini&logoColor=white) `gemini extensions install https://github.com/AnshumanAtrey/company-contact-list`

By hand:

- **Claude**, if the button opens Connectors without a form: Add → Add custom connector → paste the URL below → Add → sign in to Apify
- ![ChatGPT](https://img.shields.io/badge/Add_to-ChatGPT-0F0F0F?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTQgNS41QTIuNSAyLjUgMCAwIDEgNi41IDNoMTFBMi41IDIuNSAwIDAgMSAyMCA1LjV2OGEyLjUgMi41IDAgMCAxLTIuNSAyLjVIMTBsLTUgNHYtNC4yQTIuNSAyLjUgMCAwIDEgNCAxMy41eiIgZmlsbD0id2hpdGUiLz48L3N2Zz4%3D&logoColor=white) Plugins → Add → Add custom MCP server → paste the URL below, OAuth → tick "I understand" → Create as a plugin → sign in to Apify (a work account may need its admin to allow custom servers)
- ![Perplexity](https://img.shields.io/badge/Add_to-Perplexity-1A7F8E?style=for-the-badge&logo=perplexity&logoColor=white) Computer → Plugins → Add custom → Import plugin from GitHub → paste `https://github.com/AnshumanAtrey/company-contact-list` → sign in to Apify
- **Any other AI app:** add a remote MCP server with `https://mcp.apify.com?tools=anshumanatrey/company-contact-list`
- **Apify AI or Apify's MCP server:** ask for `anshumanatrey/company-contact-list` by its ID

**[3] → Paste this prompt**:

```text
Find the people who work at a company with Company Contact List Finder (anshumanatrey/company-contact-list).
1. Ask me for the company websites, whether I want everybody or one person by name, and how many people per company. Tell me the most it can cost ($0.05 per company and $0.005 per person), then wait for my OK.
2. Run ONE search with all the websites together. No test runs, no repeats.
3. Fetch every row the run returns, not just the first page, and show them all: I pay for each one. Group by company, those who work there now first: name, position, email and whether it was found or built, phone, LinkedIn, X and GitHub. Add the company's shared emails and phones.
```

Pay per event: **$0.005 per contact** (a person with at least one way to reach them) and **$0.05 per company searched**.

✅ Everybody, not only decision makers · ✅ Every row says why · ✅ Small companies count too · ✅ Nothing found is free

| Actor | 25 people with an email | Notes |
|---|---|---|
| harvestapi/linkedin-company-employees | $0.32 ($0.22) | $0.02 of it once per run |
| vdrmota/contact-info-scraper, leads add-on | $2.51 ($0.11) | $0.10 a person on the free plan, $0.005 on the first paid plan |
| b2bsearch/domain-to-decision-makers | $0.20 ($0.18) | Decision makers only |
| b2bsearch/company-employees | $0.23 ($0.15) | $0.30 when everybody has social links, $0.55 with a phone too |
| snipercoder/decision-maker-email-finder | $0.03 ($0.02) | Decision makers only |
| **This actor** | **$0.18 ($0.15)** | X, GitHub and website phones included |

[Full comparison of 7 actors, and where others are cheaper ↓](#how-does-the-price-compare-with-other-company-contact-finders)

🛠 Something off? [Open an issue](https://apify.com/anshumanatrey/company-contact-list/issues/open?fpr=free-access) → we reply within hours.

## What does it do?

For every website you enter, it asks these sources at the same time and joins what they say about each person:

| Source | What comes from it |
|---|---|
| Company website | People on the team, about, contact, careers and legal pages with their positions, direct emails, phones and linked profiles. The authors of a WordPress site. Shared mailboxes and phone numbers. |
| LinkedIn, public pages only | The company's page with its head count and a few of its people, and every profile LinkedIn shows without a login, which names the current employer. |
| Google | LinkedIn profiles that name the company, with headline and town. |
| GitHub | Public members of the company's organization and people who sign code with a work email, with the X account and website on their profile. |
| Public email sources, through [MailAccess](https://github.com/KatrielMoses/MailAccess) (open source, MIT) | Addresses in public keys, package registries, security.txt files and web archives, and how companies write their addresses. |
| FastPeopleSearch, only when you switch it on | US personal phones and private emails. |

- **One person, one row.** Mike Doe on the website and Michael J. Doe on GitHub become one row with both sources.
- **Emails that are published come first.** When nobody published one, it is built the way the company writes its addresses, and only when known addresses show that format. The row then says `built` and how many addresses prove the format.
- **WordPress authors with proof.** Many company sites list their authors with a fingerprint of their email address. The actor compares it with the usual ways to write a work address, which settled the exact address for 56 of 63 authors on three sites (2026-12-25), without touching a mailbox.
- **Staff, not everybody on the website.** Event speakers, quoted customers, investors and people whose title names another company are told apart from the people who work there and are not returned.
- **People who are left out are listed too.** Somebody whose open LinkedIn profile names another employer is not returned. The run summary gives the name and the reason.

## How is it different from other company contact finders?

- **Everybody, not only decision makers.** Founders and directors, but also the project manager, the engineer and the office manager.
- **Every row says why.** Which page names the person, whether they work there today, and where the email was published or how it was built.
- **Small companies count too.** A five-person firm that no contact database lists still has a website.
- **Nothing found is free.** A misspelled domain, a person who does not work there and people known by name only cost $0.

The table holds the actors on the Apify Store that take a company and return its people with an email of their own, with 100 or more users in the last 30 days on 2026-12-25, ordered by users. Facts are from each actor's own page. Lead databases that you search with filters (job title, industry, place, company domain) are not in it: they cost $0.0005 to $0.003 per person and return what their database holds.

| Actor | You enter | Who comes back | Contacts per person | Where it comes from |
|---|---|---|---|---|
| **This actor** | Website, or a name at a website | Everybody it finds, up to 500 | Work email, phone, LinkedIn, X, GitHub, US personal phone (option) | Live public pages, named on every row |
| [harvestapi/linkedin-company-employees](https://apify.com/harvestapi/linkedin-company-employees?fpr=free-access) | LinkedIn company link | Everybody on LinkedIn, with many filters | Email, LinkedIn | LinkedIn, plus an email search |
| [vdrmota/contact-info-scraper](https://apify.com/vdrmota/contact-info-scraper?fpr=free-access), with its leads add-on | Website | Employees, by department if you like | Email, phone, LinkedIn | Not stated for the add-on |
| [b2bsearch/domain-to-decision-makers](https://apify.com/b2bsearch/domain-to-decision-makers?fpr=free-access) | Website | Founders, C-level, VPs, directors | Email, LinkedIn, X, GitHub | Its own contact database |
| [b2bsearch/company-employees](https://apify.com/b2bsearch/company-employees?fpr=free-access) | Website | Current staff, or the titles you name | Email, phone, LinkedIn, X, Facebook, GitHub | Its own contact database |
| [snipercoder/decision-maker-email-finder](https://apify.com/snipercoder/decision-maker-email-finder?fpr=free-access) | Website | Decision makers of the level you pick | Email, phone, LinkedIn | Not stated |
| [memo23/email-finder](https://apify.com/memo23/email-finder?fpr=free-access) | Website and job titles, or a name at a website | People on the company's team pages with those titles | Email checked with the mail server, LinkedIn | The company's website, named on every row |
| [pequod-labs/company-decision-maker-finder](https://apify.com/pequod-labs/company-decision-maker-finder?fpr=free-access) | Website | Decision makers | Email checked with the mail server, phone, LinkedIn | Live public pages, named on every row |

Where the others are the better pick: harvestapi for the full staff list of a large company, b2bsearch or a lead database for an answer within seconds and a lower price when you want only a few people per company, memo23 or pequod-labs when every email must be checked with the mail server.

## When should I use it?

- **Sales and partnerships**: turn a list of target websites into people with a position, an email and a LinkedIn profile.
- **Recruiting**: see who works in a team, with GitHub accounts for engineers.
- **One person you want to reach**: enter "Jane Doe, acme.com" and get her work email, LinkedIn, X and GitHub.
- **Filling in a CRM**: add emails, phones and profiles to companies you already have by domain.
- **Due diligence, journalism and OSINT**: see who stands behind a company, with a source for every claim.

## How much does it cost to find a company's employees and their emails?

Pay per event: **$0.005 per contact** (a person with at least one way to reach them) and **$0.05 per company searched**. No start fee, no monthly fee, platform usage included. On larger Apify plans a contact costs less: $0.0045 on Scale and $0.004 on Business and above.

| Run | Charged | Price |
|---|---|---|
| One company, 25 people (the default) | 1 company + 25 contacts | $0.175 |
| 20 companies, 10 people each | 20 companies + 200 contacts | $2.00 |
| One person at one company | 1 company + 1 contact | $0.055 |
| A domain without a website, a company with nothing public, or a person nobody names there | nothing | $0 |
| People known by name only | nothing for those rows | $0 |
| US personal phones, only when switched on | $0.016 per person with a phone ($0.0144 on Scale, $0.0128 on Business and above) | 10 phones: $0.16 |

Apify's free $5 monthly credit covers about 28 companies with 25 people each. A maximum cost set on the run is kept: the run stops before a company it does not cover and says which ones are left.

## How does the price compare with other company contact finders?

List price for one company with 25 people returned, each with an email, on the Apify free plan on 2026-12-25. The inclusion rule is the one above. In brackets: the lowest price on a paid Apify plan.

| Actor | 25 people with an email | Notes |
|---|---|---|
| **This actor** | **$0.18 ($0.15)** | X, GitHub and website phones included |
| harvestapi/linkedin-company-employees | $0.32 ($0.22) | $0.02 of it once per run |
| vdrmota/contact-info-scraper, leads add-on | $2.51 ($0.11) | $0.10 a person on the free plan, $0.005 on the first paid plan |
| b2bsearch/domain-to-decision-makers | $0.20 ($0.18) | Decision makers only |
| b2bsearch/company-employees | $0.23 ($0.15) | $0.30 when everybody has social links, $0.55 with a phone too |
| snipercoder/decision-maker-email-finder | $0.03 ($0.02) | Decision makers only |
| memo23/email-finder | $0.51 ($0.51) | $1.26 when the mail server confirms every address |
| pequod-labs/company-decision-maker-finder | $0.20 ($0.16) for one decision maker | Checked with the mail server |

## Which inputs does it take?

Only the websites are required. Everything else has a working default.

| Field | Default | What it does |
|---|---|---|
| Company websites (`companies`) | required | One per line. Takes domains, links, several domains split by commas, and work emails. Write a name beside a domain to get that person only: Jane Doe, acme.com |
| Only this person (`personName`) | everybody | A first and last name to look for at every company in the list. |
| People per company (`maxPeople`) | 25 | 1 to 500. Those proven to work there now come first. The form starts at 5. |
| US personal phones (`usPhones`) | off | Adds US personal phones and private emails from FastPeopleSearch when exactly one person of that name is listed in the person's town or state. |

Example input (the form's starting input):

```json
{"companies": ["posthog.com"], "maxPeople": 5}
```

## What does the output look like?

One row per person and one row per company. The person below is made up, the fields and wording are real:

```json
{
  "rowType": "person",
  "companyName": "Acme",
  "companyDomain": "acme.com",
  "name": "Jane Doe",
  "jobTitle": "Head of Sales",
  "location": "Austin, Texas, United States",
  "email": "jane.doe@acme.com",
  "emailStatus": "built",
  "emailNote": "Built as first.last@acme.com, the style of 5 of 6 addresses found in this run. Nobody checked the mailbox",
  "phone": "+15125550123",
  "linkedinUrl": "https://www.linkedin.com/in/jane-doe-example",
  "xUrl": "https://x.com/janedoe_example",
  "githubUrl": null,
  "current": "yes",
  "worksThere": "Named on the company's website",
  "foundIn": ["Company website", "Google"],
  "sourceLinks": ["https://acme.com/team", "https://www.linkedin.com/in/jane-doe-example"]
}
```

| Field | What it holds |
|---|---|
| Person or company (`rowType`) | `person`, or `company` for what belongs to nobody in particular |
| Full name (`name`), Position or headline (`jobTitle`), City or region (`location`) | The position is the one on the website, else the headline the person wrote on LinkedIn |
| Work email (`email`), Found or built (`emailStatus`), Proof of the email (`emailNote`) | The best address, whether it was `found` or `built`, and where or how |
| More emails (`otherEmails`), More phones (`otherPhones`) | Everything else that was found |
| Phone number (`phone`) | The person's phone on the website, or the company's main number |
| US phones (`personalPhones`), Private emails (`personalEmails`), Which record (`personalNote`) | From the US people-search record, with its link, only when switched on. The note also says when the site did not open |
| LinkedIn page (`linkedinUrl`), X or Twitter (`xUrl`), GitHub profile (`githubUrl`), Own websites (`websites`) | Profiles and personal sites |
| Works there now (`current`) | `yes`: the website, the company's LinkedIn page or their open profile shows it. `likely`: their LinkedIn headline names the company. `unknown`: only an email, an author page or a code commit, which can be old |
| Why listed here (`worksThere`), Sources (`foundIn`), Source pages (`sourceLinks`) | What ties the person to the company |
| Staff on LinkedIn (`headcount`), Email format (`emailStyle`), People counted (`peopleFound`) | Company rows: size, format such as first.last@acme.com with its proof, and how many people were found in all |
| Remarks (`note`), Time of the search (`checkedAt`) | More people than your limit, a source that did not answer, why nothing was found |

The dataset has two views, Contacts and Proof and more details. The `OUTPUT` record says what each source answered for each company and lists the people left out with the reason.

## How fast is it?

One company takes about 1 to 5 minutes, and four companies are looked up at the same time. After five minutes a company is closed: what was found by then is returned, and the row names any source that did not finish.

| Run on 2026-12-25 | Time |
|---|---|
| 5 people at one software company with 250 staff | 1 minute 40 seconds |
| 25 people at one consulting firm with 80 staff | 3 minutes 17 seconds |
| 25 people at each of 3 companies, 75 in all | 4 minutes 44 seconds |

The first two are whole runs on Apify, the third on the maintainer's computer before the first release. Most of the wait is for Google, which opens hidden LinkedIn links one at a time.

## Common questions

### How many of a company's people does it find?

Nine companies of different sizes, each searched on 2026-12-25 with the default of 25 people. The last column is how many the actor found in all, so you can raise the limit to get them:

| Company | Staff LinkedIn counts | People found |
|---|---|---|
| Immigration law firm in Chicago | 9 | 13, four of them known only as authors on its site |
| Marketing agency in Boston | 41 | 59, among them former staff |
| Building permit consultants in Chicago | 80 | 36 |
| Event company in Washington, DC | 107 | 9 |
| Injury law firm in Chicago | 167 | 60 |
| Online training company in Texas | 199 | 39 |
| Software company with an open-source product | 250 | 77 |
| Tutoring nonprofit with many volunteers | 461 | 32 |
| Outsourced accounting firm | 1,796 | 47 |

Small companies come out almost whole. For a large one, expect tens of people, not thousands: Google shows about 28 per search, so the actor adds searches by kind of work until your limit is reached. A company that shows few people on its website and in Google, like the event company, stays small.

### How do I find somebody's work email from their name and company?

Enter the name beside the website, such as Jane Doe, acme.com. The actor looks for that person on the company's site, LinkedIn, X and GitHub, and returns the published address or builds one in the company's format. A person who is not found there is free.

### Are the emails verified?

`found` means a public page shows the address or proves it. `built` means it was made from the name in the company's format, and the row says how many known addresses follow that format. No mail server is contacted, so run built addresses through an email verifier before a large mailing. Two people whose names give the same address get none, and volunteers, students and retired people get none either, because they seldom have a work address. The row says so.

### Does it find people who left the company?

Sometimes. An old blog post or code commit keeps a name and an email online. Works there now (`current`) tells them apart: `yes`, `likely` or `unknown`, and rows with `yes` come first.

### Why is a position or a LinkedIn link missing?

LinkedIn hides the position on many public profiles and Google hides some profile links. The field stays empty instead of holding a guess.

### Do I need a LinkedIn account, cookies or an API key?

No. The actor reads only what LinkedIn, Google and GitHub show to everybody, and no account of yours is involved.

### Where do the US personal phones come from?

From FastPeopleSearch, a public US people-search site. They are off by default. A record is used only when the site lists exactly one person of that name in the town or state where the person lives, and the row links the record, so you can check it. When the site does not open for somebody, the row says so and nothing is charged for it. Personal phones are for people in the US only, and common names mostly give nothing.

### What may I use the results for?

For lawful business contact, recruiting and research. Names and contacts are personal data in many countries, so follow the laws that apply to you, such as GDPR, CCPA, CAN-SPAM and the TCPA, and delete people who ask for it. This is not a consumer report under the FCRA: do not use it to decide on employment, credit, insurance or tenancy.

### Can I run it on a list of companies?

Yes. Put every website in the one list. Four companies are looked up at the same time, rows are saved as soon as a company is done, and a run that Apify moves to another machine goes on where it was without charging twice. A run may take up to 4 hours, enough for about 200 companies. When the time or your maximum cost runs out, the run ends by itself and lists the companies that are left.

### Can I call it from code or an AI agent?

Yes. Use the Apify API or the Python and JavaScript clients (the API tab shows ready code), n8n, Make and Zapier, or the Apify MCP server, where agents see every field by its JSON key.

## Limitations

- No mailbox is checked. Built addresses can bounce.
- Companies that share their name with others return fewer people: when most profiles under that name belong to another company, people whose employer cannot be confirmed are left out and listed in the run summary.
- Large companies come back in part (see the table above).
- LinkedIn shows about 4 in 10 profiles without a login. For the others, Google's line about the profile is used.
- X accounts come from the company's website, GitHub profiles and, when you ask for one person, a Google search.
- A website that needs JavaScript to show its people gives fewer of them. The other sources still answer.
- A source that is down or slow is named in the row's Remarks, so an empty field is not mistaken for "does not exist".

---

## About the maintainer (priority response within 1-2 hours)

Built and maintained by **Anshuman Atrey** ([@AnshumanAtrey](https://github.com/AnshumanAtrey)).

- Purple-team security researcher, 5x hackathon winner
- Founder of **Walrus Securitas** (AI cybersecurity SaaS) and **The Drone Syndicate** (autonomous defence drones)
- Author of more than 40 OSINT, lead and job data actors on the Apify Store

### Custom feature requests shipped within 1-2 hours (priority)

If you need a field, a filter or an output format this actor does not have, the maintainer adds it, typically within 1-2 hours for priority requests during active hours and within 24 hours overnight.

**Fastest contact channels (ranked by response speed):**
1. **LinkedIn DM** -> [linkedin.com/in/anshumanatrey](https://linkedin.com/in/anshumanatrey), typically under 1 hour during active hours
2. **GitHub issue** on this actor's repo
3. **Apify Console** DM to `@anshumanatrey`
4. **Email** via [atrey.dev](https://atrey.dev)

---

## Sibling actors by the same maintainer

| Actor | Use case |
|---|---|
| [linkedin-harvester](https://apify.com/anshumanatrey/linkedin-harvester?fpr=free-access) | Email -> best-match public LinkedIn profile URL + confidence score |
| [fastpeoplesearch-scraper](https://apify.com/anshumanatrey/fastpeoplesearch-scraper?fpr=free-access) | US name, phone or address -> people records with phones, emails, addresses, relatives |
| [theharvester-osint](https://apify.com/anshumanatrey/theharvester-osint?fpr=free-access) | Domain -> emails + subdomains + IPs from 69 public sources |
| [domain-history-contact-osint](https://apify.com/anshumanatrey/domain-history-contact-osint?fpr=free-access) | Dead or expired domain -> previous owner's emails, phones, people + orgs, source URL on every row |
| [holehe-email-osint](https://apify.com/anshumanatrey/holehe-email-osint?fpr=free-access) | Email -> registered accounts across 120+ platforms |
| [maigret-username-search](https://apify.com/anshumanatrey/maigret-username-search?fpr=free-access) | Username -> accounts on 5,000+ sites with profile details |
| [phoneinfoga-phone-osint](https://apify.com/anshumanatrey/phoneinfoga-phone-osint?fpr=free-access) | International phone -> country, footprint URLs, OSINT trail |
| [netintel](https://apify.com/anshumanatrey/netintel?fpr=free-access) | IP or domain -> unified WHOIS + DNS + GeoIP + ASN + ports |
| [global-job-search-api](https://apify.com/anshumanatrey/global-job-search-api?fpr=free-access) | Job title -> open jobs from 18 job boards in one run |

## Documentation

- Apify Store: https://apify.com/anshumanatrey/company-contact-list?fpr=free-access
- GitHub repo: https://github.com/AnshumanAtrey/company-contact-list
- MailAccess (the public email sources, MIT): https://github.com/KatrielMoses/MailAccess
- Changelog: [CHANGELOG.md](CHANGELOG.md)
- Issues / feature requests: open an issue on the GitHub repo or DM LinkedIn for the fastest response

## Last updated

2026-12-25 (version 1.0): first version
