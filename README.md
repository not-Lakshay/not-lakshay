# Lakshay Bhardwaj

CS undergrad at LNMIIT Jaipur. I build full-stack apps and AI search tools, mostly in TypeScript, Python and Postgres.

### Projects

**[Gym Rank](https://github.com/not-Lakshay/gym-rank)**: bodyweight-adjusted lifting leaderboards for college gyms · [getgymrank.vercel.app](https://getgymrank.vercel.app)
`Next.js 16` `TypeScript` `Postgres (Neon)` `Auth.js` `Tailwind` `Vercel`
- Overall and weight-class rankings from a single SQL query using window functions
- DOTS scoring tested against published results, with a script asserting the SQL and TypeScript versions agree
- Peer co-signing so self-reported lifts have witnesses; the global board admits only co-signed lifters
- Live with 11 lifters across 2 colleges (LNMIIT, MIT-WPU)

**[Codebase Intelligence](https://github.com/not-Lakshay/ask-my-codebase)**: ask questions about any codebase and get answers that link to the exact lines · [demo](https://ask-my-codebase.vercel.app)
`Python` `FastAPI` `Postgres (pgvector)` `Tree-sitter` `Ollama`
- Dependency map and change-impact analysis for Python and JavaScript, with each link marked confirmed or inferred
- Cutting code at functions instead of fixed windows raised top-5 search hits from 21 to 28 out of 30 test questions
- Keyword search and reranking were built, measured and dropped as defaults because they made plain-English questions worse

**[Insurance Case Search](https://github.com/not-Lakshay/insurance-case-search)**: describe a denied health insurance claim and find similar real cases, who won, and why
`Python` `FastAPI` `SQLite FTS5` `Embeddings` `Reranking`
- Searches about 42,600 published decisions from California's independent medical reviews
- AI summaries can only point to numbered sentences, and the app looks up the quotes, so quotes can't be invented

**[Huss Huss Huss](https://github.com/not-Lakshay/huss-huss-huss)**: swing your arms at the webcam and it plays the meme sound · [huzzer.vercel.app](https://huzzer.vercel.app)
`JavaScript` `MediaPipe Pose` `Web Audio`
- Swing detection measured relative to the body, not the camera frame, so torso twist and drift don't fake swings
- Tested against twisting, motion blur, clapping and jitter with simulated-movement tests

**[Topic Roulette](https://github.com/not-Lakshay/topic-roulette)**: spin for a topic, talk about it, and get feedback on how it went · [topicwheel.vercel.app](https://topicwheel.vercel.app)
`Next.js` `TypeScript` `Auth.js` `Postgres (Neon)`

### Stack

TypeScript · JavaScript · Python · C++ · React · Next.js · Node/Express · FastAPI · PostgreSQL · MongoDB · Tailwind CSS · Git

### Contact

[LinkedIn](https://www.linkedin.com/in/lakshaycse/) · [X](https://x.com/Lakshay_yy) · [lakshay.link@gmail.com](mailto:lakshay.link@gmail.com)
