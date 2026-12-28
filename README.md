# Dylan Carter

Software engineer and pianist. B.S. in Computer Science, University of Central Florida (Dec 2026).  
I build full-stack apps, backend systems, and game AI. Currently focused on music technology, real-time 3D graphics, and LLM features that only act through validated, structured outputs.

## 🔭 What I’m working on
- **PianoArrange** — locally hosted web app (**FastAPI + React**): give it a recording or sheet music (MIDI/MusicXML) and get back a piano arrangement at your level, as MIDI, MusicXML, or PDF

  ![PianoArrange’s home view: a grand piano in a sunlit 3D room, with markers on the notebook, pencil, keys, and wastebasket, and a song bar with difficulty levels below](images/pianoarrange-room.jpg)

  <a href="images/pianoarrange-notebook.jpg"><img src="images/pianoarrange-notebook.jpg" width="49%" alt="The notebook: Minuet in G as sheet music, graded 3.75, with bars 9 to 12 highlighted after a plain-English edit moved the left hand down an octave"></a> <a href="images/pianoarrange-watch.jpg"><img src="images/pianoarrange-watch.jpg" width="49%" alt="The watch view: the same piece as notes falling onto a piano keyboard, gold for the right hand and green for the left"></a>

  - **Transcription:** switching from Basic Pitch to **Transkun** raised note F1 from 0.78 to 0.98 on excerpts from five held-out performances. My first test set overlapped with the models’ training data, so I replaced it before comparing them
  - **Notation:** a recording becomes a readable score with triplets, a key signature, pedal, tempo changes, ornaments, and dynamics. It plays back as it was performed or as it’s written
  - **3D interface:** the app is a room with a grand piano, built with **React Three Fiber** and **Blender**. The notebook on the piano holds your sheet music, and the keys open a falling-notes view with video export. Cut draw calls from 183 to 106 per frame by replacing one glass material that made Three.js render the room twice
  - **Difficulty:** grades 0–10 on the ABRSM/RCM scale with an explainable 12-feature model, fitted with pairwise ranking and isotonic regression on a small set of labelled examples
  - **Plain-English edits** (“make the left hand easier in bars 5–8”) through the **Claude API** with structured outputs, limited to 10 edit operations. The model never touches notes; every edit is validated before it applies, and the result is repaired so two hands can play it
  - **Testing:** AI-assisted changes are reviewed against 2,300+ tests (pytest, Vitest, Playwright), which run on every pull request in GitHub Actions

## 🧩 Recent projects
- **Automated Bug Localization** — replication of an FSE 2026 paper (4-person team, Nov–Dec 2026): [Denoising Fault Localization with Test Line Proximity](https://doi.org/10.1145/3808110), which finds likely bugs by how close code ran to a test’s failure
  - Fixed a weighting rule that favored lines farther from the failure when scores were negative, cutting the cases that did worse than the baseline from 41 to 2 out of 195
  - Expanded the **Python** evaluation pipeline from 5 to 44 scoring formulas while keeping its default output, and tested it in **Docker** on 15 bugs from projects including Scrapy, Keras, and Tornado
  - Simulated reordering test statements by tracing data dependencies back from the failing line. I set the success criteria before the evaluation and reported no gain over the original method
- **[Automated Driver Grading System](https://github.com/FarrukhAnwar1/SDG6-Driving)** — UCF Senior Design (6-person team, Jun–Dec 2026): a cross-platform mobile app that grades student drivers in real time from phone sensors. I built the [backend](https://github.com/FarrukhAnwar1/SDG6-Driving/tree/main/backend).
  - **FastAPI** backend: SQLAlchemy/MySQL models, JWT auth, an all-or-nothing trip-upload API, and 74 pytest tests
  - Replaced the planned Google Roads API with a self-hosted **OpenStreetMap** road database in **PostGIS**: no per-request fees, and drivers’ GPS data stays on our servers
  - Fixed speed limits being taken from roads up to 75 meters away: a PostGIS nearest-neighbor (KNN) query now matches each GPS point to the closest drivable road, with limits inferred for the ~91% of residential streets that have none posted
- **Second Fate** — a 2D Soulslike Metroidvania built in **Unity** by a 5-person team · [▶ Play on itch.io](https://mathematicalgod.itch.io/second-fate) (Windows) · [Source](https://github.com/andres-n-castro/Second-Fate)
  - I built all of the enemy and boss AI in **C#**: 6 enemy types and 5 two-phase bosses on a reusable hierarchical state machine with a shared blackboard
  - A flying enemy adjusts its attack choices in real time to how often the player dashed in the last five seconds ([code](https://github.com/andres-n-castro/Second-Fate/blob/main/Assets/Scripts/AI/States/FWSStates.cs))
  - Raycast perception (line of sight, ledges, walls) with hysteresis, boss hitboxes synced to animation frames, and data-driven combat tuning through ScriptableObject profiles
- **Chatwoot (course fork)** — real-time visitor page tracking from the JavaScript SDK through a **Rails** API to a **Vue 3** dashboard over WebSockets, with RSpec/Vitest tests

## 💼 Experience
- **Unity Developer Intern, YouROK Corp.** (Apr–Jul 2026)
  - Traced lost saves on iOS and Android to a file path that worked only in the Unity Editor, then fixed it and added offline-first JSON storage that keeps edits through network outages
  - Migrated five modules of a cross-platform mobile app from REST to **GraphQL** and resolved mismatches between client queries and the live server schema
  - Built reusable components for posts, threaded comments, search, and feeds, plus a dashboard that summarizes daily activity

## 🛠 Tech I use
**Languages:** Python, Java, C/C++, C#, JavaScript, SQL, GLSL, Ruby, PHP  
**Backend:** FastAPI, Node.js/Express, Ruby on Rails, REST, GraphQL, WebSockets  
**Data:** PostgreSQL/PostGIS, MySQL, MongoDB, SQLAlchemy, Redis (RQ)  
**Frontend & games:** React, Vue 3, Unity  
**Graphics:** Three.js, React Three Fiber, WebGL, Blender  
**Music & ML:** MIDI, MusicXML, librosa, PyTorch, NumPy, model evaluation  
**AI:** Claude API (structured outputs), Claude Code  
**Testing & DevOps:** pytest, Vitest, Playwright, Jest, RSpec, GitHub Actions, Docker, Linux  
**Tools:** Git, Postman, VS Code, Visual Studio

## ✅ What I care about
- Building systems that are reliable, testable, and easy to reason about
- Clear interfaces, clean data flow, and practical debugging
- Shipping useful features instead of just demos

## 📫 Contact
- Email: dylancar38@gmail.com  
- GitHub: https://github.com/carterdyl
