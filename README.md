# Game Community Platform

A modular, game-agnostic community platform designed to centralize
game updates, player feedback, creators, and discussion in one place.

This project aims to reduce fragmented communication across Discord,
Reddit, Twitter, YouTube, and Twitch by providing a single,
configurable hub per game.

---

## Core Principles

- Game-agnostic core (no hardcoded game logic)
- Modular sections (enabled per game)
- Config over hardcoding
- Website-first (no desktop/mobile apps initially)
- No video hosting (embeds only)
- No real-time chat (forums > noise)

---

## Initial Use Case

RuneScape 3 will be used as the first live example game hub.
It is not official or affiliated with Jagex.

---

## V1 Scope

### Must Have
- User authentication
- Game pages
- Game-specific feed
- Posts (updates, feedback, discussions)
- Comments
- Basic moderation roles

### Explicitly Out of Scope (V1)
- Real-time chat
- Video hosting
- In-game integrations
- Advanced analytics
- Monetization

---

## Platform Architecture

### Core
- Users
- Games
- Game memberships
- Posts
- Comments
- Votes (later)

### Modules
- Updates
- Feedback
- Community
- Creators
- Live (embed only)

Each module is a filtered view of shared core data.

---

## Tech Stack (Planned)

- Frontend: Next.js (App Router)
- Styling: Tailwind CSS
- Backend: Supabase (Auth + Postgres)
- Hosting: Vercel (free tier)

---

## Development Roadmap

### Phase 1 – Foundation
- Auth
- Game model
- Game page routing
- Base layout

### Phase 2 – Core Feed
- Post creation
- Feed display
- Game scoping

### Phase 3 – Interaction
- Comments
- Roles
- Moderation

---

## Status

🚧 Early development – solo project
