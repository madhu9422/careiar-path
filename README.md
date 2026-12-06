# MADHU CAREER AI — Starter Website

A Next.js + Supabase starter for a private job-search and application approval workspace.

## What is included

- Premium responsive dashboard and chat-inspired career workspace design
- Email/password sign-up and login with Supabase Auth
- Database schema for profiles, jobs, daily reports, applications and activity logs
- Daily search endpoint protected by `CRON_SECRET`
- Optional Tavily search adapter for discovering public-web job leads
- Approval endpoint that records your approval but intentionally does not submit an application
- Vercel cron schedule targeting 08:00 India Standard Time (02:30 UTC)
- Search profile defaults: India-wide + remote, SOC/Cybersecurity/AWS, minimum ₹24 LPA, 1 year experience

## Important: what still needs configuration

This is a runnable starter, not a deployed or fully connected autonomous service. It does not contain API keys, your resume, Gmail credentials, or job portal credentials.

Before real daily searching:
1. Create a Supabase project.
2. Run `supabase/schema.sql` in Supabase SQL Editor.
3. Copy `.env.example` to `.env.local` and fill Supabase URL, anon key and service role key.
4. Add a `TAVILY_API_KEY` to enable public web discovery.
5. Deploy to Vercel and add the same environment variables.
6. Vercel cron runs `/api/cron/daily-search` at 02:30 UTC (08:00 IST). Vercel Cron availability may depend on your plan; check your Vercel plan and logs.

## Windows local setup

Install Node.js LTS first: https://nodejs.org/

Open PowerShell in this project folder and run:

```powershell
Copy-Item .env.example .env.local
# Edit .env.local and fill your Supabase values
npm install
npm run dev
```

Open http://localhost:3000

## Supabase Auth setup

In Supabase Dashboard:
- Authentication → URL Configuration
- Set Site URL to `http://localhost:3000` for local testing.
- Add `http://localhost:3000/**` to Redirect URLs.
- For deployment, add your Vercel domain too.
- Enable email confirmation if desired.

## Daily search schedule

`vercel.json` contains `30 2 * * *`, which is 02:30 UTC / 08:00 IST. Cron schedule is UTC-based. The search endpoint requires:

`Authorization: Bearer YOUR_CRON_SECRET`

Set `CRON_SECRET` in Vercel environment variables. Do not expose the service role key or cron secret in browser code.

## Email and application approvals

The project deliberately does not send emails or submit job applications yet. The approval endpoint records an approval state only. Before enabling sending:
- Configure Gmail OAuth with least-privilege Gmail send scope.
- Store refresh tokens encrypted server-side, never in localStorage or client code.
- Show recipient, subject, full email body and attachments in the approval screen.
- Require a separate explicit confirmation for each email and each job-portal submission.
- Implement a provider-specific portal adapter only where permitted; CAPTCHA/OTP and portal restrictions must remain user-assisted.

## Job search accuracy

Search results are unverified leads. This starter does not invent salary, client name, posting date, experience or match scores. A lead must be checked against the employer's official job page before being marked qualified. The ₹24 LPA minimum is a hard filter for the qualified shortlist; undisclosed salary stays "unverified", not assumed to qualify.

## Next development milestones

1. Add job lead verification + AI resume/JD matching.
2. Add report chat UI with previous daily reports.
3. Add resume upload and tailored document generation.
4. Add Gmail OAuth + email preview + explicit send approval.
5. Add per-portal form preparation and user-assisted CAPTCHA/OTP handling.
6. Add application tracking and exportable Excel report.

## Security

- Never commit `.env.local`.
- Use Supabase Row Level Security.
- Keep `SUPABASE_SERVICE_ROLE_KEY`, `CRON_SECRET`, AI/search API keys and OAuth secrets server-only.
- Configure production redirect URLs and a strong password policy.
