# Evently

Book a concert ticket or run the guest list for a wedding. Evently handles both public events and invite-only events with the same seat count, payment flow and ticket code.

![Evently demo](docs/evently-demo.gif)

## Features

- **Public events.** Browse upcoming events, filter by category and price, search by name or place.
- **Invite-only events.** Hidden from search and listings. Guests open them with an invite code.
- **Seat limits.** Bookings stop the moment the last seat goes.
- **Free and paid bookings.** Free events confirm instantly. Paid ones hold the seat while payment goes through, then issue the ticket.
- **Ticket codes and check-in.** Every booking gets a code. Hosts check guests in at the door.
- **Three roles.** Guest, Host and Admin each see their own dashboard. Admins also manage users and events.

## Interface

- Cinematic home page: a drifting photo background, flowing line animation, word-by-word headline reveal and scroll reveals.
- Kokonut UI components ported to JSX: Slide Text Button, Particle Button (pending, success and error states) and Background Paths.
- Every route fades in. The dashboard sidebar has a sliding active marker and animated stat counters.
- Respects `prefers-reduced-motion`.
- Theme: imperial purple, orchid accents, Fraunces for headings, Inter for text, die-cut ticket notches.

## Tech stack

| Area | Tools |
| --- | --- |
| UI | React, Tailwind CSS 4 |
| Routing | TanStack Router (file-based) |
| Data | TanStack Query |
| Motion | Motion (`motion/react`) |
| Icons | Phosphor Icons |
| Build | Vite |

## Getting started

```bash
npm install
npm run dev
```

The app expects the Evently API at `http://localhost:5000/api`. To point it elsewhere, create a `.env` file:

```
VITE_API_URL=https://your-api.example.com/api
```

## Project structure

```
src/
  assets/            logo and hero photo
  components/
    ui/              Kokonut ports and motion helpers
    dashboard/       sidebar, panels, cards, event form
    common/          badges, fields, loading and empty states
    layout/          public layout and footer
  lib/
    api/             one file per API area (auth, events, bookings, ...)
    auth/            AuthProvider, token handling
  routes/            file-based routes
  evently.css        theme tokens and base styles
```

## Routes

| Path | Who | What |
| --- | --- | --- |
| `/` | Everyone | Landing page |
| `/events`, `/events/:id` | Everyone | Public listing and event page |
| `/invite`, `/invite/:code` | Everyone | Enter an invite code and book |
| `/login`, `/signup` | Everyone | Authentication |
| `/dashboard` | Signed in | Overview |
| `/dashboard/bookings` | Signed in | My bookings, pay or cancel |
| `/dashboard/my-events` | Host, Admin | Create, edit, invite and check in guests |
| `/dashboard/admin/*` | Admin | All users and all events |
| `/dashboard/profile` | Signed in | Edit profile |

## Credits

Button and background components are adapted from [Kokonut UI](https://kokonutui.com) (MIT).
