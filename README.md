Capstone Project: Enterprise Automation Suite with n8n
Project Overview

This repository contains 5 production-grade n8n workflows demonstrating advanced automation patterns including:

Error handling
Circuit breaker architecture
LLM integration
Human-in-the-loop approval systems
Batch processing
API enrichment
Automated lead qualification
Workflow	Purpose	Key Features
CSV Parser	Ingest CSV leads	Auto column detection, email validation
API Integration	Batch data enrichment	Pagination, retry logic, rate limiting
Lead Scoring	Score & qualify leads	Business rules, blacklist, upsert
Master Error Handler	Centralized error management	Dead Letter Queue, Circuit Breaker
RFP Analyzer	AI document analysis	Groq LLM, human approval workflow
Environment Variables

Create a .env file with these placeholders.

Important: Actual credentials are stored directly in n8n's Credentials section, not inside workflow JSON files.

# =========================================================
# NocoDB Configuration (All Workflows)
# =========================================================
NOCODB_API_TOKEN=YOUR_NOCODB_TOKEN
NOCODB_WORKSPACE_ID=w69aa4z8


# =========================================================
# Workflow 1: CSV Parser
# =========================================================
NOCODB_PROJECT_ID_LEADS=pvmysym6w5csfge
NOCODB_TABLE_LEADS=m4wk3g0pviqckji
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/YOUR_WEBHOOK_ID


# =========================================================
# Workflow 2: API Integration
# =========================================================
JSONPLACEHOLDER_URL=https://jsonplaceholder.typicode.com
GENDERIZE_API_URL=https://api.genderize.io
BATCH_SIZE=50
MAX_RECORDS=500
RETRY_COUNT=1
BATCH_DELAY_MS=1000
RETRY_WAIT_MS=5000


# =========================================================
# Workflow 3: Lead Scoring
# =========================================================
NOCODB_PROJECT_ID_SCORING=pl4psyj5llc7l9r
NOCODB_BLACKLIST_TABLE=mrpdkb6id4iomxh
NOCODB_LEADS_TABLE=mpnk7tlhwmrgtvc


# =========================================================
# Workflow 4: Master Error Handler
# =========================================================
DISCORD_ERROR_WEBHOOK=YOUR_DISCORD_ERROR_WEBHOOK_URL
NOCODB_DLQ_PROJECT=pl7pjf56f0m0x1l
NOCODB_DLQ_TABLE=moem1kde8ptbzi7
N8N_API_URL=http://localhost:5678/api/v1
N8N_API_KEY=YOUR_N8N_API_KEY
ERROR_THRESHOLD=10
TIME_WINDOW_MS=60000


# =========================================================
# Workflow 5: RFP Analyzer
# =========================================================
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
Credentials Storage

All sensitive credentials are stored directly in n8n’s Credentials section and are not embedded inside workflow JSON files.

Required Credentials
Credential Name	Type	Used In
Discord Webhook account	Discord Webhook API	Workflow 1
NocoDB Token account	NocoDB API Token	Workflows 1, 3, 4, 5
Discord Bot account	Discord Bot API	Workflow 5
Google Drive account	Google Drive OAuth2 API	Workflow 5
Groq account	Groq API	Workflow 5
n8n account	n8n API	Workflow 4
Workflow 1: CSV_Parser

📺 Video Walkthrough:
https://www.loom.com/share/88c1d1aa4b724f4d95b00a188881f94c

Purpose

This workflow ingests CSV files through a webhook endpoint, intelligently parses the data, validates emails, stores valid leads in NocoDB, and sends Discord notifications.

Node-by-Node Analysis
Node 1: Webhook
Type

n8n-nodes-base.webhook

Configuration
HTTP Method: POST
Path: test-csv
Response Mode: Webhook
Why This Node Is Used

This node creates a public HTTP endpoint capable of receiving CSV files from external systems.

Webhooks are commonly used for:

File ingestion
Event-driven automation
Real-time integrations
Third-party application callbacks
Node 2: Code in JavaScript
Type

n8n-nodes-base.code

Configuration
Mode: Run Once For All Items
Custom JavaScript parser (~200 lines)
Why This Node Is Used

