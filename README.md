# PAYG Automation Workflow (n8n)

## Overview
This project automates the processing of tractor activity data, billing calculations, and reporting workflows using n8n.

## Problem
Manual processing of tractor activity data (hectares, billing, reporting) was time-consuming and error-prone.

## Solution
Built an automated workflow using n8n to:
- Fetch and process operational data
- Calculate billing metrics
- Generate structured outputs for reporting

## Workflow Components
- Trigger: Scheduled trigger
- Data Processing: Custom JavaScript functions
- Integration: Google Sheets
- Output: Structured billing/report data

## Tech Stack
- n8n
- JavaScript (within function nodes)
- Google Sheets API

## Setup Instructions
1. Import the JSON file into n8n
2. Configure credentials (Google Sheets, etc.)
3. Run workflow

## Architecture
See `/docs/architecture.md`
