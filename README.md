# Recruitment Lead Finder
AI-powered B2B lead generation automation for IT recruitment agencies.

## Overview
Recruitment Lead Finder automatically identifies companies that are hiring IT professionals, analyzes their hiring signals, evaluates their relevance to recruitment services, and stores prioritized company records in Google Sheets.

The workflow uses real job postings rather than mock data. It can run manually for testing or automatically on a daily schedule.

## Business Objective
The goal is to reduce manual prospecting for recruitment agencies by identifying potential B2B clients based on publicly available hiring signals.

The target audience is companies hiring IT specialists, particularly small and medium-sized businesses. The system identifies potential clients, not job candidates.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| n8n | Workflow orchestration and scheduling |
| Python | Data processing and lead scoring |
| TheirStack API | Job postings and company data |
| Qwen LLM | AI-powered lead qualification |
| JSON Schema | Structured AI output validation |
| Google Sheets | Lead storage and management |
| OAuth 2.0 | Google account authorization |
| Docker Compose | Container orchestration |

## Workflow Architecture
![Recruitment Lead Finder Workflow](docs/workflow.png)

How It Works
1. Collect Job Postings
The HTTP Request node retrieves job postings and associated company profiles from TheirStack:
```http
POST https://api.theirstack.com/v1/jobs/search
```

The workflow searches for relevant IT roles, including software engineers, backend and frontend developers, QA engineers, DevOps engineers, data engineers, and AI/ML engineers.

Current search configuration:
| Parameter | Value |
| --- | --- |
| Publication age | Last 30 days |
| Results per execution | 5 job postings |
| Geographic restriction | None |

The result limit is intentionally small to control API credit consumption during the MVP stage. Search filters and result limits can be adjusted in the HTTP Request node.

2. Normalize Jobs
A Python Code node validates the API response, splits the job array into individual records, skips incomplete or blurred records, and extracts relevant fields.

The normalized records include job IDs, company identifiers, company domain, website, industry, country, employee count, job titles, publication dates, technologies, descriptions, and source URLs.
3. Aggregate Companies
Job postings are grouped by company. Duplicate job IDs are ignored within each execution.

Company identification follows this order:
1. TheirStack company ID.
2. Company domain, if the ID is unavailable.
3. Normalized company name and country code as a fallback.
This reduces redundant AI calls when multiple job postings belong to the same company.
4. AI Qualification
A Basic LLM Chain uses Qwen through an OpenAI-compatible Chat Model connection. A Structured Output Parser defines the expected response schema.

The model analyzes company information and job descriptions and returns:
- Company type: direct employer, recruitment agency, or unknown.
- Relevance to IT recruitment services.
- Hiring complexity.
- Evidence-based hiring signals.
- AI score from 0 to 20.
- Qualification reasoning and confidence level.
The prompt instructs the model to treat external job descriptions as untrusted data, avoid inventing information, and distinguish hiring signals from confirmed purchase intent.

5. Merge Company and AI Data
The Attach Company Key node uses n8n item linking to associate the AI result with its original company record.

The Merge node then joins both data streams using company_key, rather than relying on record position.
6. Lead Scoring
A Python Code node calculates the final lead score using deterministic business rules combined with AI qualification.

| Criterion | Rule | Points |
| --- | --- | ---: |
| Company type | Direct employer | 20 |
| Company size | 11–500 employees | 20 |
| Company size | 501–1,000 employees | 15 |
| Company size | 1–10 or more than 1,000 employees | 10 |
| Company size | Unknown | 0 |
| Hiring activity | 5 or more sampled vacancies | 25 |
| Hiring activity | 3–4 sampled vacancies | 20 |
| Hiring activity | 2 sampled vacancies | 15 |
| Hiring activity | 1 sampled vacancy | 10 |
| Vacancy freshness | Latest posting within 7 days | 15 |
| Vacancy freshness | 8–14 days | 10 |
| Vacancy freshness | 15–30 days | 5 |
| AI qualification | Target fit and hiring complexity | 0–20 |

The maximum score is 100. For unknown or unavailable criteria, the corresponding rule-based component receives zero points.

| Priority | Score or condition |
| --- | --- |
| **HOT** | 80–100 |
| **WARM** | 60–79 |
| **COLD** | 0–59, for otherwise valid leads |
| **REVIEW** | Unknown company type, low confidence, missing relevance, or invalid AI score |
| **REJECTED** | Recruitment agency or explicitly irrelevant company; final score is zero |

Installation and Configuration
Prerequisites
- Docker and Docker Compose
- TheirStack API key
- Qwen API key and OpenAI-compatible base URL
- Google account and Google Cloud project
1. Configure Environment Variables
From the project directory:

