# SFMC Query Search (All SQL Queries in One View)

Quick utility to retrieve all SQL Query Activities in a Salesforce Marketing Cloud (SFMC) Business Unit using an internal Fuel3 API endpoint.

Instead of clicking through Automation Studio manually, this gives you a full overview in seconds — including query names, SQL text, target Data Extensions, and metadata.

---

## Key Links (Most Important)

**API Endpoint (replace `sXX` with your stack):**

    https://mc.s51.marketingcloudapps.com/AutomationStudioFuel3/fuelapi/automation/v1/queries/?page=1&pageSize=500

**JSON Formatter (for readability):**  
https://jsonlint.com/

---

## What You Get

The API response includes:

- Query Activity name  
- Full SQL query text  
- Target Data Extension  
- Created / modified dates  
- Other metadata  

This is especially useful for:

- Auditing large accounts  
- Troubleshooting data flows  
- Migration / cleanup work  
- Understanding dependencies across automations  

---

## How to Use

### 1. Open the API URL

Paste the endpoint into your browser (while logged into SFMC).

> Replace `s51` with your own stack (e.g. `s7`, `s10`, etc.)

---

### 2. Pretty-print the JSON (optional but recommended)

Open your browser console and run:

    fetch(location.href)
      .then(r => r.json())
      .then(d => console.log(JSON.stringify(d, null, 2)))

---

### 3. Search and analyze

- Copy the formatted JSON  
- Paste into your editor  
- Search across all queries instantly  

---

## Other Useful Endpoints

You can swap `queries` in the URL for:

- `scripts` → SSJS Script Activities  
- `imports` → Import Activities  

---

## Notes

- This uses an internal (undocumented) SFMC endpoint  
- Behavior may change without notice  
- Requires an active authenticated SFMC session  

---

## Video Walkthrough

Full explanation and demo:  
https://www.youtube.com/watch?v=741ENxv_3OM

---

## Sponsor

This tip is brought to you by Redpill Linpro — Salesforce partner helping businesses get more out of Marketing Cloud.

https://www.redpill-linpro.com/en/products/salesforce

---

## Tags

`sfmc` `salesforce-marketing-cloud` `automation-studio` `sql` `api` `marketing-ops` `sfmc-tools`
