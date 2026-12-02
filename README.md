# Hi, I'm Eleazar

I'm a teacher and learning designer who builds web tools for schools. I've spent 10+ years teaching EFL in bilingual schools, and most of what I build now comes out of problems I ran into directly: planning lessons at midnight, watching a coordinator try to check a lesson plan in the five minutes she had between classes, a new hire trying to learn the school's Eco Code from a slide deck nobody actually reads, a class going sideways because the Wi-Fi died halfway through.

I don't have a CS background — I came up through the classroom. I picked up JavaScript, Supabase and the rest of it because I kept running into things I wanted to fix and didn't want to wait for someone else to build them.

## What I've built

**PUD Workspace.** An internal tool I built at the bilingual school where I currently teach, where planning documents were living in scattered Word files nobody could search or reuse from one year to the next. It's a lesson planning tool built around the school's EpC (Understanding by Design) framework — a single HTML file with Supabase authentication and per-user planning history. I used it myself to put together a full secondary-level literature unit, mapped to the school's own EpC coding system, to make sure it held up under a real planning workload and not just a demo case.

**Sendero de Bienvenida.** Another internal tool built for that same school, where new staff were getting onboarded through a slide deck and a folder of PDFs that almost nothing stuck to. It's an onboarding platform now in pilot testing, ahead of its rollout to new staff in 2027 — 14 topics, 53 steps, each one gated by a quiz you actually have to pass, no "mark as complete" button to fake your way through. Progress and XP are tracked through Supabase, with real login. The first version of the quizzes turned out too easy — mostly elimination-style questions you could guess — so I'm rewriting them as applied scenarios instead. Still in progress.

**Al Día.** At the same school, announcements go out through a messaging platform that works like email: it tells people something was sent, not whether anyone read it. There was no ongoing staff training at all, and surveys lived in loose forms. Al Día is a microlearning and survey module inside the same teacher workspace as PUD Workspace and Sendero de Bienvenida. Leadership publishes short capsules, each one a brief read followed by a check question. The question does two jobs: it checks that the person actually understood the point, and answering it works as an explicit acknowledgment that they received the training, so it stops being something you can say you never saw. Teachers get an in-app notification, and leadership sees who has completed what from their dashboard. Built on Supabase. It works end to end but hasn't been rolled out to staff yet. Next step: if a capsule is overdue, the workspace locks until it's done, so training becomes part of the job instead of an optional extra. Nothing about it is school-specific; it maps directly to compliance and continuous training in a company.

**El Zar de las Webs.** My freelance web dev work. Built and shipped buenfrio.com.ar for a client, hosted on Netlify with DNS through DonWeb, and I'm currently putting together a proposal for a management system with e-commerce for another client.

**English Level Tracker.** A gamified English placement test. Questions adapt as you answer, and getting a set number wrong in a row stops your progress instead of just totaling a score at the end. Live demo: [leveltracker.netlify.app](https://leveltracker.netlify.app/).

**Master Catalog.** A basic online store prototype — product catalog, categories and a browsing/search flow, built to work out store structure and navigation before taking it further.

**AI Persona Chat Platform.** A chat interface where you pick a well-known persona and talk to it. The prompt keeps the model locked into that character for the whole conversation instead of breaking out of it.

## What I'm building next

Andamio is my EdTech venture. It focuses on planning, onboarding, coordination and school management workflows that usually end up scattered across documents, spreadsheets and disconnected systems.

## Tools I use

JavaScript · HTML/CSS · Supabase · PostgreSQL · Node.js · Git · Netlify · Vercel

## Get in touch

📧 avilesejm@gmail.com
