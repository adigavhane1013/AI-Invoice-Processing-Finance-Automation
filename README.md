# AI Invoice Processing & Finance Automation

## Overview

AI Invoice Processing & Finance Automation is an intelligent workflow automation system that extracts invoice data from PDF and image invoices, validates the extracted information, detects duplicate invoices, stores records in Google Sheets, and sends automated notifications.

The system combines OCR, AI-powered data extraction, workflow automation, and cloud integrations to reduce manual invoice processing effort.

---

## Problem Statement

Organizations often receive invoices in PDF or image formats and manually enter invoice details into spreadsheets or accounting systems.

This process is:

* Time-consuming
* Error-prone
* Difficult to scale
* Vulnerable to duplicate entries
* Inefficient for tracking high-value invoices

This project automates the complete invoice processing pipeline.

---

## Features

* Automated invoice intake through Gmail and Webhooks
* OCR-based text extraction
* AI-powered invoice field extraction
* Invoice validation
* Duplicate invoice detection
* Google Sheets integration
* Automated email notifications
* High-value invoice alerts
* Low-code workflow automation using n8n

---

## Tech Stack

### Automation

* n8n

### OCR

* OCR.Space API

### AI

* Groq LLM

### Storage

* Google Sheets

### Notifications

* Gmail

### Integration

* Webhooks

---

## Workflow Architecture

Invoice Source
↓
Gmail Attachment / Webhook Upload
↓
Normalize Input
↓
OCR.Space Text Extraction
↓
Text Cleaning
↓
Groq AI Data Extraction
↓
Response Parsing
↓
Invoice Validation
↓
Duplicate Detection
↓
Google Sheets Storage
↓
Email Notifications

---

## Workflow Components

### 1. Gmail Invoice Trigger

Monitors incoming invoice emails.

### 2. Webhook Upload

Accepts manual invoice uploads.

### 3. Normalize Input

Converts incoming files into a standard format.

### 4. OCR Extraction

Extracts text from invoices.

### 5. Text Cleaning

Removes OCR noise and formatting issues.

### 6. AI Extraction

Extracts structured invoice information.

### 7. Validation

Checks whether required invoice fields exist.

### 8. Duplicate Detection

Compares invoice numbers against existing records.

### 9. Google Sheets Storage

Stores processed invoice records.

### 10. Notifications

Sends success, failure, duplicate, and high-value alerts.

---

## Extracted Invoice Fields

* Invoice ID
* Vendor Name
* Invoice Number
* Invoice Date
* Due Date
* Amount
* GST Number
* Email
* Phone Number
* Category
* Payment Status
* Priority
* Source
* OCR Status
* Duplicate Status
* Created At
* Processed At

---

## Example Use Case

1. User uploads an invoice PDF.
2. OCR extracts invoice text.
3. AI identifies invoice details.
4. Validation checks required fields.
5. Duplicate detection verifies uniqueness.
6. Invoice is stored in Google Sheets.
7. Notification email is sent.
8. High-value invoices trigger alerts.

---

## Benefits

* Faster invoice processing
* Reduced manual work
* Improved accuracy
* Duplicate prevention
* Centralized invoice tracking
* Automated finance workflow

---

## Future Improvements

* MySQL/PostgreSQL integration
* Dashboard and analytics
* Multi-user authentication
* Payment tracking
* Approval workflows
* ERP integration
* WhatsApp notifications

---

## Author

Aditya Gavhane

AI, Automation, and Workflow Engineering
