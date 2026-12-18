<h1>Hi, I'm Punarnava</h1>

### I build LLM and voice applications that you can measure, with evaluations, tests and safety checks, not just a demo.

- Final-year CSE student at BMS College of Engineering, Bengaluru (graduating 2027). Open to SDE and AI engineering roles.
- 4 projects live with public demos: **AR3**, **NeuroRoute**, **MedVoice** and **FileSignal**, with 391 tests across them.
- Built for the Nebius × NVIDIA Global AI Hackathon, the PayPal AI Hackathon, SNH'26 and the Gnani.ai Great Indian AI Internship Challenge.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/punarnavaviswanath4) [![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:punarnava4@gmail.com)

## Stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=py,cpp,java,c,ts,fastapi,nodejs,express,react,postgres,docker,git,githubactions&perline=13" alt="Python, C++, Java, C, TypeScript, FastAPI, Node.js, Express, React, PostgreSQL, Docker, Git, GitHub Actions" />
</p>

Python, TypeScript, FastAPI, Node.js, React, PostgreSQL, Docker, pytest, NVIDIA Nemotron, MCP

## Projects

### [AR3](https://github.com/punar4/ar3/tree/v3)

> Decides what to do with a failed UPI, card or PayPal payment (retry, reroute, ask the customer, stop, or send to a person) and explains why. A rule table, NVIDIA Nemotron read twice, and 17 safety checks; the model diagnoses, code decides, and it acts only after a person approves.

- 98% correct on 150 labelled UPI and card failures vs 31% for rules alone, with 0 unsafe retries vs 50 for retrying everything
- 81% on 286 held-out cases built from real public gateway error codes (first run; a fix for its 3 unsafe retries is in progress)
- 94–97% on 31 PayPal sandbox cases, 0 unsafe vs 11; also runs as an MCP tool for AI agents
- v3: security hardening (ledger, kill switch, signed decisions, rate limits) and a public demo API; 143 tests
- Same models on two inference providers (Nebius, Isoquant): 83–85% on the 286 held-out cases on both; switching provider changed no more decisions than a rerun, at 3.4x lower cost on Isoquant
- [Live demo](https://ar3-v3.onrender.com) · [PayPal demo](https://ar3-paypal.onrender.com/) · [UPI and card demo](https://ar3-payments.streamlit.app) · [Video](https://youtu.be/xibzvzKGmOY)
- Built for the Nebius × NVIDIA Global AI Hackathon and the PayPal AI Hackathon

In simple words: like an experienced bank clerk who looks at a bounced payment and tells you whether to try again, try another counter, or stop.

`Python` `FastAPI` `NVIDIA Nemotron` `PayPal Orders API` `MCP` `pytest`

### [NeuroRoute](https://github.com/punar4/neuroroute/tree/v2)

> A self-optimizing router for AI requests. For every request it picks the cheapest model that can handle it, escalates to a bigger one only when its confidence is low, and answers repeated questions from a cache with no model call.

- Decides each route in 1.4 ms, before any model call; OpenAI-compatible API, runs fully offline in mock mode
- Security pass: admin-only request log, signed sessions, daily and per-session spend caps, upload checks, CSP; CI runs ruff, bandit and pip-audit; 81 tests
- [Live demo](https://neuroroute4.onrender.com) · [Video](https://youtu.be/tJ1UqWVmnC8)
- Built for SNH'26 (SpectoV National Hackathon)

In simple words: like a hospital front desk that sends a cold to the nurse and a heart problem to the specialist, so nobody waits and nobody overpays.

`Python` `FastAPI` `kNN routing` `Semantic cache` `Docker`

### [MedVoice](https://github.com/punar4/med-voice)

> An elder presses one button, asks about their tablets in spoken Kannada, and hears the answer from their own confirmed prescription. Emergencies are checked first (one-tap 108), and no answer is AI-written.

- 66% → 97% on 38 real voice clips after fixing general bugs, then 12/12 on unseen clips with every emergency caught; 140 tests
- [Live demo](https://med-voice-afia.onrender.com/elder/FJ8uBWhh2cVQ5CTUUyPK2Q) · [Video](https://youtu.be/eC4Pf11Z2jo)
- Built solo for the Gnani.ai Great Indian AI Internship Challenge

In simple words: like a grandchild who knows every tablet in the box and answers the same question patiently, every time.

`FastAPI` `React` `TypeScript` `Gnani Prisma and Timbre` `Postgres` `Docker`

### [File Ready (part of FileSignal)](https://github.com/punar4/filesignal)

> Pre-filing GST and TDS checks for SME finance teams, built the day after a finance-automation founder described the problem at Bengaluru Tech Summit.

- Matches a Tally/Zoho purchase register with GSTR-2B and checks TDS under section 393 of the new Income-tax Act; on a sample month it finds ₹51,660 of ITC on hold and ₹29,160 of missed TDS; 15 tests
- [Live demo](https://filesignal.onrender.com)

In simple words: like a proofreader who checks your tax papers before you hand them in.

### [Portal Watch (part of FileSignal)](https://github.com/punar4/filesignal-watch)

> Alerts the team when the GST, income tax or TRACES portal is back up, with quiet hours for the nightly GST maintenance window. No AI model, nothing stored.

- 12 tests · [Live demo](https://filesignal-watch.onrender.com)

In simple words: like a friend who texts you the moment the government office reopens.

`Node.js` `Express` `Docker`

## Now

- AR3: a rule fix for the 3 unsafe held-out cases, then held-out run 2
- NeuroRoute: rerunning the benchmark on a larger set, and adding Isoquant as a provider
- MedVoice: reminder calls at dose time, and testing with more voices
- An eye-tracking reading assistant that reads aloud whatever you're looking at on screen
- Learning: Anthropic's "Building with the Claude API" course, and NVIDIA × Nebius's "Agentic AI" course

<p align="left">
  <img src="https://streak-stats.demolab.com/?user=punar4&hide_border=true" alt="GitHub streak" />
</p>
