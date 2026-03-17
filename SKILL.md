---
name: saas-scaffold
description: Scaffold a complete SaaS project folder structure covering the full lifecycle — from idea and validation through development, launch, growth, and scaling. Call this when starting a new SaaS project to create all required folders.
---

When this skill is invoked, scaffold a complete SaaS project folder structure for the user.

## Step 1: Gather inputs

If the user hasn't provided them, ask for:
- **Project name** — used as the root folder name (e.g. `MySaaS`)
- **Location** — where to create it (default: current working directory)

## Step 2: Create the folder structure

Use the Bash tool to run a single `mkdir -p` command that creates all folders at once. Build the full path using `<location>/<project-name>` as the root.

Create exactly this structure:

```
<root>/
├── Idea/
│   ├── Problem Discovery/
│   ├── Market Research/
│   ├── Niche Selection/
│   ├── Competitor Analysis/
│   └── Opportunity Mapping/
├── Validation/
│   ├── Customer Interviews/
│   ├── Landing Page Test/
│   ├── Waitlist/
│   ├── Pre Sales/
│   └── Demand Testing/
├── Planning/
│   ├── Product Roadmap/
│   ├── Feature Prioritization/
│   ├── MVP Scope/
│   ├── Tech Stack/
│   └── Development Plan/
├── Design/
│   ├── Wireframes/
│   ├── UI Design/
│   ├── UX Flows/
│   ├── Prototype/
│   └── Design System/
├── Development/
│   ├── Frontend/
│   ├── Backend/
│   ├── APIs/
│   ├── Database/
│   ├── Authentication/
│   └── Integrations/
├── Infrastructure/
│   ├── Cloud Hosting/
│   ├── DevOps/
│   ├── CI CD/
│   ├── Monitoring/
│   └── Security/
├── Testing/
│   ├── Unit Testing/
│   ├── Integration Testing/
│   ├── Bug Fixing/
│   ├── Performance Testing/
│   └── Beta Testing/
├── Launch/
│   ├── Landing Page/
│   ├── Product Hunt/
│   ├── Beta Users/
│   ├── Early Adopters/
│   └── Public Release/
├── Acquisition/
│   ├── SEO Wins/
│   ├── Content Marketing/
│   ├── Social Media/
│   ├── Cold Email/
│   ├── Influencer Outreach/
│   └── Affiliate Marketing/
├── Distribution/
│   ├── Directories/
│   ├── SaaS Marketplaces/
│   ├── Communities/
│   ├── Partnerships/
│   └── Integrations/
├── Conversion/
│   ├── Sales Funnel/
│   ├── Free Trial/
│   ├── Freemium Model/
│   ├── Pricing Strategy/
│   └── Checkout Optimization/
├── Revenue/
│   ├── Subscriptions/
│   ├── Upsells/
│   ├── Add-ons/
│   ├── Annual Plans/
│   └── Enterprise Deals/
├── Analytics/
│   ├── User Tracking/
│   ├── Funnel Analysis/
│   ├── Cohort Analysis/
│   ├── KPI Dashboard/
│   └── A/B Testing/
├── Retention/
│   ├── User Onboarding/
│   ├── Email Automation/
│   ├── Customer Support/
│   ├── Feature Adoption/
│   └── Churn Reduction/
├── Growth/
│   ├── Referral Programs/
│   ├── Community Building/
│   ├── Product Led Growth/
│   ├── Viral Loops/
│   └── Expansion Strategy/
└── Scaling/
    ├── Automation/
    ├── Hiring/
    ├── Systems/
    ├── Global Expansion/
    └── Exit Strategy/
```

Use a single Bash command with `mkdir -p` for each path. Since folder names contain spaces, quote each path. Example pattern:

```bash
mkdir -p \
  "ProjectName/Idea/Problem Discovery" \
  "ProjectName/Idea/Market Research" \
  ...
```

## Step 3: Confirm and orient the user

After creation:
1. Print a clean tree summary showing the top-level folders created
2. Tell the user where the project lives on disk
3. Suggest starting with **Idea → Problem Discovery** and working forward through the lifecycle stages in order
