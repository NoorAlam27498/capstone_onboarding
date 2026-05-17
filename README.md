# LOOM VIDEO LINKS:
## workflow 1) https://www.loom.com/share/88c1d1aa4b724f4d95b00a188881f94c
## workflow 2) https://www.loom.com/share/6493656547f04c009d7a332f94963e32
## workflow 3) https://www.loom.com/share/3b4f714cdac54814aa624f5d8616833d
## workflow 4) https://www.loom.com/share/fc0a1cf7785347d891c8b597e7305689
## workflow 5) https://www.loom.com/share/34e8b369eebe42fa9fef0e41c34fb011

# Capstone Project: Enterprise Automation Suite with n8n

## Project Overview

This repository contains **5 production-grade n8n workflows** demonstrating advanced automation patterns including error handling, circuit breaker architecture, LLM integration, and human-in-the-loop approval processes.

| Workflow                                                 | Purpose                      | Key Features                            |
|----------------------------------------------------------|------------------------------|-----------------------------------------|
| [CSV Parser](#workflow-1-csv_parser)                     | Ingest CSV leads             | Auto column detection, email validation |
| [API Integration](#workflow-2-api_integration)           | Batch data enrichment        | Pagination, retry logic, rate limiting  |
| [Lead Scoring](#workflow-3-lead_scoring)                 | Score & qualify leads        | Business rules, blacklist, upsert       |
| [Master Error Handler](#workflow-4-master_error_handler) | Centralized error management | Dead Letter Queue, Circuit Breaker      |
| [RFP Analyzer](#workflow-5-rfp_analyzer)                 | AI document analysis         | Groq LLM, human approval workflow       |

---

# Environment Variables

Create a `.env` file with these placeholders. Note that actual credentials are stored directly in n8n's Credentials section, not in the workflow JSON.

```bash
# NocoDB Configuration (All Workflows)
NOCODB_API_TOKEN=YOUR_NOCODB_TOKEN
NOCODB_WORKSPACE_ID=w69aa4z8

# Workflow 1: CSV Parser
NOCODB_PROJECT_ID_LEADS=pvmysym6w5csfge
NOCODB_TABLE_LEADS=m4wk3g0pviqckji
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/YOUR_WEBHOOK_ID

# Workflow 2: API Integration
JSONPLACEHOLDER_URL=https://jsonplaceholder.typicode.com
GENDERIZE_API_URL=https://api.genderize.io
BATCH_SIZE=50
MAX_RECORDS=500
RETRY_COUNT=1
BATCH_DELAY_MS=1000
RETRY_WAIT_MS=5000

# Workflow 3: Lead Scoring
NOCODB_PROJECT_ID_SCORING=pl4psyj5llc7l9r
NOCODB_BLACKLIST_TABLE=mrpdkb6id4iomxh
NOCODB_LEADS_TABLE=mpnk7tlhwmrgtvc

# Workflow 4: Master Error Handler
DISCORD_ERROR_WEBHOOK=YOUR_DISCORD_ERROR_WEBHOOK_URL
NOCODB_DLQ_PROJECT=pl7pjf56f0m0x1l
NOCODB_DLQ_TABLE=moem1kde8ptbzi7
N8N_API_URL=http://localhost:5678/api/v1
N8N_API_KEY=YOUR_N8N_API_KEY
ERROR_THRESHOLD=10
TIME_WINDOW_MS=60000

# Workflow 5: RFP Analyzer
GOOGLE_DRIVE_FOLDER_ID=YOUR_SOURCE_FOLDER_ID
GOOGLE_DRIVE_PROCESSED_FOLDER=YOUR_PROCESSED_FOLDER_ID
GROQ_API_KEY=YOUR_GROQ_API_KEY
GROQ_MODEL=llama-3.3-70b-versatile
DISCORD_BOT_TOKEN=YOUR_DISCORD_BOT_TOKEN
DISCORD_GUILD_ID=YOUR_GUILD_ID
DISCORD_CHANNEL_ID=YOUR_CHANNEL_ID
NOCODB_RFP_PROJECT=pnyvd7cxistdpyk
NOCODB_RFP_TABLE=m2g6z0qa0zp1856
NOCODB_REJECTED_TABLE=mefvdiyka64d36a
RFP_MAX_CHARS=20000
APPROVAL_TIMEOUT_HOURS=24
```

---

# Credentials Storage

All sensitive credentials are stored directly in n8n's Credentials section, not embedded in the workflow JSON.

The following credential entries must be created in your n8n instance:

| Credential Name         | Type                    | Used In              |
|-------------------------|-------------------------|----------------------|
| Discord Webhook account | Discord Webhook API     | Workflow 1           |
| NocoDB Token account    | NocoDB API Token        | Workflows 1, 3, 4, 5 |
| Discord Bot account     | Discord Bot API         | Workflow 5           |
| Google Drive account    | Google Drive OAuth2 API | Workflow 5           |
| Groq account            | Groq API                | Workflow 5           |
| n8n account             | n8n API                 | Workflow 4           |

---

# Workflow 1: CSV_Parser

## Purpose

Ingests CSV files via webhook, parses them intelligently, stores valid leads in NocoDB, and sends Discord notifications.

---

## Node-by-Node Explanation

### Node 1: Webhook

- **Type:** `n8n-nodes-base.webhook`

#### Configuration

- HTTP Method: `POST`
- Path: `test-csv`
- Response Mode: `Webhook (default)`

#### Why used

Provides an HTTP endpoint for external systems to send CSV files. Webhooks are the standard pattern for async data ingestion.

---

### Node 2: Code in JavaScript

- **Type:** `n8n-nodes-base.code`

#### Configuration

- Mode: `Run Once For All Items`
- JavaScript: `~200 lines custom parser (see full code in workflow file)`

#### Why used

Native CSV node cannot handle:

- Base64-encoded binary data from webhooks
- Escaped line breaks (`\n` as literal characters)
- Quoted fields with commas inside
- Auto-detection of column names (name/email variants)
- Email validation with regex

#### Key logic implemented

- Binary extraction from webhook payload
- Line break normalization (`\n`, `\r\n`, `\\n`)
- Quote-aware CSV parsing
- Column auto-detection using variant arrays
- Email regex validation:

```javascript
/^[^\s@]+@[^\s@]+\.[^\s@]+$/
```

- Name capitalization

---

### Node 3: Create a row (NocoDB)

- **Type:** `n8n-nodes-base.nocoDb`

#### Configuration

- Authentication: `NocoDB Token account (stored in Credentials)`
- Operation: `Create`
- Workspace ID: `w69aa4z8`
- Project ID: `pvmysym6w5csfge`
- Table: `m4wk3g0pviqckji`
- Data mapping: `Auto-map input data`

#### Why used

NocoDB is an open-source Airtable alternative that provides REST API access. Storing leads here enables downstream analytics and CRM integration.

---

### Node 4: Discord

- **Type:** `n8n-nodes-base.discord`

#### Configuration

- Authentication: `Discord Webhook account (stored in Credentials)`
- Content:

```text
✅ New Lead: {{$json.firstName}} ({{$json.email}})
```

#### Why used

Provides real-time team notification when new leads are ingested. Discord webhooks are free and simple to configure.

---

## Data Flow

```text
Webhook POST → Code Node (Parse CSV) → NocoDB (Store Lead) → Discord (Notify Team)
```

---

## Potential Bottlenecks

- Entire CSV loaded into memory (optimize for files under 10MB)
- No batch processing for large CSVs (10k+ rows execute as single transaction)
- Console logging for skipped rows only (no persistent storage of failures)

---

# Workflow 2: API_Integration_and_Data_Transformation

## Purpose

Fetches 500 records from JSONPlaceholder API, deduplicates, filters valid entries, and enriches with gender data via Genderize.io API with retry logic.

---

## Node-by-Node Explanation

### Node 1: When clicking 'Execute workflow'

- **Type:** `n8n-nodes-base.manualTrigger`

#### Configuration

None

#### Why used

Provides manual execution for testing and demonstration. Can be replaced with a scheduled trigger for production.

---

### Node 2: Code in JavaScript (Initialize)

- **Type:** `n8n-nodes-base.code`

#### Configuration

- Static Data: `Global (persists across workflow executions)`

#### Why used

Initializes pagination state using n8n's static data feature. This preserves `page`, `allItems`, and `completed` across recursive calls.

#### Code

```javascript
const staticData = $getWorkflowStaticData('global');
staticData.page = 1;
staticData.allItems = [];
staticData.completed = false;
```

---

### Node 3: HTTP Request (JSONPlaceholder)

- **Type:** `n8n-nodes-base.httpRequest`

#### Configuration

- URL:

```text
https://jsonplaceholder.typicode.com/comments?_page={{ $json.page }}&_limit=50
```

- Response Format: `JSON`

#### Why used

Generic HTTP Request node allows calling any REST API. Dynamic expression `{{ $json.page }}` creates pagination.

---

### Node 4: Code in JavaScript1 (Accumulate)

- **Type:** `n8n-nodes-base.code`

#### Configuration

- Static Data: `Global`

#### Why used

Accumulates results across pagination pages. Checks if more pages exist (exactly 50 items received) and updates static data accordingly.

---

### Node 5: If (Has More)

- **Type:** `n8n-nodes-base.if`

#### Configuration

Condition:

```text
{{ $json.hasMore }} equals true
```

#### Why used

Creates the pagination loop. True branch goes back to HTTP Request; False branch continues to filtering.

---

### Node 6: Code in JavaScript2 (Filter & Deduplicate)

- **Type:** `n8n-nodes-base.code`

#### Why used

Complex data transformation:

- Filters records with non-empty name
- Valid email (contains `@`)
- Non-empty body
- Deduplicates by ID using JavaScript `Set`
- Limits to exactly 500 records

---

### Node 7: Loop Over Items (Split In Batches)

- **Type:** `n8n-nodes-base.splitInBatches`

#### Configuration

Default settings

#### Why used

Splits the 500 records into configurable batch sizes. Prevents overwhelming downstream APIs and enables rate limit compliance.

---

### Node 8: Code in JavaScript3 (Delay)

- **Type:** `n8n-nodes-base.code`

#### Why used

Adds `1000ms` delay between batches using:

```javascript
await new Promise(resolve => setTimeout(resolve, 1000))
```

Respects Genderize.io free tier rate limits.

---

### Node 9: HTTP Request1 (Genderize.io)

- **Type:** `n8n-nodes-base.httpRequest`

#### Configuration

- URL: `https://api.genderize.io`
- Send Query: `Yes`
- Query Parameter:

```text
name={{ $json.name.split(' ')[0] }}
```

- Retry on Fail: `No (handled manually)`
- On Error: `Continue Regular Output`

#### Why used

Generic HTTP call to Genderize.io. Extracts first name using `.split(' ')[0]`. Error handling is manual to enable custom retry logic.

---

### Node 10: Code in JavaScript4 (Retry Tracker)

- **Type:** `n8n-nodes-base.code`

#### Why used

Implements custom retry counter. Each failed item gets `retryCount++`.

Returns:

```text
shouldRetry: true if retryCount <= 1
```

This enables exactly one retry attempt.

---

### Node 11: If1 (Should Retry)

- **Type:** `n8n-nodes-base.if`

#### Configuration

Condition:

```text
{{ $json.shouldRetry }} equals true
```

#### Why used

Routes failed items back to `HTTP Request1` for retry.

Flow:

```text
True branch → Wait node → HTTP Request1
False branch → final processing
```

---

### Node 12: Wait

- **Type:** `n8n-nodes-base.wait`

#### Configuration

Default (no resume)

#### Why used

Pauses execution for `5 seconds` before retry. Prevents tight retry loops that could exacerbate API issues.

---

### Node 13: Code in JavaScript5 (Final Processing)

- **Type:** `n8n-nodes-base.code`

#### Why used

Determines final success/failure status.

Sets:

- `enrichmentFailed: true` if still failing after retry
- `enrichmentRetried: true` if retry was attempted

This creates an audit trail for the Dead Letter Queue.

---

### Node 14: If2 (Route Success/Failure)

- **Type:** `n8n-nodes-base.if`

#### Configuration

Condition:

```text
{{ $json.enrichmentFailed }} equals false
```

#### Why used

Separates successfully enriched records (True branch) from failed records (False branch). Failed records should go to DLQ (handled by Workflow 4).

---

## Data Flow

```text
Manual Trigger → Initialize → HTTP Request (JSONPlaceholder) → Accumulate → If (More?) ──┐
                                                                                          │ (loop)
                                                                                          ↓
Filter & Deduplicate → Split In Batches → Delay → HTTP Request (Genderize) → Retry Tracker
                                                                                          │
                                                    ┌─────────────────────────────────────┘
                                                    ↓
                                            If (Should Retry?) → Wait ──┐ (retry loop)
                                                    │                    │
                                                    ↓                    ↓
                                            Final Processing → If (Success?) → Success/Failure
```

---

# Workflow 3: Lead_Scoring

## Purpose

Receives lead data via webhook, checks domain blacklist, calculates a score based on business rules, and upserts to NocoDB.

---

## Node-by-Node Explanation

### Node 1: Webhook

- **Type:** `n8n-nodes-base.webhook`

#### Configuration

- HTTP Method: `POST`
- Path: `lead-score`

#### Why used

Provides external API endpoint for lead submission. Returns immediate sync response (`200` or `403`).

---

### Node 2: Code in JavaScript (Extract Domain)

- **Type:** `n8n-nodes-base.code`

#### Why used

Parses incoming webhook body and extracts email domain.

Example:

```text
john@company.com → company.com
```

---

### Node 3: Get many rows (Blacklist Check)

- **Type:** `n8n-nodes-base.nocoDb`

#### Configuration

- Operation: `GetAll`
- Workspace ID: `w69aa4z8`
- Project ID: `pl4psyj5llc7l9r`
- Table: `mrpdkb6id4iomxh`
- Where clause:

```text
(domain,eq,{{$json.domain}})
```

- Always Output Data: `Yes (returns empty array if no match)`

#### Why used

Queries blacklist table. WHERE clause prevents blocked domains from proceeding.

---

### Node 4: Code in JavaScript2 (Blacklist Decision)

- **Type:** `n8n-nodes-base.code`

#### Why used

Determines `isBlacklisted` based on query results. Passes lead data through to next node.

---

### Node 5: If (Blacklisted?)

- **Type:** `n8n-nodes-base.if`

#### Configuration

Condition:

```text
{{ $json.isBlacklisted }} equals true
```

#### Why used

Routes blacklisted leads immediately to error response (`403 Forbidden`). Prevents wasted processing.

---

### Node 6: Respond to Webhook (403)

- **Type:** `n8n-nodes-base.respondToWebhook`

#### Configuration

- Response Body:

```json
{
  "error": "Domain is blacklisted",
  "domain": "{{$json.blacklistedDomain}}"
}
```

- Response Code: `403`

#### Why used

Sends synchronous rejection response to the caller. The workflow stops here for blacklisted leads.

---

### Node 7: Code in JavaScript1 (Calculate Score)

- **Type:** `n8n-nodes-base.code`

#### Why used

Implements scoring algorithm:

- Free email providers (Gmail, Yahoo, etc.) → `+10`
- Corporate email (custom domain) → `+50`
- Company size > 50 → `+10`
- Company size > 100 → `+20`
- Company size > 500 → `+30`
- LinkedIn URL present → `+15`

Outputs:

- `score`
- `emailType`
- `createdAt`

---

### Node 8: Get many rows1 (Check Existing Lead)

- **Type:** `n8n-nodes-base.nocoDb`

#### Configuration

- Table: `mpnk7tlhwmrgtvc (Leads table)`
- Where clause:

```text
(email,eq,{{$json.email}})
```

#### Why used

Determines if lead already exists. Enables upsert pattern (update if exists, create if not).

---

### Node 9: Code in JavaScript3 (Lead Exists Decision)

- **Type:** `n8n-nodes-base.code`

#### Why used

Parses NocoDB response to set `leadExists` flag.

Handles three response formats:

- direct array
- `{records:[]}`
- single object

---

### Node 10: If1 (Lead Exists?)

- **Type:** `n8n-nodes-base.if`

#### Configuration

Condition:

```text
{{ $json.leadExists }} equals false
```

#### Why used

Routes to Update (True branch) or Create (False branch).

---

### Node 11: Update a row

- **Type:** `n8n-nodes-base.nocoDb`

#### Configuration

- Operation: `Update`
- Table: `mpnk7tlhwmrgtvc`
- Fields: `Id, score, companySize, emailType`

#### Why used

Updates existing lead with new score and company size.

---

### Node 12: Create a row

- **Type:** `n8n-nodes-base.nocoDb`

#### Configuration

- Operation: `Create`
- Table: `mpnk7tlhwmrgtvc`
- Fields:

```text
email, domain, companySize, score, emailType, linkedinUrl, createdOn
```

#### Why used

Inserts new lead record.

---

### Node 13: Respond to Webhook1 (200 Success)

- **Type:** `n8n-nodes-base.respondToWebhook`

#### Configuration

- Response Code: `200`
- Response Body:

```json
{
  "success": true,
  "action": "updated/created",
  "score": score
}
```

#### Why used

Returns success response to caller. Differentiates between update and create actions.

---

## Data Flow

```text
POST /lead-score → Extract Domain → Check Blacklist ──┬──> (Blacklisted) → 403 Forbidden
                                                      │
                                                      └──> (Not Blacklisted) → Calculate Score
                                                                                    │
                                                                    Check Existing Lead
                                                                                    │
                                                              ┌─────────────────────┴─────────────────────┐
                                                              ↓                                           ↓
                                                      (Exists) Update Row                    (New) Create Row
                                                              ↓                                           ↓
                                                      └─────────────────────┬─────────────────────────────┘
                                                                            ↓
                                                                    200 Success Response
```

---

# Workflow 4: Master_Error_Handler

## Purpose

Centralized error handling for all workflows. Implements Dead Letter Queue (DLQ) and Circuit Breaker pattern with auto-deactivation.

---

## Node-by-Node Explanation

### Node 1: Error Trigger

- **Type:** `n8n-nodes-base.errorTrigger`

#### Configuration

None

#### Why used

Natively catches ANY workflow execution failure in n8n. No polling required. This is the most reliable way to implement system-wide error handling.

---

### Node 2: Code in JavaScript (Format Error)

- **Type:** `n8n-nodes-base.code`

#### Why used

Transforms raw error object into structured format:

```javascript
{
  workflowName: string,
  workflowId: string,
  nodeFailed: string,
  errorMessage: string,
  errorStack: string,
  executionId: string,
  timestamp: ISO string,
  failedInput: string (JSON),
  errorType: 'execution_failure'
}
```

---

### Node 3: HTTP Request (Discord Alert)

- **Type:** `n8n-nodes-base.httpRequest`

#### Configuration

- Method: `POST`
- URL: `Discord webhook URL (stored in Credentials)`
- Body: `JSON with embed fields (workflow name, node failed, error message, timestamp)`

#### Why used

Sends real-time team notification. Discord embeds provide rich formatting. Immediate alerts enable rapid response.

---

### Node 4: Create a row (DLQ Storage)

- **Type:** `n8n-nodes-base.nocoDb`

#### Configuration

- Operation: `Create`
- Workspace ID: `w69aa4z8`
- Project ID: `pl7pjf56f0m0x1l`
- Table: `moem1kde8ptbzi7 (Dead Letter Queue table)`

#### Why used

Persists ALL errors permanently. This is the Dead Letter Queue. Zero data loss guarantee.

---

### Node 5: Get many rows (Recent Errors)

- **Type:** `n8n-nodes-base.nocoDb`

#### Configuration

- Operation: `GetAll`
- Sort: `timestamp desc`
- Table: `Same DLQ table`

#### Why used

Queries recent errors from the same workflow. Enables circuit breaker calculation.

---

### Node 6: Code in JavaScript1 (Circuit Breaker)

- **Type:** `n8n-nodes-base.code`

#### Why used

Implements circuit breaker logic:

```javascript
const ERROR_THRESHOLD = 10;
const TIME_WINDOW_MS = 60000; // 1 minute

// Count errors from this workflow in last minute
let recentErrorCount = 0;

for (const error of recentErrors) {
  if (
    error.workflow_id === currentError.workflowId &&
    new Date(error.timestamp) >= oneMinuteAgo
  ) {
    recentErrorCount++;
  }
}

recentErrorCount++; // Include current error

const shouldTripCircuit = recentErrorCount >= ERROR_THRESHOLD;
```

Outputs:

- `shouldTripCircuit`
- `recentErrorCount`
- `circuitStatus (OPEN/CLOSED)`

---

### Node 7: If (Should Trip Circuit?)

- **Type:** `n8n-nodes-base.if`

#### Configuration

Condition:

```text
{{ $json.shouldTripCircuit }} equals false
```

#### Why used

Routes based on circuit state.

- True branch → keep running
- False branch → deactivate workflow

---

### Node 8: HTTP Request1 (Deactivate Workflow)

- **Type:** `n8n-nodes-base.httpRequest`

#### Configuration

- Method: `POST`
- URL:

```text
http://localhost:5678/api/v1/workflows/{{$json.workflowId}}/deactivate
```

- Authentication: `n8n API (stored in Credentials)`

#### Why used

Calls n8n's internal API to deactivate the failing workflow. This is the self-healing action that prevents cascading failures.

---

### Node 9: HTTP Request2 (Circuit Tripped Alert)

- **Type:** `n8n-nodes-base.httpRequest`

#### Configuration

- Method: `POST`
- URL: `Discord webhook URL`
- Body:

```json
{
  "content": "@developer-team CIRCUIT BREAKER TRIPPED",
  "embeds": [...]
}
```

#### Why used

Sends escalation alert when circuit trips. Includes failure count, threshold, and instructions for manual recovery.

---

## Data Flow

```text
Any Workflow Error → Error Trigger → Format Error → Discord Alert → DLQ Storage
                                                                        │
                                                        Query Recent Errors
                                                                        │
                                                    Circuit Breaker Logic
                                                                        │
                                              ┌─────────────────────────┴─────────────────────────┐
                                              ↓                                                   ↓
                              (Rate < 10/min) Continue Monitoring               (Rate >= 10/min) Trip Circuit
                                                                                                ↓
                                                                                    Deactivate Workflow (API)
                                                                                                ↓
                                                                                    Discord Alert (Escalation)
```

---

# Workflow 5: RFP_Analyzer

## Purpose

Monitors Google Drive for RFP PDFs, extracts text, analyzes with Groq LLM (Llama 3.3 70B), routes based on fit, and requires manager approval in Discord.

---

## Node-by-Node Explanation

### Node 1: Google Drive Trigger

- **Type:** `n8n-nodes-base.googleDriveTrigger`

#### Configuration

- Poll Times: `Every minute`
- Trigger On: `Specific folder`
- Folder ID: `1tiqcD829rAnFZIKE6ARGabXgYi7KOu39 (RFP folder)`
- Event: `File Created`
- File Type: `All`
- Authentication: `Google Drive OAuth2 (stored in Credentials)`

#### Why used

Polling trigger watches for new PDFs. Google Drive integration eliminates need for custom file upload API.

---

### Node 2: Download file

- **Type:** `n8n-nodes-base.googleDrive`

#### Configuration

- Operation: `Download`
- File ID: `={{ $json.id }}`
- Binary Property: `data`

#### Why used

Downloads the PDF binary from Google Drive using the file ID from the trigger.

---

### Node 3: Extract from File

- **Type:** `n8n-nodes-base.extractFromFile`

#### Configuration

- Operation: `PDF`

#### Why used

Converts PDF binary to plain text. n8n's native extraction handles PDF parsing without external APIs.

---

### Node 4: Code in JavaScript (Prepare Prompt)

- **Type:** `n8n-nodes-base.code`

#### Why used

- Creates unique RFP ID from filename + timestamp
- Truncates text to `20,000 characters` (prevents token limit errors)
- Builds structured prompt for Groq with JSON schema requirement
- Defines core competency:

```text
"n8n workflow automation and Python development"
```

#### Prompt engineering

Explicitly instructs LLM to return ONLY valid JSON with no explanatory text.

---

### Node 5: Groq Chat Model

- **Type:** `@n8n/n8n-nodes-langchain.lmChatGroq`

#### Configuration

- Model: `llama-3.3-70b-versatile`
- Max Tokens: `4000`
- Temperature: `0.1 (low creativity for consistent JSON)`
- Authentication: `Groq API (stored in Credentials)`

#### Why used

Groq provides the fastest LLM inference (Llama 3.3 70B). Low temperature ensures predictable JSON output.

---

### Node 6: Basic LLM Chain

- **Type:** `@n8n/n8n-nodes-langchain.chainLlm`

#### Configuration

- Prompt Type: `Define custom`
- Text:

```text
={{ $json.prompt }}
```

- Language Model: `Groq Chat Model`

#### Why used

Connects the prompt to the LLM. LangChain node enables advanced prompt management.

---

### Node 7: Code in JavaScript1 (Parse Response)

- **Type:** `n8n-nodes-base.code`

#### Why used

- Strips markdown code blocks (` ```json ` and ` ``` `)
- Parses JSON with try-catch and regex fallback
- Separates `fitReason` (for good fits) and `rejectionReason` (for bad fits)
- Creates fallback object if parsing fails completely

#### Critical logic

```javascript
if (isFit) {
  fitReason = modelFitReason;
  rejectionReason = "";
} else {
  fitReason = "";
  rejectionReason = modelFitReason;
}
```

---

### Node 8: Switch (Route by Fit)

- **Type:** `n8n-nodes-base.switch`

#### Configuration

- Rule 1: `isFit equals true → Output isTrue`
- Rule 2: `isFit equals false → Output isFalse`
- Fallback Output: `None`

#### Why used

Routes RFP to different paths based on AI's fit assessment. Switch node is cleaner than multiple If nodes.

---

### Node 9: Send message and wait for response (Discord)

- **Type:** `n8n-nodes-base.discord`

#### Configuration

- Resource: `Message`
- Operation: `Send and Wait`
- Guild ID and Channel ID from Discord Bot (stored in Credentials)
- Approval Options: `Double (✅ / ❌)`
- Timeout: `24 hours`

#### Why used

Implements human-in-the-loop approval. Discord bot sends embed with RFP details and waits for manager response.

---

### Node 10: If (Approved?)

- **Type:** `n8n-nodes-base.if`

#### Configuration

Condition:

```text
{{ $json.data.approved }} equals true
```

#### Why used

Routes approved vs rejected RFPs after manager response.

---

### Node 11: Create a row (Approved RFPs)

- **Type:** `n8n-nodes-base.nocoDb`

#### Configuration

- Table: `mefvdiyka64d36a (Approved RFPs)`
- Fields:

```text
rfpId, budget, deadline, techStack, summary, fitReason
```

#### Why used

Stores approved RFPs for sales team follow-up.

---

### Node 12: Move file (Google Drive)

- **Type:** `n8n-nodes-base.googleDrive`

#### Configuration

- Operation: `Move`
- File ID: `from trigger`
- Folder ID:

```text
1sTo3yu1bJlPEb_tJbIyQPwSDXRevbtZZ
```

#### Why used

Archives processed RFPs to separate folder. Keeps source folder clean for new uploads.

---

### Node 13: Create a row1 (AI Rejected RFPs)

- **Type:** `n8n-nodes-base.nocoDb`

#### Configuration

- Table: `mefvdiyka64d36a (Rejected RFPs)`
- Fields:

```text
rfpId, rejectionReason
```

#### Why used

Stores RFPs that AI determined as not a fit. Enables future analysis of rejection patterns.

---

### Node 14: Create a row2 (Manager Rejected RFPs)

- **Type:** `n8n-nodes-base.nocoDb`

#### Configuration

- Table: `Rejected RFPs (same table)`
- Rejection reason:

```text
Manager Rejected -- {original reason}
```

#### Why used

Tracks RFPs that AI flagged as good fit but manager rejected. Enables refinement of fit criteria.

---

### Node 15 & 16: No Operation

- **Type:** `n8n-nodes-base.noOp`

#### Why used

Terminal nodes that do nothing. Provides clean workflow endings.

---

## Data Flow

```text
Google Drive (PDF Upload) → Download → Extract Text → Prepare Prompt → Groq LLM Analysis
                                                                              ↓
                                                                Parse JSON Response
                                                                              ↓
                                                                    Switch (isFit?)
                                                                              │
                    ┌─────────────────────────────────────────────────────────┼─────────────────────────────────────────────────────────┐
                    ↓                                                                                                                    ↓
            (isFit = true)                                                                                                      (isFit = false)
                    ↓                                                                                                                    ↓
    Discord Approval (Send & Wait)                                                                                        NocoDB (AI Rejected)
                    ↓                                                                                                                    ↓
            If (Approved?)                                                                                                        NoOp (End)
                    ↓
        ┌───────────┴───────────┐
        ↓                       ↓
    (Approved)              (Rejected)
        ↓                       ↓
NocoDB (Approved)       NocoDB (Manager Rejected)
        ↓                       ↓
Google Drive (Move)     NoOp (End)
```

---

# Testing Instructions

## Prerequisites

- n8n instance running (local or cloud)
- NocoDB instance with tables configured
- Discord webhook/bot created
- Google Drive folder IDs obtained
- Groq API key obtained

---

## Test Workflow 1 (CSV Parser)

Create a file `sample.csv`:

```csv
First Name,Email Address
John,john@company.com
Jane,jane@gmail.com
```

Send to webhook:

```bash
curl -X POST http://localhost:5678/webhook/test-csv \
  -F "file=@sample.csv"
```

### Expected result

Discord receives:

```text
✅ New Lead: John (john@company.com)
✅ New Lead: Jane (jane@gmail.com)
```

---

## Test Workflow 2 (API Integration)

Click `"Execute Workflow"` button in n8n UI.

### Expected result

500 records fetched, filtered, deduplicated, enriched with gender data.

Success rate: `~98%` (some names may not return gender).

---

## Test Workflow 3 (Lead Scoring)

```bash
curl -X POST http://localhost:5678/webhook/lead-score \
  -H "Content-Type: application/json" \
  -d '{"email":"john@company.com","companySize":250,"linkedinUrl":"https://linkedin.com/in/john"}'
```

### Expected response

```json
{
  "success": true,
  "action": "created",
  "score": 95,
  "emailType": "corporate"
}
```

---

## Test Workflow 4 (Error Handling)

Trigger a failure in any workflow (e.g., send malformed CSV to Workflow 1).

### Expected results

- Discord error alert appears
- NocoDB DLQ table gets a new record
- After 10 failures in 1 minute:
  - Circuit trips
  - Workflow auto-deactivates
  - Escalation alert sent

---

## Test Workflow 5 (RFP Analyzer)

1. Upload a PDF to your Google Drive RFP folder
2. Wait up to 1 minute for polling
3. Check Discord for approval message
4. Click ✅ or ❌
5. Verify file moves to Processed folder
6. Check NocoDB tables for analysis results

---

# How to Import These Workflows

## Step 1: Clone Repository

```bash
git clone https://github.com/yourusername/capstone-n8n-workflows.git
cd capstone-n8n-workflows
```

---

## Step 2: Create Credentials in n8n

Navigate to:

```text
n8n → Settings → Credentials → Add Credential
```

| Credential Name | Type | Required Fields |
|---|---|---|
| Discord Webhook account | Discord Webhook API | Webhook URL |
| NocoDB Token account | NocoDB API Token | API Token, Base URL |
| Discord Bot account | Discord Bot API | Bot Token |
| Google Drive account | Google Drive OAuth2 | OAuth consent |
| Groq account | Groq API | API Key |
| n8n account | n8n API | API Key, Base URL |

---

## Step 3: Import Workflows

1. Open n8n dashboard
2. Click `"Workflows" → "Import from File"`
3. Select each JSON file from `/workflows` folder
4. Repeat for all 5 workflows

---

## Step 4: Update Configuration Values

After import, update node-specific configuration values (IDs, folder paths, thresholds) that are not covered by credentials.

---

## Step 5: Activate Workflows

Activate in this order:

1. Workflow 4 (Master Error Handler) - must be active first
2. Workflows 1, 2, 3, 5

---

# File Structure

```text
capstone-n8n-workflows/
├── README.md
├── workflows/
│   ├── CSV_Parser_1.json
│   ├── API_Integration_and_Data_Transformation_2.json
│   ├── Lead_Scoring_3.json
│   ├── Master_Error_Handler_4.json
│   └── RFP_Analyzer_5.json
├── .env.example
└── test-data/
    ├── sample-leads.csv
    └── sample-rfp.pdf
```

---

# License

MIT

---

# Contact

For questions about this Capstone project, please open an issue in this repository.

Submitted as partial fulfillment of the n8n Automation Certification Capstone.