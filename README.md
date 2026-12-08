# SamePage

**Every decision in a production, in one place.**

## Demo video

https://drive.google.com/file/d/1CjJ5TdiCahHOkuJujgkdfaYHS7rAwlcL/view?usp=sharing

## The problem

Client, agency and production read the same brief differently. Decisions get lost in email threads, decks, call notes and people's heads. One late change can cost a week and a lot of money.

## What it does

- **Flags what doesn't add up** across briefs, emails and call notes
- **Turns open points into client questions** that the team reviews before they go out
- **Shows when an approved decision changes**, with what it costs and who has to sign off
- **Keeps everyone on the same dates** with one shared project timeline

## Trust by design

- Every finding quotes its source, and the quote is checked against the original text
- Nothing is approved by the AI alone: a person decides, and a change waits for whoever has the final say

## Architecture

```mermaid
flowchart LR
    A["Web app<br/>React and Vite"] <--> B["API<br/>Python and FastAPI"]
    B <--> C["Language model<br/>via OpenRouter"]
```

## Screenshots

All brands, companies, people and figures shown here are fictional.

### Conflict flags

![Findings, each with an exact quote from its source](docs/screenshots/01-findings.png)

### Client questions

![Open points turned into multiple-choice questions for the client](docs/screenshots/02-client-questions.png)

### A changed approved decision

![New client feedback that reopens decisions already approved](docs/screenshots/03-changed-decision.png)

![A change request with cost and time, waiting for the person with the final say](docs/screenshots/04-approval-waits.png)

### Shared timeline

![Project timeline with a pending change and the dates that would move](docs/screenshots/05-timeline.png)

![The same timeline in dark mode](docs/screenshots/06-timeline-dark.png)

## Team

- **Amaan Rais Shah**: ML and backend
- **Jan Wittmaack**: UX and design

## Context

Built for the PROMPTR challenge at the medianet CreativeTech AI Hackathon 2026 (NLND, Berlin).

SamePage is an independent prototype. It is not owned, developed or endorsed by PROMPTR.

## Source code

Source code is private. For access or collaboration, contact me via LinkedIn: https://linkedin.com/in/amaanrais

---

© 2026 Amaan Rais Shah and Jan Wittmaack. All rights reserved.