The native CSV node was insufficient for handling:

Base64 binary webhook payloads
Escaped line breaks (\\n)
Quoted commas inside CSV fields
Dynamic column name detection
Email validation
Key Features Implemented
Binary extraction from webhook payload
Line-break normalization
Quote-aware CSV parsing
Auto-detection of email/name columns
Email regex validation
Name capitalization
Email Validation Regex
/^[^\s@]+@[^\s@]+\.[^\s@]+$/
Node 3: Create a Row (NocoDB)
Type

n8n-nodes-base.nocoDb

Configuration
Operation: Create
Workspace ID: w69aa4z8
Project ID: pvmysym6w5csfge
Table ID: m4wk3g0pviqckji
Authentication: NocoDB Token account
Why This Node Is Used

NocoDB acts as a lightweight CRM datastore.

Benefits include:

REST API support
Spreadsheet-style interface
Easy analytics integration
Open-source architecture
Node 4: Discord Notification
Type

n8n-nodes-base.discord

Configuration
✅ New Lead: {{$json.firstName}} ({{$json.email}})
Why This Node Is Used

Provides real-time notifications to the sales or operations team whenever a new lead is successfully ingested.

Workflow Data Flow
Webhook POST
    ↓
Code Node (Parse CSV)
    ↓
NocoDB (Store Lead)
    ↓
Discord (Notify Team)
Potential Bottlenecks
Entire CSV loaded into memory
No batch insertion for very large files
Skipped rows are not persistently stored
Workflow 2: API_Integration_and_Data_Transformation

📺 Video Walkthrough:
https://www.loom.com/share/6493656547f04c009d7a332f94963e32

Purpose

This workflow fetches 500 records from the JSONPlaceholder API, validates and deduplicates them, enriches them using Genderize.io, and applies retry handling with batch processing.

Node-by-Node Analysis
Node 1: Manual Trigger
Type

n8n-nodes-base.manualTrigger

Why This Node Is Used

Allows manual execution for:

Testing
Demonstrations
Development workflows

Can later be replaced with Cron scheduling.

Node 2: Code (Initialize Static Data)
Type

n8n-nodes-base.code

Why This Node Is Used

Initializes workflow static data used during recursive pagination.

Code
const staticData = $getWorkflowStaticData('global');


staticData.page = 1;
staticData.allItems = [];
staticData.completed = false;
Node 3: HTTP Request (JSONPlaceholder)
Type

n8n-nodes-base.httpRequest

URL
https://jsonplaceholder.typicode.com/comments?_page={{ $json.page }}&_limit=50
Why This Node Is Used

Retrieves paginated API records dynamically.

This demonstrates:

REST API integration
Dynamic query parameters
Pagination handling
Node 4: Code (Accumulate Results)
Why This Node Is Used

Accumulates records across multiple pagination requests using workflow static data.

Node 5: If (Has More Pages)
Condition
{{ $json.hasMore }} equals true
Why This Node Is Used

Creates a recursive pagination loop until all records are fetched.

Node 6: Code (Filter & Deduplicate)
Why This Node Is Used

Performs advanced data cleaning:

Removes invalid emails
Removes empty fields
Deduplicates records using JavaScript Set
Limits records to 500
Node 7: Split In Batches
Type

n8n-nodes-base.splitInBatches

Why This Node Is Used

Prevents API flooding and enables proper rate-limit management.

Node 8: Code (Delay)
Why This Node Is Used

Introduces a delay between batches to comply with API rate limits.

Code
await new Promise(resolve => setTimeout(resolve, 1000));
Node 9: HTTP Request (Genderize.io)
Type

n8n-nodes-base.httpRequest

Query Parameter
name={{ $json.name.split(' ')[0] }}
Why This Node Is Used

Enriches records using external AI-like demographic inference APIs.

Node 10: Code (Retry Tracker)
Why This Node Is Used

Implements custom retry counting logic.

Tracks:

Retry attempts
Failure state
Whether another retry should occur
Node 11: If (Should Retry)
Condition
{{ $json.shouldRetry }} equals true
Why This Node Is Used

