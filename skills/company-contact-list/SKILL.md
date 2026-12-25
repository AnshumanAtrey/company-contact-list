---
name: company-contact-list
description: "Use when the user wants to find the people who work at a company. Runs the Company Contact List Finder - URL to Employee Emails & LinkedIn Apify actor through its MCP server: confirm the inputs, make one run, then fetch and show every row."
---

# Company Contact List Finder - URL to Employee Emails & LinkedIn

Paste a company website and get its employees with positions, work emails, phones, LinkedIn, X and GitHub, each with the page it came from. No login.

Follow this plan. It is the README prompt, in the user's words:

> Find the people who work at a company with Company Contact List Finder (anshumanatrey/company-contact-list).
> 1. Ask me for the company websites, whether I want everybody or one person by name, and how many people per company. Tell me the most it can cost ($0.05 per company and $0.005 per person), then wait for my OK.
> 2. Run ONE search with all the websites together. No test runs, no repeats.
> 3. Fetch every row the run returns, not just the first page, and show them all: I pay for each one. Group by company, those who work there now first: name, position, email and whether it was found or built, phone, LinkedIn, X and GitHub. Add the company's shared emails and phones.

## Using the tool

- The `company-contact-list` MCP server (`https://mcp.apify.com?tools=anshumanatrey/company-contact-list`) runs the Apify actor `anshumanatrey/company-contact-list`. The first call asks the user to sign in to Apify; runs bill to their account.
- A run returns a dataset ID and an item count. Fetch the rows with the dataset tool using a `limit` equal to the item count (page with `offset` past 100). The server suggests 20, but the user pays for every row, so show them all.
- Make one run with every input together; do not start test runs or one run per item.
- Price: Pay per event: **$0.005 per contact** (a person with at least one way to reach them) and **$0.05 per company searched**.
- No Apify account yet: https://apify.com/anshumanatrey/company-contact-list?fpr=free-access (Try for free: $5 of free usage every month, no card).
