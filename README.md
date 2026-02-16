# InstaOutreachOS

Automated software platform for marketers to scale Instagram outreach in a compliant way.

## Compliance Guarantee
- **No Bots**: We do not send automated DMs or perform automated likes/follows.
- **Assisted Workflow**: The platform prepares the strategy and drafts; humans perform the action.
- **Official APIs**: Designed for Meta Graph API compatibility.

## Setup Instructions

### 1. Prerequisites
- Node.js 20+
- PostgreSQL database
- Redis (optional, for BullMQ - basic implementation uses Cron/DB)

### 2. Installation
```bash
npm install
npx prisma generate
```

### 3. Environment Variables
Copy `.env` and fill in:
- `DATABASE_URL`: Your PostgreSQL connection string.
- `NEXTAUTH_SECRET`: A random string for session encryption.
- `OPENAI_API_KEY`: Required for the AI personalization engine.

### 4. Running Locally
```bash
npm run dev
```

## Deployment
This app is ready for deployment on:
- **Vercel**: Connect your GitHub repo and set environment variables.
- **Railway/Fly.io**: Use the provided Dockerfile or buildpacks.

## Human-in-the-loop Workflow
1. **Import Leads**: Upload your target handles via CSV.
2. **Setup Campaign**: Define your outreach sequence steps.
3. **Generate Queue**: Every morning, the system picks the best leads to contact.
4. **Perform Outreach**: Open the generated tasks, click "Open Profile", copy the AI-drafted message, and send it manually.
5. **Log Outcome**: Mark as sent to advance the lead in your CRM.