Routes failed requests into retry handling logic.

Node 12: Wait
Why This Node Is Used

Introduces a delay before retrying failed API requests.

Prevents tight retry loops.

Node 13: Code (Final Processing)
Why This Node Is Used

Marks final success/failure states after retries are exhausted.

Node 14: If (Route Success/Failure)
Why This Node Is Used

Separates successfully enriched records from permanently failed records.

Workflow Data Flow
Manual Trigger
    ↓
Initialize Static Data
    ↓
HTTP Request (JSONPlaceholder)
    ↓
Accumulate Results
    ↓
If (More Pages?)
    ↺
Filter & Deduplicate
    ↓
Split In Batches
    ↓
Delay
    ↓
HTTP Request (Genderize.io)
    ↓
Retry Tracker
    ↓
If (Retry?)
    ↺
Final Processing
    ↓
Success / Failure Routing
Workflow 3: Lead_Scoring

📺 Video Walkthrough:
https://www.loom.com/share/3b4f714cdac54814aa624f5d8616833d

Purpose

Receives lead data via webhook, checks blacklist rules, calculates lead quality scores, and performs upsert operations in NocoDB.

Node-by-Node Analysis
Node 1: Webhook
Type

n8n-nodes-base.webhook

Why This Node Is Used

Creates a public API endpoint for submitting lead information.

Node 2: Code (Extract Domain)
Why This Node Is Used

Extracts the email domain from incoming webhook payloads.

Example
john@company.com → company.com
Node 3: NocoDB (Blacklist Check)
Type

n8n-nodes-base.nocoDb

Query
(domain,eq,{{$json.domain}})
Why This Node Is Used

Checks whether the incoming lead domain exists in the blacklist table.

Node 4: Code (Blacklist Decision)
Why This Node Is Used

Determines whether the lead is blacklisted and prepares routing data.

Node 5: If (Blacklisted?)
Why This Node Is Used

Routes blacklisted leads directly to rejection responses.

Node 6: Respond to Webhook (403)
Response
{
  "error": "Domain is blacklisted",
  "domain": "{{$json.blacklistedDomain}}"
}
Why This Node Is Used

Returns an immediate rejection response to the API caller.

Node 7: Code (Calculate Score)
Why This Node Is Used

Implements business scoring logic.

Scoring Rules
Rule	Score
Free email provider	+10
Corporate email	+50
Company size > 50	+10
Company size > 100	+20
Company size > 500	+30
LinkedIn profile present	+15
Node 8: NocoDB (Check Existing Lead)
Why This Node Is Used

Determines whether the lead already exists in the database.

This enables:

Update existing leads
Create new leads
Node 9: Code (Lead Exists Decision)
Why This Node Is Used

Normalizes NocoDB response formats and determines whether a lead already exists.

Node 10: If (Lead Exists?)
Why This Node Is Used

Routes workflow execution into:

Update existing lead
Create new lead
Node 11: Update Row
Why This Node Is Used

Updates existing lead scores and company information.

Node 12: Create Row
Why This Node Is Used

Creates new lead entries inside NocoDB.

Node 13: Respond to Webhook (Success)
Response Example
{
  "success": true,
  "action": "created",
  "score": 95,
  "emailType": "corporate"
}
Why This Node Is Used

Returns a synchronous success response back to the API caller.

Workflow Data Flow
POST /lead-score
    ↓
Extract Domain
    ↓
Blacklist Check
    ├── Blacklisted → 403 Response
    └── Continue
            ↓
      Calculate Score
            ↓
      Check Existing Lead
            ↓
      Update or Create Lead
            ↓
      200 Success Response
Workflow 4: Master_Error_Handler

📺 Video Walkthrough:
https://www.loom.com/share/fc0a1cf7785347d891c8b597e7305689

Purpose

Provides centralized error handling for all workflows using:

Dead Letter Queue (DLQ)
Circuit Breaker architecture
Workflow auto-deactivation
Real-time Discord escalation alerts
Node-by-Node Analysis
Node 1: Error Trigger
Type

n8n-nodes-base.errorTrigger

