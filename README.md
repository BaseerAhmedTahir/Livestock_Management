# LivestockPro 🐄

A full-stack livestock management platform for farm owners and caretakers — track animals, monitor health, manage finances, and identify livestock by QR code, all from the browser.

**[Open the sign-in page](https://livestock-management.vercel.app)** · [View screenshot](docs/screenshot.png)

Access to farm records requires an account. Use a separate test project and sample records for development.

![LivestockPro sign-in](docs/screenshot.png)

## The problem

Small and mid-size farms track animals, health events, breeding, and expenses across notebooks and memory. When an animal changes hands or a caretaker needs its history in the field, that information is slow to find and easy to lose. LivestockPro puts every animal's record — identity, health, lineage, and cost — behind a scannable QR tag and a role-based dashboard, so owners see the whole operation and caretakers see exactly what they need.

## Features

- **Role-based access** — separate Owner/Admin and Caretaker accounts with scoped permissions
- **Animal registry** — profiles with photos, categories, weight, and status tracking
- **QR code identification** — generate and scan QR tags to pull up an animal's full record in the field
- **Health monitoring** — log health events, treatments, and history per animal
- **Financial analytics** — track investments and expenses with interactive charts
- **PDF & report export** — generate printable records with jsPDF and html2canvas
- **Offline-tolerant data** — React Query with persisted cache keeps the app responsive on flaky farm connections
- **Multi-business support** — manage more than one farm/business under a single account
- **Dark mode** — theme-aware UI

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript, Vite, React Router |
| Styling | Tailwind CSS, Headless UI, Lucide icons |
| Data & auth | Supabase (PostgreSQL + auth) |
| Data fetching | TanStack React Query (with persisted cache) |
| Forms & validation | React Hook Form, Yup |
| Charts | Recharts |
| QR & PDF | qrcode, html5-qrcode, jsPDF, html2canvas |

## Getting started

### Prerequisites

- Node.js 18+
- A [Supabase](https://supabase.com) project

### Setup

```bash
git clone https://github.com/BaseerAhmedTahir/Livestock_Management.git
cd Livestock_Management
npm install
```

### Configure Supabase

For a fresh project, review the SQL files in [supabase/migrations](supabase/migrations) and apply them in timestamp order to your development database. If you already have a database, check migration history before applying any missing changes.

Create a local `.env` in the project root. Use the project URL and the public anon key for the same project. Never put a service role key in client code.

```env
VITE_SUPABASE_URL=your-project-url
VITE_SUPABASE_ANON_KEY=your-anon-key
```

Restart Vite after changing environment variables. For a hosted build, set the variables in the deployment environment and rebuild.

```bash
npm run dev
```

### Troubleshooting

| Symptom | What to check |
| --- | --- |
| Missing Supabase environment variables | Check both `VITE_` names in the project root, then restart the development server or rebuild. |
| Sign-in works but farm data is unavailable | Select **Try again**. If it persists, check the project status and the account’s membership in `user_business_roles`. Verify that migrations have been applied. |
| A new owner sees the setup screen | This is expected after a successful lookup with no farms. If you expected existing records, verify the selected project and account before creating a farm. |

For recurring connection problems, include the environment, time, role and sanitized error code in [issue #2](https://github.com/BaseerAhmedTahir/Livestock_Management/issues/2). Keep credentials and farm records private.

## License

MIT