### 1. Configure Environment Variables

Create a local environment file:

```bash
cp .env.example .env
```

Set the required variables:

```dotenv
N8N_ENCRYPTION_KEY=your_generated_encryption_key
N8N_RUNNERS_AUTH_TOKEN=your_generated_runner_token
GENERIC_TIMEZONE=Europe/Istanbul
TZ=Europe/Istanbul
```

Generate two separate random secrets using:

```bash
openssl rand -hex 32
openssl rand -hex 32
```

Keep the encryption key unchanged for an existing n8n instance,
because it is used to encrypt stored credentials.

## 2. Start the Services
```bash
docker compose up -d
docker compose ps
```
The project uses matching versions of n8n and its external task runner (2.50.11 in the tested environment). The Python runner configuration allows the standard library module datetime for vacancy freshness calculations.

Open n8n at http://localhost:5678 and create a local owner account if prompted.

## 3. Import the Workflow
Import the exported workflow JSON from the workflows/ directory into n8n.

Configure or reassign credentials for the nodes. Credentials are not included in the workflow distribution.
## 4. Configure TheirStack
Create an API key in TheirStack and configure an n8n Header Auth credential:
| Field | Value |
| --- | --- |
| Header name | `Authorization` |
| Header value | `Bearer YOUR_API_KEY` |

Restrict the search result limit to fit the available API credits.
## 5. Configure Qwen
In the OpenAI Chat Model node, create credentials using the Qwen API key and the provider's OpenAI-compatible base URL.
- Model: qwen3.8-flash
- Use Responses API: OFF
- Temperature: 0.1 (where supported)
## 6. Configure Google Sheets
   1. Create a Google Cloud project and enable Google Sheets API and Google Drive API.
   2. Configure the OAuth consent screen, add your Google account as a test user if applicable, and create a Web application OAuth client.
   3. Add the redirect URI displayed by your n8n instance. The tested local configuration uses:
```text
http://localhost:5678/rest/oauth2-credential/callback
```
   4. Add the Client ID and Client Secret to the n8n Google Sheets OAuth2 credential and authorize your Google account.
   5. Create a spreadsheet named Recruitment Lead Finder with a worksheet named Leads.
   6. Paste the following tab-separated header row into cell A1:
```tsv
company_key	company_name	company_domain	company_website	company_industry	company_country	employee_count	vacancy_count	reported_num_jobs	positions	locations	company_type	is_relevant	hiring_complexity	confidence	type_score	size_score	activity_score	freshness_score	ai_score	lead_score	priority	hiring_signals	reasoning	latest_job_date	job_urls	source	scored_at	scoring_version
```

   7. In the Google Sheets node, select your spreadsheet and worksheet, choose Append or Update Row, set Map Automatically, and use company_key as the matching column.
## 7. Run the Workflow
Manual execution: Use the Manual Trigger to test the complete pipeline.

Scheduled execution: The intended daily schedule is 09:00 in the Europe/Istanbul time zone. Publish the workflow to activate the Schedule Trigger.

Remove pinned development data before the end-to-end manual test and keep the local Docker environment running for scheduled execution.

## Testing and Results
The following functionality has been verified during development:
| Test | Result |
| --- | --- |
| Retrieval of real job postings | Passed |
| Python normalization and company aggregation | Passed on the sampled records |
| AI qualification and structured output | Passed |
| Merge using company keys | Passed |
| Rule-based lead scoring | Passed |
| Google Sheets insertion | Passed |
| Repeated sequential write with the same five company keys | Passed; five rows remained |
| Manual end-to-end execution with fresh API data | Passed; the sheet grew from five to ten company records |
| Scheduled end-to-end execution | Passed on December 17, 2026, at 19:00 (Europe/Istanbul) |

For example, the real company ClusterVision received a score of 82/100 (HOT) during the initial scoring test. The final score reflects the sampled hiring evidence and the configured scoring rules.

## Security and Limitations
- API keys and OAuth credentials must be configured separately in n8n; do not commit secrets, the local .env file, credential exports, or sensitive execution data to Git.
- Check exported workflows for embedded headers, credentials, private spreadsheet references, and pinned data before sharing.
- The MVP is limited by the data provider's API credits, rate limits, and selected search filters.
- Company identifiers may change when fallback identification is used; deduplication is not a database-level uniqueness guarantee.
- The current workflow scores vacancies found in each execution rather than all vacancies across historical runs.
- Google OAuth in Testing mode may require reauthorization after seven days.
- Scheduled execution requires Docker to remain running and the host computer to stay awake.
- AI qualification is an evidence-based estimate of relevance, not confirmation of a company's intention to purchase services.