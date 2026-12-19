# Ticket Tracker

A small task/ticket tracker mobile app I built with Expo and React Native for an ING4 ISI practical evaluation.

## What it does

- Add a ticket with a title and optional description
- Move it through **created**, **ongoing**, and **completed**
- Rate completed tickets with stars
- Expand a ticket for details and delete it with confirmation
- See completed count at a glance

Data stays in memory, so it resets when the app restarts. There's a short recording in [`ticket-tracker-demo.mp4`](ticket-tracker-demo.mp4).

## Stack

Expo SDK 54 (Expo Router), React Native 0.81, React 19, TypeScript, NativeWind / `twrnc`, React Native Paper, and Bottom Sheet.

## Run it

You need Node.js 20+ and [pnpm](https://pnpm.io). For running on a phone, install [Expo Go](https://expo.dev/go).

```bash
git clone https://github.com/NinjaShadowBoy/Practical-Evaluation-ticket-tracker-Abena_Alex-ING4ISI.git
cd Practical-Evaluation-ticket-tracker-Abena_Alex-ING4ISI
pnpm install
pnpm start
```

Scan the QR code in Expo Go (or Camera on iOS), or press `a` (Android), `i` (iOS), or `w` (web). You can also run `pnpm android`, `pnpm ios`, `pnpm web`, or `pnpm lint`.

## Key files

- `app/(tabs)/index.tsx`: ticket list screen
- `components/ui/Ticket.tsx`: ticket card (status, rating, delete)
- `components/ui/AddTicketModal.tsx`: new ticket form
- `interfaces/ticket.interface.ts`: `Ticket` type
