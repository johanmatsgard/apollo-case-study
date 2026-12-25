# Apollo

Elvy's AI marketing crew, one of the tools I build for our team. The code is private, so this is a write-up of what it does and how it's put together.

<img width="1568" height="776" alt="Apollo running on demo data" src="https://github.com/user-attachments/assets/f8452f52-da74-4143-9742-dcc3b81e4df1" />

<sub>Recorded on a demo brand with invented data. None of the figures are real.</sub>

## Background

Our marketing runs across Meta, TikTok, Google, LinkedIn, print, DOOH, partners and door-to-door. For a long time the numbers were all over the place. They're now consolidated in Firestore, our single source of truth, and Apollo is where the marketing team works with them: ad data from each platform alongside the company's real numbers.

I started at Elvy in March 2026, alone in marketing, and Apollo was how I got more done than one person can. In September I got colleagues, and I adapted it into a tool for the team. We use it every day.

## What it does

- Pulls Meta, TikTok, Google and LinkedIn into one view
- Won't rank channels against each other on metrics they measure differently
- Gives recommendations that the team marks as implemented, skipped or watching
- Reads Elvy's own numbers, like signed customers, from Firestore
- Drafts longer texts like press releases and debate articles in Elvy's voice
- Multi-brand login with required 2FA

## How it's put together

```mermaid
flowchart LR
  subgraph Channels
    M[Meta]
    T[TikTok]
    G[Google Ads]
    L[LinkedIn]
  end
  Channels --> J[Background jobs<br/>Inngest]
  J --> DB[(Supabase<br/>Postgres)]
  DB --> APP[Next.js 16<br/>on Vercel]
  FS[(Firestore<br/>source of truth)] --> APP
  APP <--> AI[Anthropic API]
  APP --> R[Recommendations]
  CREW[Marketing team] --> APP
```

The interface is designed as a ship's computer: a bridge, five rooms for different kinds of work, a log of decisions and clearance levels for access.

## How I work on it

I use Claude Code with a separate loop for each kind of work, run as slash commands:

```
docs/loops/
├── CORE.md
├── SHIP.md
├── BRAIN.md
├── DATA.md
├── BET.md
└── ADOPTION.md
```

Changes go to a `preflight` branch with its own environment first. I review there and merge to `main` myself.

## Some choices along the way

Channels aren't ranked against each other on conversions. Meta, TikTok, Google and LinkedIn count conversions and attribution differently, so a side-by-side ranking would be misleading.

Every recommendation needs a verdict. Otherwise suggestions pile up and nobody remembers which ones we acted on.

No manually entered numbers. Everything comes straight from Firestore, so Apollo shows the same figures as the rest of the business.

There's WebGL in a few places. A tool people use a lot is allowed to look good, as long as it doesn't slow down anyone's laptop.

## What comes next

Apollo was never planned as a team's tool. To future-proof it, I am building the next version from the ground up. It is called Orbit Workspace, and it is made in parts that can be improved one at a time, with everything Apollo has taught us. It is being built now: [johanmatsgard.com/work/orbit](https://johanmatsgard.com/work/orbit/)

Stack: Next.js 16, Supabase (EU), Firestore (company data), Inngest, Anthropic SDK, Vercel.

More on how I work: [github.com/johanmatsgard](https://github.com/johanmatsgard#apollo-a-small-team-with-the-reach-of-a-big-one)
