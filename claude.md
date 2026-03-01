# LinkedIn Job Scraper Automation

## Project Overview
Automated LinkedIn job scraping system for UI/UX design positions using n8n, Apify, Google Sheets, and AI-powered CV tailoring.

## Architecture
```
Schedule (6h) → Apify Scraper → Filter (Remote) → Dedupe → Google Sheets → AI Tailoring
```

## Configuration

### Credentials
| Service | Status | Details |
|---------|--------|---------|
| Apify | Configured | Token: YOUR_APIFY_TOKEN |
| Google Sheets | Ready | OAuth2 configured in n8n (id: iEmucGq1mgT6ERlm) |
| OpenRouter | Configured | API key provided |

### Job Search Parameters
- **Keywords**: UI Designer, UX Designer, Product Designer, UI/UX Designer
- **Location**: Remote only
- **Job Types**: Full-time, Contract
- **Results**: 50-100 per run

### Schedule
- Frequency: Every 6 hours
- Cron: `0 */6 * * *`

## Google Sheet Structure
| Column | Description |
|--------|-------------|
| Job ID | Unique identifier |
| Title | Job title |
| Company | Company name |
| Location | Job location |
| URL | LinkedIn URL |
| Posted Date | When posted |
| Description | Full description |
| Status | New/Applied/Rejected/Interview |
| Tailored Summary | AI-generated CV points |
| Cover Letter | AI cover letter draft |
| Scraped At | Timestamp |

## User Profile (for AI tailoring)
- **Role**: UI/UX Designer
- **Skills**: Figma, Adobe XD, User Research, Prototyping, Wireframing
- **Additional Details**: TBD

## Workflow ID
- **ID**: kqM1IbeA7PSo1UPX
- **URL**: https://n8n.srv928043.hstgr.cloud/workflow/kqM1IbeA7PSo1UPX
- **Status**: Deployed (Inactive - needs activation)

## Google Sheet
- **URL**: https://docs.google.com/spreadsheets/d/1IMRLifI9pEH_UsPHX5OoCOEtLErlGamwqLj6wHYYiWQ/edit?gid=0#gid=0

## Notes
- Project created: 2026-02-03
- Workflow deployed: 2026-02-03
- Status: Ready for Testing