Why This Node Is Used

Captures workflow execution failures globally across the entire n8n instance.

Node 2: Code (Format Error)
Why This Node Is Used

Transforms raw execution failures into structured error payloads.

Output Structure
{
  workflowName: string,
  workflowId: string,
  nodeFailed: string,
  errorMessage: string,
  errorStack: string,
  executionId: string,
  timestamp: ISOString,
  failedInput: string,
  errorType: 'execution_failure'
}
Node 3: HTTP Request (Discord Alert)
Why This Node Is Used

Sends real-time operational alerts to Discord.

Provides:

Workflow name
Failed node
Error message
Timestamp
Node 4: NocoDB (DLQ Storage)
Why This Node Is Used

Stores all workflow failures permanently.

This acts as a Dead Letter Queue (DLQ).

Node 5: NocoDB (Recent Errors)
Why This Node Is Used

Retrieves recent workflow errors for circuit breaker calculations.

Node 6: Code (Circuit Breaker Logic)
Why This Node Is Used

Implements failure-rate monitoring logic.

Logic
const ERROR_THRESHOLD = 10;
const TIME_WINDOW_MS = 60000;

If more than 10 failures occur within 1 minute, the circuit breaker opens.

Node 7: If (Trip Circuit?)
Why This Node Is Used

Determines whether the workflow should remain active or be automatically disabled.

Node 8: HTTP Request (Deactivate Workflow)
Why This Node Is Used

Calls the internal n8n API to deactivate failing workflows automatically.

This prevents cascading failures.

Node 9: HTTP Request (Escalation Alert)
Why This Node Is Used

Sends high-priority escalation alerts whenever a circuit breaker trips.

Workflow Data Flow
Workflow Error
    ↓
Error Trigger
    ↓
Format Error
    ↓
Discord Alert
    ↓
DLQ Storage
    ↓
Query Recent Errors
    ↓
Circuit Breaker Logic
    ↓
If (Trip Circuit?)
    ├── No → Continue Monitoring
    └── Yes
            ↓
      Deactivate Workflow
            ↓
      Send Escalation Alert
Workflow 5: RFP_Analyzer

📺 Video Walkthrough:
https://www.loom.com/share/34e8b369eebe42fa9fef0e41c34fb011

Purpose

Monitors Google Drive for uploaded RFP PDFs, extracts text, analyzes fit using Groq LLM, and routes approved opportunities through a human approval workflow.

Node-by-Node Analysis
Node 1: Google Drive Trigger
Type

n8n-nodes-base.googleDriveTrigger

Why This Node Is Used

Monitors a Google Drive folder for newly uploaded PDF files.

Node 2: Download File
Type

n8n-nodes-base.googleDrive

Why This Node Is Used

Downloads the uploaded PDF file into the workflow.

Node 3: Extract From File
Type

n8n-nodes-base.extractFromFile

Why This Node Is Used

Extracts text content from PDF documents.

Node 4: Code (Prepare Prompt)
Why This Node Is Used

Builds the structured LLM prompt.

Key Logic
Generates unique RFP IDs
Truncates text to 20,000 characters
Defines JSON schema requirements
Defines evaluation criteria
Core Competency
"n8n workflow automation and Python development"
Node 5: Groq Chat Model
Type

@n8n/n8n-nodes-langchain.lmChatGroq

Why This Node Is Used

Provides ultra-fast Llama 3.3 70B inference using Groq infrastructure.

Configuration
Model: llama-3.3-70b-versatile
Temperature: 0.1
Max Tokens: 4000
Node 6: Basic LLM Chain
Why This Node Is Used

Connects prompt engineering logic with the Groq language model.

Node 7: Code (Parse Response)
Why This Node Is Used

Parses and validates AI-generated JSON.

Features
Removes markdown code blocks
Handles malformed JSON
Uses fallback parsing logic
Separates fit reasons and rejection reasons
Node 8: Switch (Route by Fit)
Why This Node Is Used

Routes workflows based on whether the AI determined the RFP is a good fit.

Node 9: Discord Approval
Type

n8n-nodes-base.discord

Why This Node Is Used

