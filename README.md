# AppointmentFlow AI

AppointmentFlow AI is a frontend-only SaaS demonstration for WhatsApp appointment booking, customer scheduling conversations, staff calendars, confirmations, reminders, services, automations, analytics, onboarding, and billing.

All customers, phone numbers, messages, appointments, payments, metrics, and channel connections are deterministic mock data. This repository contains no WhatsApp or Meta credentials, messaging backend, production authentication, payment processing, private APIs, or customer information.

## Routes

Public: `/`, `/pricing`, `/login`, `/signup`, `/forgot-password`, `/checkout`, `/onboarding`

Workspace: `/app/today`, `/app/conversations`, `/app/calendar`, `/app/customers`, `/app/services`, `/app/automations`, `/app/analytics`, `/app/settings`, `/app/settings/billing`

## Development

```bash
npm ci
npm run dev
npm run lint
npm run typecheck
npm run build
```

Built with Next.js App Router, TypeScript, Tailwind CSS, Phosphor Icons, Recharts, and browser-local demo state.

Created by Ahsan Inam for XsolAI. © 2026 XsolAI. All rights reserved.

