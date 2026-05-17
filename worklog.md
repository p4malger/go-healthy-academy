# Worklog — Go Healthy Academy Admin Features

## Date: 2026-05-15

### Task: Add 4 Automation Features to GHA Conference Landing Page

---

### Feature 1: WhatsApp Auto-Notification to Organizer ✅

**Files created/modified:**
- `src/app/api/notify-organizer/route.ts` — New API route for sending WhatsApp notifications
- `src/app/api/submissions/route.ts` — Modified POST handler to trigger WhatsApp notification + confirmation email on new registration

**How it works:**
- When a new submission is created via `POST /api/submissions`, the server automatically fires a non-blocking call to `/api/notify-organizer`
- The notify-organizer route formats registration details into a clean WhatsApp message
- It tries Twilio WhatsApp API first (if `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_WHATSAPP_FROM` are set)
- Falls back to WhatsApp Business API (if `WHATSAPP_API_TOKEN`, `WHATSAPP_PHONE_ID` are set)
- If neither is configured, logs the notification to console (graceful fallback)
- The confirmation email is also sent automatically on new registration

---

### Feature 2: Admin Dashboard Protected by Password ✅

**Files created:**
- `src/app/admin/page.tsx` — Full admin dashboard with login screen
- `src/app/api/admin/login/route.ts` — Login endpoint
- `src/app/api/admin/logout/route.ts` — Logout endpoint
- `src/app/api/admin/submissions/route.ts` — Submissions CRUD with search
- `src/lib/admin-auth.ts` — Shared auth utility (cookie-based)

**How it works:**
- Login screen with password authentication against `ADMIN_PASSWORD` env variable
- HTTP-only cookie `gha_admin_token` set on successful login (SHA-256 hash of the password)
- All admin API routes verify the cookie before serving data
- Dashboard shows:
  - Stats cards: Total registrations, today's registrations, this week's registrations
  - Full table of all registrations with search/filter
  - Delete individual registrations
  - Export to Excel button
  - Send Reminder button (with confirmation dialog)
  - Quick view of each registration details (modal)
- Premium dark/glass design matching the main site's aesthetic
- Responsive design (desktop table + mobile card layout)
- Framer Motion animations throughout

---

### Feature 3: Export Registrations to Excel ✅

**Files created:**
- `src/app/api/admin/export/route.ts` — Excel export endpoint

**How it works:**
- Uses the `xlsx` npm package to generate Excel files
- Protected by admin auth (same cookie verification)
- Returns a downloadable `.xlsx` file with columns: #, Nom, Profession, Email, Téléphone, Message, Date d'inscription
- Column widths are optimized for readability
- Filename includes current date: `GHA_Inscriptions_YYYY-MM-DD.xlsx`
- Download button in the admin dashboard header

---

### Feature 4: Send Reminder Email Before Event ✅

**Files created:**
- `src/app/api/admin/send-reminder/route.ts` — Manual reminder endpoint
- `src/app/api/admin/cron-reminder/route.ts` — Cron-compatible reminder endpoint

**How it works:**
- **Manual reminder** (`POST /api/admin/send-reminder`): Sends reminder emails to ALL registered participants with an email address. Uses the same nodemailer setup from the confirmation route. Professional HTML email template with event details and preparation checklist.
- **Cron reminder** (`GET /api/admin/cron-reminder?key=CRON_SECRET`): Designed to be called by an external cron service. Sends reminders only on specific days before the event (7 days, 3 days, 1 day before). Includes urgency-based styling (green/amber/red) based on days remaining. Secured with a cron secret key.
- Both endpoints handle SMTP-not-configured gracefully (log to console)
- "Send Reminder" button in the admin dashboard with confirmation dialog

---

### Environment Variables Added

```
ADMIN_PASSWORD=GoHealthy2026!
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_WHATSAPP_FROM=
WHATSAPP_API_TOKEN=
WHATSAPP_PHONE_ID=
```

---

### Testing Results

