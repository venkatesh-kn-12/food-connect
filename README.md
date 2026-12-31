# 🌱 Food-Connect: Smart Food Redistribution System

A web platform that moves surplus food from donors to the people, animals or recycling facilities that can use it. It scores each donation for freshness, routes it to a suitable destination, tracks delivery, and shows the fill level of an IoT smart bin.

🔗 **Live demo:** [foodflow-smart-share.lovable.app](https://foodflow-smart-share.lovable.app). Choose Donor, Volunteer or Receiver to explore without creating your own account.

Aligned with UN Sustainable Development Goals **2** (Zero Hunger), **12** (Responsible Consumption and Production) and **13** (Climate Action).

> **Project status:** prototype / demonstration. See [Known limitations](#known-limitations) before using it with real food or real users.

## Features

- **Role-based portals** for donors, volunteers, receivers and administrators
- **One-click demo access** for the donor, volunteer and receiver roles
- **Smart segregation** into human consumption, animal feed, biogas or compost
- **Live monitoring** that re-scores active items every 2 minutes and downgrades them as they age
- **Countdown to next downgrade** for pending items
- **Automatic receiver assignment**, choosing the eligible organisation with the fewest deliveries
- **IoT smart bin monitor** showing fill level, with manual pickup claiming
- **Admin dashboard** with activity totals and estimated impact

## How it works

```mermaid
flowchart LR
    D[Donor submits food] --> S[Segregation engine]
    B[Smart bin] --> V
    S --> V[Volunteer accepts]
    V --> A[Receiver auto-assigned]
    A --> P[Picked up]
    P --> L[Delivered]
    L --> C[Receiver confirms]
```

### Segregation engine

The engine in `src/lib/smartSegregation.ts` is a deterministic, **rule-based** model. Its three layers are named after CNN, LSTM and RL concepts, but no machine learning models are trained or run.

| Layer | Role |
|---|---|
| Feature extraction ("CNN") | Maps food type to a risk tier and base decay rate, adjusted for storage and temperature |
| Spoilage simulation ("LSTM") | Applies decay at 0.5× for hours 0–3, 1× for hours 3–8 and 1.8× after 8 hours, with an 8-point danger-zone penalty |
| Decision policy ("RL") | Picks a category from score thresholds |

| Safety score | Category |
|---|---|
| 60–100 | Human consumption |
| 38–59 | Animal feed |
| 18–37 | Biogas |
| 0–17 | Compost |

| Risk tier | Examples |
|---|---|
| High | Rice, meat, seafood, dairy, egg dishes, meat gravies |
| Medium | Cooked vegetables, dal, pasta, bread |
| Low | Fruits, dry foods, packaged food, biscuits |

> ⚠️ The scores are illustrative and have not been validated against food safety standards.

### Smart bin

The app polls the `sensor_data` table every 3 seconds for the latest reading from `BOX-01`. A distance of **8.4 cm or more** means empty and **2.5 cm or less** means full. Volunteers can claim a pickup at **6 cm or less**.

The sensor firmware and hardware gateway are not included in this repository.

## Tech stack

| Area | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite |
| Styling and UI | Tailwind CSS, shadcn/ui, Radix UI, Lucide, Framer Motion |
| Backend | Supabase (PostgreSQL, Auth, Row Level Security) |
| Testing and linting | Vitest, Testing Library, Playwright config, ESLint |

## Getting started

### Prerequisites

- Node.js 18 or later, with npm
- A [Supabase](https://supabase.com) project

### 1. Install

```bash
git clone https://github.com/venkatesh-kn-12/food-connect.git
cd food-connect
npm install
```

### 2. Configure environment

Create a `.env` file in the project root:

```env
VITE_SUPABASE_PROJECT_ID="your-project-id"
VITE_SUPABASE_URL="https://your-project-id.supabase.co"
VITE_SUPABASE_PUBLISHABLE_KEY="your-anon-public-key"
```

Never put a `service_role` or secret key in a `VITE_` variable, because it would be visible in the browser.

### 3. Set up the database

Run the files in `supabase/migrations/` in filename order using the Supabase SQL Editor.

The smart bin also needs a `sensor_data` table, which the migrations don't create. This minimal schema matches what the app reads:

```sql
create table public.sensor_data (
  id bigint generated always as identity primary key,
  box_id text not null,
  distance numeric not null,
  created_at timestamptz not null default now()
);

alter table public.sensor_data enable row level security;

create policy "Authenticated users can read sensor data"
  on public.sensor_data for select to authenticated using (true);
```

Your device or gateway needs its own secure way to insert readings. To test the display, add one manually:

```sql
insert into public.sensor_data (box_id, distance) values ('BOX-01', 4.2);
```

### 4. Set up accounts

**Demo roles:** the demo buttons sign in as `<role>_demo@sfrs.com`, creating the account if needed. This requires email sign-ups to be enabled and email confirmation turned off. Use this only in a demo project.

**Administrator:** create a user under Supabase Authentication, then run:

```sql
update auth.users
set raw_user_meta_data = coalesce(raw_user_meta_data, '{}'::jsonb) || '{"role":"admin"}'
where email = 'admin@example.com';

insert into public.user_roles (user_id, role)
select id, 'admin' from auth.users where email = 'admin@example.com';
```

### 5. Run

```bash
npm run dev
```

Open `http://localhost:8080`.

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |
| `npm test` | Run tests once |
| `npm run test:watch` | Run tests in watch mode |

## Project structure

```
src/
├── components/          # Smart bin, navbar, badges, timers, UI primitives
├── hooks/               # Authentication and utility hooks
├── integrations/        # Supabase client and generated types
├── lib/                 # Segregation engine, organisations, shared types
├── pages/               # Role gateway and role portals
└── test/                # Test setup and tests
supabase/migrations/     # Database schema and RLS policies
```

## Data model

| Table | Purpose |
|---|---|
| `profiles` | User details, created automatically at signup |
| `user_roles` | Role assignments used by database policies |
| `food_items` | Donations, category, safety score and status |
| `distributions` | Volunteer assignments and delivery progress |
| `sensor_data` | Smart bin readings (set up manually, see above) |

## Known limitations

- **Status changes may not sync across devices.** RLS only lets donors (and admins) update food items. Other updates can be kept in browser `localStorage` without reaching the database.
- **Admin access is not fully enforced in the UI.** The interface role comes from user metadata and the admin sign-in form, so it should not be treated as a security boundary.
- **Demo credentials are in the source code.**
- **Receiver organisations are sample data** defined in `src/lib/organizations.ts`.
- **Impact figures are estimates** based on fixed multipliers, not measurements.
- **Food type is inferred from risk tier**, so high-risk vegetarian foods such as rice or paneer are stored as non-veg.
- **"Force Wipe Database" only hides older records in that browser.** It does not delete database rows.
- **`npm run iot-server` does not work**, as `iot-server.cjs` is not in the repository.
- **Test coverage is minimal**, with a single placeholder test.

## Roadmap

- [ ] Enforce roles server-side and add RLS policies for each workflow step
- [ ] Publish the sensor firmware and add the `sensor_data` migration
- [ ] Validate spoilage rules with food safety guidance
- [ ] Replace sample organisations with verified receivers
- [ ] Add real tests for the segregation engine and delivery flow

## Contributing

1. Fork the repository.
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes and open a pull request.

## License

No license file is currently included, so all rights are reserved by default. Add a `LICENSE` file if you want others to reuse the code.
