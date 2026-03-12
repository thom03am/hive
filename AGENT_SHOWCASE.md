# Customer QBR Summarizer Agent

## Overview

This is a production-ready AI agent built with Hive that automates the generation of Quarterly Business Review (QBR) summaries from customer call notes and business metrics.

## Problem Statement

Sales teams waste significant time manually compiling and summarizing quarterly customer interactions. This agent automates this process by:

1. Parsing customer call notes and transcripts
2. Extracting key business metrics and KPIs
3. Identifying risks, opportunities, and action items
4. Generating a structured QBR summary
5. Flagging data gaps requiring human follow-up

## Design & Architecture

### Agent Goal
"Generate a comprehensive quarterly business review summary from customer call notes and metrics. Identify risks, opportunities, and clear next steps. Flag any missing data or require human confirmation for critical decisions."

### Agent Graph Structure

```
Input (Call notes + Metrics)
    ↓
[Data Validation Node] → Check for required fields
    ↓
[Data Extraction Node] → Parse calls, metrics, engagement
    ↓
[Risk Detection Node] → Identify risks, red flags
    ↓
[Opportunity Detection Node] → Find upsell/expansion opportunities
    ↓
[Human Review Node (HITL)] → Validate findings (timeout: 4h)
    ↓
[Summary Generation Node] → Create final structured QBR
    ↓
Output (Markdown QBR document)
```

### Key Node Definitions

#### 1. Data Validation Node
- **Input**: Call notes, metrics object, customer ID
- **Success Criteria**: All required fields present and non-empty
- **Failure Handling**: Return error with list of missing fields; suggest retry

#### 2. Data Extraction Node
- **Tools Used**: Text parsing, date extraction
- **Output**: Structured JSON with extracted call summaries, engagement metrics
- **Constraint**: Must mark low-confidence extractions for human review

#### 3. Risk Detection Node
- **Input**: Extracted call notes and metrics
- **LLM Task**: Identify business risks, contract risks, relationship risks
- **Output**: Risk array with severity (HIGH/MEDIUM/LOW), description, confidence

#### 4. Opportunity Detection Node
- **Input**: Extracted call notes and metrics
- **LLM Task**: Identify upsell, expansion, retention opportunities
- **Output**: Opportunity array with type, estimated revenue impact, confidence

#### 5. Human Review Node (HITL)
- **When Triggered**: If risk severity = HIGH or confidence < 0.75 on any findings
- **Timeout**: 4 hours (escalate to manager if no response)
- **Approval Gates**: 
  - Risk prioritization
  - Opportunity viability
  - Critical next actions

#### 6. Summary Generation Node
- **Input**: All extracted data, risks, opportunities, human approvals
- **Output Format**: Markdown document with sections:
  - Executive Summary
  - Engagement Summary
  - Key Metrics & KPIs
  - Identified Risks (with severity)
  - Growth Opportunities
  - Recommended Next Steps
  - Escalations (if any)

## Dynamic Node Connections

The Hive framework generates connection code that routes data between nodes based on runtime conditions:

- If `confidence < 0.75` → route to Human Review Node
- If high-severity risk detected → escalate and notify manager
- If no risks detected → skip Risk Review subgraph
- If all human approvals received → proceed to Summary Generation

## Integration Points

### Input
- **Call Transcript Source**: Salesforce, Zoom, internal CRM
- **Metrics Source**: HubSpot, Salesforce, CSV upload

### Output
- **Delivery**: Email to account exec, Slack notification, CRM update
- **Audit Trail**: Logged to agent execution database

## Testing & Validation

### Test Scenarios
1. **Happy Path**: Call notes + clean metrics → Full QBR generated
2. **Missing Data**: Incomplete call notes → Agent flags gaps and requests clarification
3. **High Risk**: Call notes indicate customer churn risk → Escalates to HITL
4. **Opportunity**: Notes mention budget increase → Highlights expansion opportunity

## Production Considerations

### Cost Management
- Limit LLM calls per QBR: ~3-5 calls (extraction, risk, opportunity, summary)
- Estimated cost: $0.10-0.30 per QBR (using Claude 3 Opus)
- Budget alert: Trigger if monthly spend > $1000

### Reliability
- Retry failed LLM calls up to 2x with exponential backoff
- Fallback to simpler summary if main generation fails
- Store all call notes for audit trail

### Scalability
- Handle batch QBR generation for multiple customers
- Parallel execution for independent nodes (risk + opportunity detection)
- Caching of similar call notes to reduce LLM load

## Deployment Instructions

```bash
# 1. Define the agent goal in Hive
cd hive && hive open
# Input: "Customer QBR summarizer" goal

# 2. Agent graph auto-generates
# (You'll refine via Claude Code skills if needed)

# 3. Configure integrations
export SALESFORCE_API_KEY="..."
export SLACK_WEBHOOK="..."

# 4. Run test QBR
hive run exports/qbr_summarizer --input '{
  "customer_id": "CUST-001",
  "call_notes": "...",
  "metrics": {...}
}'

# 5. Deploy to production
hive deploy exports/qbr_summarizer --env production
```

## Feedback & Improvements

This agent is self-improving. Each execution captures:
- User feedback on QBR accuracy
- Missed risks or opportunities (identified post-QBR)
- Time saved vs. manual process

On failure, the Hive framework will:
1. Capture failure data
2. Send to coding agent to evolve the QBR generation logic
3. Redeploy improved version

## Design Decisions & Tradeoffs

### Why Human-in-the-Loop for High-Risk Scenarios?
Risk identification in customer relationships requires judgment. HITL gates ensure account execs validate before escalation, reducing false alarms.

### Why Separate Risk & Opportunity Detection Nodes?
Allows different LLM prompting strategies and enables parallel execution, improving latency.

### Why 4-Hour HITL Timeout?
Balances responsiveness (same-day QBR generation) with practical review windows for busy teams.

## Next Steps for Production

1. ✅ Define agent goal and graph structure (this document)
2. ⏳ Implement via Hive UI or Claude Code agent
3. ⏳ Connect to Salesforce/HubSpot APIs
4. ⏳ Test with 5 historical QBRs
5. ⏳ Deploy to staging and validate with real team
6. ⏳ Monitor and evolve based on feedback

---

**Built with [Hive](https://github.com/aden-hive/hive) - Outcome-driven agent development**
