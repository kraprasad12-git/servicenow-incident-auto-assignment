# servicenow-incident-auto-assignment
ServiceNow Incident Auto Assignment & Priority Management
Project Overview
This project automates incident assignment and critical incident escalation using ServiceNow Business Rules, GlideRecord, and Notifications.

Business Requirement
Support teams manually assigned incidents to resolver groups, causing delays and inconsistencies.

The objective was to:

Automate incident routing
Identify critical incidents
Escalate major incidents
Automatically notify support teams
Assignment Logic
Category	Assignment Group
Network	Network Team
Hardware	Hardware Team
Software	Software Team
Critical Incident Logic
Impact = High
Urgency = High

↓

Priority = Critical

↓

Assignment Group = Major Incident Team
Workflow
Incident Created
        ↓
Category Validation
        ↓
Auto Assignment
        ↓
Priority Evaluation
        ↓
Major Incident Escalation
        ↓
Notification Triggered
Technologies Used
Incident Management
Business Rules
GlideRecord
Notifications
Assignment Groups
Screenshots
See the screenshots folder for implementation screenshots.

Outcome
Reduced manual effort by automatically assigning incidents and escalating critical incidents to the appropriate support teams.

