# Dylan Carter

Computer Science B.S. candidate at the University of Central Florida (Expected Dec 2026).  
I build backend systems, full-stack apps, and game AI. Currently focused on backend engineering with spatial data (FastAPI + PostGIS) and LLM features that only act through validated, structured outputs.

## 🔭 What I’m working on
- **[Automated Permit Driver Grading System](https://github.com/FarrukhAnwar1/SDG6-Driving)** — UCF Senior Design (6-person team): a cross-platform mobile app that grades permit drivers in real time from phone sensors. I work on the backend.
  - Bootstrapped the **FastAPI** backend: SQLAlchemy/MySQL models, JWT auth, an all-or-nothing trip-upload API, and 74 pytest tests
  - Replaced the planned Google Roads API with a self-hosted **OpenStreetMap** road database in **PostGIS**: no per-request fees, and drivers’ GPS data stays on our servers
  - Live speed limits come from a PostGIS nearest-neighbor (KNN) search, with limits inferred for the ~91% of residential streets that have none posted
- **PianoArrange** — locally hosted web app: give it sheet music (MIDI/MusicXML) or an audio recording and get back a piano arrangement at your level, as MIDI, MusicXML, or PDF
  - **FastAPI + React**, built on a tempo-independent score representation, a JSON edit DSL of pure operations, and a validator for what two hands can actually play
  - Grades difficulty 0–10 on the ABRSM/RCM scale with an explainable model whose feature weights are fitted from labelled examples
  - Plain-English edits (“make the left hand easier in bars 5–8”) through the **Claude API** with structured outputs; the model never touches notes, and every edit is validated before it applies

## 🧩 Recent projects
- **Second Fate** — a 2D Soulslike Metroidvania built in **Unity** by a 5-person team · [▶ Play on itch.io](https://mathematicalgod.itch.io/second-fate) (Windows) · [Source](https://github.com/andres-n-castro/Second-Fate)
  - I built all of the enemy and boss AI in **C#**: 6 enemy types and 5 two-phase bosses on a reusable hierarchical state machine with a shared blackboard
  - Raycast perception (line of sight, ledges, walls) with hysteresis, plus data-driven combat tuning through ScriptableObject profiles
- **Chatwoot (course fork)** — real-time visitor page tracking from the JavaScript SDK through a **Rails** API to a **Vue 3** dashboard over WebSockets, with RSpec/Vitest tests

## 💼 Experience
- **Unity Developer Intern, YouROK Corp.** (Apr–Jul 2026) — migrated five feature modules of a cross-platform mobile app from a legacy REST API to **GraphQL** and built an offline-first persistence layer

## 🛠 Tech I use
**Languages:** Python, Java, C/C++, C#, JavaScript, SQL, Ruby, PHP  
**Backend:** FastAPI, Node.js/Express, Ruby on Rails, REST, GraphQL, WebSockets  
**Data:** PostgreSQL/PostGIS, MySQL, MongoDB, SQLAlchemy, Redis (RQ)  
**Frontend & games:** React, Vue 3, Unity  
**AI:** Claude API (structured outputs), Claude Code  
**Testing & DevOps:** pytest, Jest, RSpec, Vitest, GitHub Actions, Docker, Linux  
**Tools:** Git, Postman, VS Code, Visual Studio

## ✅ What I care about
- Building systems that are reliable, testable, and easy to reason about
- Clear interfaces, clean data flow, and practical debugging
- Shipping useful features instead of just demos

## 📫 Contact
- Email: dylancar38@gmail.com  
- GitHub: https://github.com/carterdyl
