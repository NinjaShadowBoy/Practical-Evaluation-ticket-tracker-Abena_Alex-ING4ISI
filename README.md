# Ticket Tracker

A small mobile app for tracking tickets (tasks), built with Expo and React
Native as a practical evaluation for the ING4 ISI course, by Abena Alex.

What you can do:

- Add a ticket with a title and an optional description
- Move it through its states: **created**, **ongoing**, **completed**
- Rate completed tickets with stars
- Expand a ticket to see its details, and delete it (with a confirmation)
- See how many tickets are done at a glance

Tickets are kept in memory, so they reset when the app restarts.
A short demo is in [`ticket-tracker-demo.mp4`](ticket-tracker-demo.mp4).

## Tech

- Expo SDK 54 with Expo Router (file-based routing in `app/`)
- React Native 0.81, React 19, TypeScript
- NativeWind / twrnc for styling, React Native Paper, Bottom Sheet

## Run it

You need Node.js 20 or newer and [pnpm](https://pnpm.io) (the lockfile is
`pnpm-lock.yaml`). To run on a phone, install
[Expo Go](https://expo.dev/go) on it.

```bash
git clone https://github.com/NinjaShadowBoy/Practical-Evaluation-ticket-tracker-Abena_Alex-ING4ISI.git
cd Practical-Evaluation-ticket-tracker-Abena_Alex-ING4ISI
pnpm install
pnpm start
```

Then:

- scan the QR code with Expo Go (Android) or the Camera app (iOS), or
- press `a` for an Android emulator, `i` for the iOS simulator, `w` for the web.

`pnpm android`, `pnpm ios` and `pnpm web` start straight on that platform.
`pnpm lint` runs ESLint.

## Project layout

```
app/(tabs)/index.tsx          the ticket list screen
components/ui/Ticket.tsx      a single ticket card (state, rating, delete)
components/ui/AddTicketModal.tsx  the "new ticket" form
interfaces/ticket.interface.ts    the Ticket type
```