- ✅ Main site (`/`) loads correctly — 200 OK
- ✅ Admin page (`/admin`) loads with login screen — 200 OK
- ✅ Login with correct password — success, cookie set
- ✅ Admin submissions API — returns data with stats
- ✅ Excel export — generates valid .xlsx file
- ✅ Cron reminder — correctly reports days until event
- ✅ Send reminder — logs to console (SMTP not configured)
- ✅ WhatsApp notification — triggered on new submission, logs to console
- ✅ Logout — clears cookie successfully

## 2026-03-05 — Move Site Settings into Admin Dashboard

### Task
Move all site settings from the floating `SettingsPanel` component INTO the admin dashboard at `/admin`, and remove `SettingsPanel` from the main page.

### Changes Made

#### 1. `/src/app/admin/page.tsx` — Complete rewrite
- Added `ConfigProvider` and `ThemeProvider` wrapping (since admin is a separate route, it needs its own context providers)
- Added **tab-based navigation** with two tabs:
  - **📊 Tableau de bord** (Dashboard) — All existing admin functionality (stats, registrations table, export, reminders, delete)
  - **⚙️ Paramètres du site** (Site Settings) — All config fields migrated from `SettingsPanel`
- Settings tab includes ALL 6 categories from SettingsPanel:
  - Vidéos (VIDEO_PRESENTATION_URL, VIDEO_TESTIMONIAL_URL)
  - Images (SPEAKER_IMG, LOGO_IMG)
  - Galerie Photos (GALLERY_IMG_1 through GALLERY_IMG_6)
  - Textes & Événement (10 fields)
  - WhatsApp (2 fields)
  - Témoignages (12 fields)
- Added **theme toggle** (dark/light mode) in the header using `useTheme()`
- Added **Save button** with "Sauvegardé ✓" toast feedback
- Added **Reset button** with confirmation dialog
- Added **preview sections** for videos (iframe) and speaker image
- Collapsible category sections with icon + title + Arabic subtitle
- Smooth tab transitions using Framer Motion AnimatePresence
- Full light/dark mode support using `useTheme()`
- Active tab indicator with animated amber bottom border (layoutId animation)

#### 2. `/src/app/page.tsx` — Removed SettingsPanel
- Removed `import SettingsPanel from "@/components/settings-panel"`
- Removed `<SettingsPanel />` from the JSX in `PageContent`
- Kept `ConfigProvider` and `ThemeProvider` wrapping (still needed for main page to read config/theme)
- Kept the hidden ● link to /admin in the Footer

### Architecture Notes
- The admin page is a separate Next.js route, so it needs its own `ThemeProvider > ConfigProvider` wrapping
- The localStorage keys are shared (`gha_site_config` and `gha_theme`), so changes made in admin WILL reflect on the main page after refresh
- Component tree: `ThemeProvider > ConfigProvider > AdminContent`

### Verification
- Dev server compiles successfully with no errors
- Both `/` and `/admin` routes respond with 200 status
- Lint check passes (only pre-existing warning in theme-context.tsx)

---
Task ID: 1
Agent: Main
Task: Move all settings into admin dashboard & cleanup

Work Log:
- Reviewed full admin/page.tsx (1200 lines) — already has settings tab with CATEGORIES
- Reviewed settings-panel.tsx — orphaned, not imported anywhere (button hidden with className="hidden")
- Verified admin page already has: Tab navigation (Dashboard + Settings), all CATEGORIES, Save/Reset, Theme toggle
- Deleted orphaned src/components/settings-panel.tsx
- Verified dev server running on port 3000 (HTTP 200 on both / and /admin)

Stage Summary:
- Settings panel functionality was ALREADY integrated into admin dashboard at /admin
- The old floating settings panel was just orphaned code, now removed
- Admin dashboard has two tabs: "Tableau de bord" (stats, registrations) and "Paramètres du site" (all settings)
- Footer has tiny ● link to /admin
- Server confirmed running and responding
