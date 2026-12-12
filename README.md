> **Fork in progress.** This repository is the hardware checkout and room reservation site for the UW **VR/AR committee**, a separate organisation from Synaptech. It is live, but the logo, the preview screenshot and the screenshots in the guides still show Synaptech's branding, and room reservations are not built yet. For the agreed scope and current status, see [AGENTS.md → This is a fork](AGENTS.md#this-is-a-fork).

# VR/AR Hardware Portal
The VR/AR Hardware Portal is how the UW VR/AR committee lends out its equipment. Members browse available hardware, request a loan, complete the training for it and sign a loan agreement; admins review and approve the request and record which AirTag goes out with the hardware; and everything from pickup to return is tracked with barcode scanning (UW-issued tags), automated emails, and a full audit trail. Room reservations are planned.

<img width="100%" src="public/admin-user-dashboard-preview.png"></img>

## Tools & Technologies

- **Frontend**: React, TypeScript, Vite, React Router
- **Backend**: Supabase (Postgres, Auth, Storage, Edge Functions), Resend (automated emails)
- **Barcode scanning**: zxing-wasm, barcode-detector
- **PDF**: jsPDF, pdf-lib
- **Testing & linting**: Vitest, React Testing Library, Oxlint
- **Deployment & CI**: Cloudflare, GitHub Actions

## Usage documentation

### Member functionality
- Authentication
  - [Login & create account](documentation/user-facing/login-create-account.md)
  - [Complete profile setup](documentation/user-facing/complete-profile-setup.md)
- Inventory
  - [Browse hardware inventory](documentation/user-facing/browse-hardware-inventory.md)
- Hardware loans
  - [Check out hardware](documentation/user-facing/check-out-hardware.md)
  - [Return hardware](documentation/user-facing/return-hardware.md)
  - [Manage my hardware loans](documentation/user-facing/manage-my-hardware-loans.md)

### Administrator functionality
- Hardware loans
  - [Check out hardware](documentation/admin-facing/check-out-hardware.md)
  - [Return hardware](documentation/admin-facing/return-hardware.md)
  - [Manage all hardware loans](documentation/admin-facing/manage-all-hardware-loans.md)
- Inventory
  - [Manage inventory (add / edit items)](documentation/admin-facing/manage-inventory.md)
  - [Manage AirTags](documentation/admin-facing/manage-airtags.md)
  - [Run an inventory audit](documentation/admin-facing/run-inventory-audit.md)
- Email
  - [Manage automated email content](documentation/admin-facing/manage-automated-email-content.md)
  - [View automated email log](documentation/admin-facing/view-automated-email-log.md)
- Administrative
  - [Manage user roles](documentation/admin-facing/manage-user-roles.md)
  - [Access app audit log](documentation/admin-facing/access-app-audit-log.md)

## Development environment setup

#### Prerequisites
- Node.js installed
- Access to the VR/AR committee's Supabase project (a new project, built from the migrations in `supabase/migrations/`)
- Access to the VR/AR committee's Resend account

#### 1. Install packages
```bash
npm install
```
#### 2. Add Supabase keys
Create an ```.env.local``` file and paste the corresponding API key and project URL:
```
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```
#### 3. Add Resend keys
Run the following commands with the corresponding API key value.
```
npx supabase secrets set RESEND_API_KEY=
npx supabase secrets set EMAIL_FROM_ADDRESS="<sender name> <address@your-verified-domain>"
npx supabase secrets set EMAIL_ARCHIVE_CC=<committee inbox>   # must match EMAIL_ARCHIVE_ADDRESS in src/lib/org.ts
```
#### 4. Build & run
```bash
npm run dev
```


## License

```
Copyright © 2026 Synaptech (University of Washington). All rights reserved.

This software and its source code are the property of Synaptech Registered Student Organization
(RSO) and are made available publicly for transparency and portfolio purposes. Current Synaptech 
RSO officers and members may use, modify, and deploy this project for club operations. Reproduction,
redistribution, or use of this software or its source code outside of Synaptech RSO, in whole or
in part, for any purpose, requires prior written permission from Synaptech RSO leadership.
```
