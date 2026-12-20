# GymDesk — Your Gym. One Platform.

**Live pilot:** https://getgymdesk.netlify.app

GymDesk is a gym management and discovery SaaS platform that connects three groups on one system:

- **Gym owners/managers** — register a gym, set membership plans and prices, invite staff with permissions, approve online admissions, track members/payments/renewals, view AI insights, and send WhatsApp reminders.
- **Gym staff/receptionists** — register walk-in members, collect payments, and renew memberships, with exactly the permissions the owner grants.
- **Members/customers** — discover gyms, compare plans/prices/timings/facilities, apply online from home, and track their membership, expiry, and payment history.

## How it works

1. A gym owner registers the gym; it stays `pending_review` until platform approval.
2. Approved gyms are published to the public discovery page with real plans and prices.
3. A customer applies online; the application lands in the gym's dashboard inbox.
4. The owner approves — a member record, membership history, and payment record are created automatically (duplicate phone numbers reuse the existing member and extend the membership).
5. The member links their account and sees plan, expiry, days left, and payments, and can request renewal.
6. Owners get AI insights (revenue, expiring members, pending payments, application summaries) and one-tap WhatsApp reminders.

## Tech stack

- **Frontend:** HTML, CSS, JavaScript (static site, deployed on Netlify)
- **Backend:** Supabase (PostgreSQL, Auth, Row Level Security)
- **Security:** every business record carries `gym_id`; RLS policies ensure each gym only sees its own data, the public only sees approved + published gyms, and role-escalation is blocked by database triggers. Staff permissions are enforced in the dashboard UI and by RLS.
- **Automation:** WhatsApp click-to-send reminders (expiry, payment, admission, welcome). Full auto-send via the official WhatsApp Business API is a launch step.

## Pages

| Page | Purpose |
| --- | --- |
| `index.html` | Landing page |
| `discover.html` | Public gym discovery + online application |
| `register.html` | Owner signup, gym registration, plans, staff invitations, gym profile |
| `dashboard.html` | Owner/staff dashboard: members, payments, applications inbox, reports, AI insights, WhatsApp reminders, settings |
| `member.html` | Member portal: membership, expiry, payments, renewal request, account linking |

## Database

PostgreSQL schema (Supabase): `profiles`, `gyms`, `gym_staff`, `membership_plans`, `members`, `member_memberships`, `payments`, `applications`, `audit_logs` — all with Row Level Security enabled.

## Status

Pilot live (December 2026). Built in 10 tested phases: prototypes → cloud database & security → registration/onboarding → cloud dashboard → discovery → online admissions → member portal → AI insights → WhatsApp reminders → launch.

Next: pilot with a real gym, OTP-based account linking, WhatsApp Business API automation, custom domain.

## Author

**Syed Ayman** — B.E. Computer Science student, Hyderabad, India.
[GitHub](https://github.com/Syed-Ayman07) · [LinkedIn](https://www.linkedin.com/in/syed-ayman-6a930b426)
