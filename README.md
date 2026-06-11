Grocery Splitter - Project Overview
Objective

Build a web application that automates grocery bill splitting across three households:

Home (Mersey Street)
In-Laws (Hollypoint Avenue)
Drysdale Family (Drysdale Street)

The application will allow users to upload grocery receipt images, extract receipt contents using OCR, assign items to households, and automatically calculate weekly household totals.

Target Architecture
Frontend
React + TypeScript
Material UI
Hosted on Cloudflare Pages (future deployment)
Backend
Python FastAPI
REST APIs for receipt upload, OCR processing, item assignment, and reporting
Hosted on Render (future deployment)
Database
SQLite for receipt, item, and allocation storage
Cloudflare R2 for persistent backup and synchronization (future deployment)
OCR Processing
Phase 1: Local Tesseract OCR
Future Phase: Google Vision API or Azure AI Vision for improved accuracy
Development Approach

The application will be built locally first to reduce complexity and accelerate learning.

Initial architecture:

Browser
→ React Frontend
→ FastAPI Backend
→ SQLite Database

Cloud deployment will be introduced only after the core functionality is working locally.

Development Roadmap
Week 1 - Project Setup & File Upload
Goal

Establish frontend and backend communication.

Deliverables
Create React application
Create FastAPI backend
Implement receipt image upload
Save uploaded image locally
Display upload success message
Week 2 - Image Preview & API Integration
Goal

Verify end-to-end image handling.

Deliverables
Display uploaded receipt image
Improve frontend UI
Validate image upload workflow
Week 3 - OCR Integration
Goal

Extract text from receipt images.

Deliverables
Integrate Tesseract OCR
Process uploaded receipts
Display extracted receipt text
Week 4 - Receipt Parsing
Goal

Convert OCR text into structured receipt items.

Deliverables
Parse item names
Parse prices
Create itemized receipt structure

Example:

Milk 2% - $5.99
Eggs - $4.99
Bananas - $2.49

Week 5 - Household Assignment
Goal

Assign receipt items to households.

Deliverables
Household selection interface
Support shared item allocation
Save assignments

Households:

Home
In-Laws
Drysdale Family
Week 6 - Database Integration
Goal

Persist all receipt and allocation data.

Deliverables
Create SQLite schema
Store receipts
Store items
Store allocations

Tables:

households
receipts
receipt_items
allocations
Week 7 - Weekly Reporting
Goal

Generate household summaries.

Deliverables
Weekly spending report
Household totals
Summary dashboard

Example:

Home: $124.12
In-Laws: $82.15
Drysdale Family: $97.32

Future Enhancements
Google Vision API integration
Cloud deployment
Cloudflare R2 synchronization
Automatic item assignment suggestions
PDF report generation
Household user accounts
Mobile responsive/PWA support
AI-assisted receipt parsing