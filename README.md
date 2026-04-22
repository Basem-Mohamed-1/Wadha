# Wadha – Bank Statement Simplifier

**Version 1.0** | **March 2026**  
**Cairo University – Faculty of Computers and Artificial Intelligence**  
**CS251: Introduction to Software Engineering**

---

## Table of Contents

- [Overview](#overview)
- [The Problem We Solve](#the-problem-we-solve)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Performance Targets](#performance-targets)
- [Target Audience](#target-audience)
- [Installation](#installation)
- [Usage](#usage)
- [User Stories](#user-stories)
- [System Navigation](#system-navigation)
- [Business Model](#business-model)
- [Competitive Advantage](#competitive-advantage)
- [SWOT Analysis](#swot-analysis)
- [KPIs](#kpis)
- [Team](#team)
- [License](#license)

---

## Overview

**Wadha** is a mobile application that transforms complex bank statements into simple, easy-to-understand summaries. It helps users with low financial literacy, freelancers, and small business owners track their spending, understand their financial habits, and make better financial decisions – without needing to decipher complicated banking jargon.

---

## The Problem We Solve

- Bank statements are confusing and overwhelming for many people
- Existing apps focus on past spending, not future financial constraints
- Freelancers and people with variable income lack suitable budgeting tools
- Global fintech apps struggle with Arabic text and Egyptian bank statement formats

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Photo Scanning** | Take a photo of your bank statement or upload an existing image |
| **Smart Analysis** | AI-powered OCR extracts and categorizes transactions |
| **Simplified Summaries** | See only the important information – no complex tables |
| **Financial Insights** | Get personalized insights about your spending habits |
| **Bank Linking** | Securely link your banking app for digital statement access |
| **Biometric Login** | Fast, secure access using fingerprint or Face ID |
| **Customizable Layout** | Choose between light/dark themes and condensed/detailed views |

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| **Frontend** | React Native / Flutter (cross-platform) |
| **Backend** | AWS / Google Cloud (scalable infrastructure) |
| **Authentication** | JWT tokens + biometric (Android Keystore / iOS Keychain) |
| **Security Standard** | MASVS compliant |
| **OCR Processing** | Custom AI model trained on Egyptian bank statements |
| **Target OS** | Android 7.0–17.0 \| iOS 13.0–26.0 |

---

## Performance Targets

| Metric | Target |
|--------|--------|
| Sign-in/Sign-up load time | ≤ 5 seconds |
| Panel load time | ≤ 10 seconds |
| Bank linking | 5–20 seconds |
| Database query | ≤ 3 seconds |
| Statement analysis | ≤ 120 seconds |
| Concurrent users supported | 1,000+ |
| Monthly availability | 80% |
| Bank linking error rate | < 5% |
| Authentication error rate | < 10% |

---

## Target Audience

- **Individuals 18+** who handle their own accounts
- **Low financial literacy users** needing simplified statements
- **Freelancers & small business owners** with variable income
- **Digital payment users** tracking mobile wallet transactions

---

## Installation

### Prerequisites

- Android 7.0+ or iOS 13.0+
- Camera access (for photo scanning)
- Storage access (for uploading existing files)
- Biometric hardware (optional, for biometric login)

### Download

The app will be available on:
- **Google Play Store** (Android)
- **App Store** (iOS)

---

## Usage

### Getting Started

1. **Sign Up** – Create an account using your email and phone number
2. **Login** – Access your dashboard using password or biometrics
3. **Add a Statement** – Take a photo, upload a file, or link your bank
4. **View Summary** – See your simplified statement with key insights
5. **Track Insights** – Monitor your spending habits over time

### Main Actions

| Action | How To |
|--------|--------|
| Scan statement | Tap camera icon on home page |
| Upload file | Tap gallery icon on home page |
| Link bank | Go to Profile → Link Bank Account |
| View insights | Scroll down on home page |
| Customize layout | Go to Settings → Appearance |

---



---

---

## Business Model

### Revenue Streams

- **Freemium Model:**
  - **Free Tier:** Basic summaries, limited insights
  - **Paid Subscription ($5/month or $44/year):** Advanced predictive insights, unlimited statements

### Cost Structure

| Metric | Value |
|--------|-------|
| Monthly cost per user | ~$0.856 |
| Subscription price | $5.00/month |
| Yearly price (effective) | ~$3.70/month |
| Gross margin | 83% ($4.14/user) |

---

## Competitive Advantage

| Feature | Wadha | Global Competitors |
|---------|-------|--------------------|
| Arabic OCR + RTL support | ✅ | ❌ |
| Egyptian bank statement formats | ✅ | ❌ |
| Variable income / freelancer focus | ✅ | ❌ |
| "Dry spell" prediction | ✅ | ❌ |
| Localized financial slang | ✅ | ❌ |

---

## SWOT Analysis

### Strengths
- Complete data pipeline infrastructure
- Comprehensive reporting & visualization
- Automated data entry (photo/scan)
- Broad OS compatibility
- Solid security (JWT + MASVS)
- User-centric customization

### Weaknesses
- High infrastructure costs (OCR processing)
- User trust concerns (sensitive data)
- Cannot track cash transactions
- Analysis latency (up to 120 seconds)

### Opportunities
- Market expansion (freelancers, small businesses)
- Direct bank API partnerships
- AI financial coaching
- Digital wallet integration (InstaPay, Vodafone Cash)

### Threats
- Global competitors entering MENA market
- CBE regulation changes
- Data privacy regulations
- Native banking app features
- Security vulnerabilities

---

## KPIs

| KPI | Target |
|-----|--------|
| User Adoption Rate | Measured first month post-launch |
| Monthly Active Users | Processed statements per active user |
| Operational Availability | 80% monthly uptime |
| OCR Accuracy | < 10% error rate |
| Bank Linking Success | < 5% error rate |
| Customer Satisfaction | Average user rating |
| Security Compliance | 100% / Zero critical vulnerabilities |
| Market Penetration | 5% within first year |

---

## Team

| ID | Name | Email | Mobile |
|----|------|-------|--------|
| 20240481 | Mohamed Ayman | 20240481@stud.fci-cu.edu.eg | 01016111955 |
| 20240738 | Ahmed Salah | 20240738@stud.fci-cu.edu.eg | 01203440190 |
| 20240114 | Basem Mohamed | 20240114@stud.fci-cu.edu.eg | 01151930659 |
| 20240376 | Omar Abd-Almonem | 20240376@stud.fci-cu.edu.eg | 01289033515 |

---

## License

This project is developed for academic purposes as part of CS251: Introduction to Software Engineering at Cairo University, Faculty of Computers and Artificial Intelligence.

---

## Contact

For questions or support, please contact any team member via the emails listed above.

---

**Made with ❤️ by Team Wadha | Cairo University | March 2026**
## System Navigation