Implements human-in-the-loop approval.

Managers can:

Approve opportunities
Reject opportunities
Review AI summaries before decisions
Node 10: If (Approved?)
Why This Node Is Used

Separates approved and rejected manager decisions.

Node 11: NocoDB (Approved RFPs)
Why This Node Is Used

Stores approved opportunities for downstream sales processing.

Node 12: Google Drive (Move File)
Why This Node Is Used

Moves processed files into archive folders.

Prevents duplicate processing.

Node 13: NocoDB (AI Rejected RFPs)
Why This Node Is Used

Stores opportunities rejected automatically by the AI system.

Node 14: NocoDB (Manager Rejected RFPs)
Why This Node Is Used

Stores opportunities rejected manually by managers.

Useful for:

Analytics
Prompt refinement
Improving fit criteria
Node 15 & 16: NoOp
Why These Nodes Are Used

Provide clean workflow termination points.

Workflow Data Flow
Google Drive Upload
    ↓
Download PDF
    ↓
Extract Text
    ↓
Prepare Prompt
    ↓
Groq LLM Analysis
    ↓
Parse JSON
    ↓
Switch (isFit?)
    ├── False → Store AI Rejection
    └── True
            ↓
      Discord Approval
            ↓
      Approved?
        ├── Yes → Store Approved + Move File
        └── No → Store Manager Rejection
Testing Instructions
Prerequisites

Before testing, ensure the following services are configured:

n8n instance
NocoDB instance
Discord webhook/bot
Google Drive OAuth
Groq API key
Test Workflow 1: CSV Parser
Sample CSV
First Name,Email Address
John,john@company.com
Jane,jane@gmail.com
Test Command
curl -X POST http://localhost:5678/webhook/test-csv \
  -F "file=@sample.csv"
Expected Result
✅ New Lead: John (john@company.com)
✅ New Lead: Jane (jane@gmail.com)
Test Workflow 2: API Integration

Execute the workflow manually from the n8n dashboard.

Expected Result
500 records fetched
Records validated
Records deduplicated
Gender enrichment completed
Retry logic tested
Test Workflow 3: Lead Scoring
Test Command
curl -X POST http://localhost:5678/webhook/lead-score \
  -H "Content-Type: application/json" \
  -d '{
    "email":"john@company.com",
    "companySize":250,
    "linkedinUrl":"https://linkedin.com/in/john"
  }'
Expected Response
{
  "success": true,
  "action": "created",
  "score": 95,
  "emailType": "corporate"
}
Test Workflow 4: Error Handler

Trigger any workflow failure.

Expected Result
Discord alert sent
DLQ record created
Circuit breaker logic evaluated
Workflow deactivated after threshold breach
Test Workflow 5: RFP Analyzer
Steps
Upload a PDF into the Google Drive source folder
Wait for polling trigger
Review approval request in Discord
Approve or reject
Verify database updates
How to Import These Workflows
Step 1: Clone Repository
git clone https://github.com/yourusername/capstone-n8n-workflows.git
cd capstone-n8n-workflows
Step 2: Create Credentials in n8n

Navigate to:

n8n → Settings → Credentials → Add Credential
Credential Name	Type	Required Fields
Discord Webhook account	Discord Webhook API	Webhook URL
NocoDB Token account	NocoDB API Token	API Token, Base URL
Discord Bot account	Discord Bot API	Bot Token
Google Drive account	Google Drive OAuth2	OAuth Consent
Groq account	Groq API	API Key
n8n account	n8n API	API Key, Base URL
Step 3: Import Workflows
Open the n8n dashboard
Navigate to Workflows
Click Import from File
Select JSON files from /workflows
Step 4: Update Configuration Values

After import, update:

Folder IDs
Table IDs
Threshold values
API endpoints
Step 5: Activate Workflows

Activate workflows in this order:

Master Error Handler
CSV Parser
API Integration
Lead Scoring
RFP Analyzer
File Structure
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
License

MIT

Contact

For questions regarding this capstone project, please open an issue in the repository.

Submitted as partial fulfillment of the n8n Automation Certification Capstone Project.