# recruitment-candidate-automation

# Recruitment Candidate Automation

## What it does
When a candidate submits an application form on a recruitment agency website, this automation:

1. Creates a contact in OnePageCRM automatically
2. Tags the contact by role type (Accounting, Engineering, IT etc)
3. Saves their background information to their contact record
4. Creates a next action — "Review candidate and respond within 24 hours"
5. Sends an instant Gmail notification to the recruiter with all candidate details
6. Logs the application to Google Sheets for tracking

## The problem it solves
Small recruitment agencies lose candidates to competitors because response times are slow and applications get missed in a busy inbox. This automation makes sure every application is captured instantly, the recruiter is notified immediately, and nothing falls through the cracks.

## Tools used
- Tally — candidate application form
- Make.com — automation layer
- OnePageCRM — candidate CRM and next action management
- Gmail — instant recruiter notification
- Google Sheets — candidate tracker

## Flow
Tally form submitted → OnePageCRM contact created → tagged by role type → background saved → next action created → Gmail notification to recruiter → Google Sheets row logged

## Status
✅ Complete and working
