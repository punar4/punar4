<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=52&duration=4000&pause=100000&color=FFFFFF&background=00000000&center=true&vCenter=true&width=900&height=70&lines=Punarnava+Viswanath" />
    <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=52&duration=4000&pause=100000&color=24292F&background=00000000&center=true&vCenter=true&width=900&height=70&lines=Punarnava+Viswanath" />
    <img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=52&duration=4000&pause=100000&color=24292F&background=00000000&center=true&vCenter=true&width=900&height=70&lines=Punarnava+Viswanath" width="100%" alt="Punarnava Viswanath" />
  </picture>
  <br />
  <sub><b>Final-year CSE student · Builds LLM and voice applications with evaluations, tests and safety checks</b></sub>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=26&duration=2200&pause=1500&color=2F81F7&background=00000000&center=true&vCenter=true&width=860&height=60&lines=%3E+building+AR3%2C+NeuroRoute%2C+MedVoice%2C+FileSignal.;%3E+4+projects+live.+391+tests." width="100%" alt="Animated introduction" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/punarnavaviswanath4">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:punarnava4@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/punar4">
    <img src="https://img.shields.io/badge/GitHub-171717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

<br />

## 🧬 about

```python
punarnava = {
    "based"    : "Bengaluru, India",
    "studying" : "B.E. CSE, BMSCE '27",
    "builds"   : "LLM and voice applications you can measure, with evaluations, tests and safety checks, not just a demo",
    "projects" : ["AR3", "NeuroRoute", "MedVoice", "FileSignal"],
    "seeking"  : "SDE / AI engineering roles",
}
```

<br />

## 🚀 projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>💳 <a href="https://github.com/punar4/ar3/tree/v3">AR3</a></h3>
      <sub><b>Decision layer for failed payments · UPI, card, PayPal</b></sub>
      <p>Decides what to do with a failed payment (retry, reroute, ask the customer, stop, or send to a person) and explains why. A rule table, NVIDIA Nemotron read twice, and 17 safety checks; duplicate or pending payments are never retried, and it acts only after a person approves.</p>
      <ul>
        <li><b>98%</b> on the 150-case design set vs 31% for rules alone; <b>0 unsafe</b> retries vs 50</li>
        <li><b>81%</b> on 286 held-out cases from real gateway error codes (first run)</li>
        <li>94–97% on 31 PayPal sandbox cases; runs as an MCP tool; <b>143 tests</b></li>
        <li>Nebius vs Isoquant on the same models: 83–85% on both, <b>3.4x cheaper</b> on Isoquant</li>
      </ul>
      <p><i>In simple words: like an experienced bank clerk who looks at a bounced payment and tells you whether to try again, try another counter, or stop.</i></p>
      <p>
        <code>Python</code> <code>FastAPI</code> <code>NVIDIA Nemotron</code> <code>PayPal API</code> <code>MCP</code>
      </p>
      <a href="https://github.com/punar4/ar3/tree/v3"><img src="https://img.shields.io/badge/GITHUB-171717?style=for-the-badge&logo=github&logoColor=white" alt="AR3 GitHub" /></a>
      <a href="https://ar3-v3.onrender.com"><img src="https://img.shields.io/badge/LIVE_DEMO-3B82F6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="AR3 live demo" /></a>
      <a href="https://youtu.be/xibzvzKGmOY"><img src="https://img.shields.io/badge/VIDEO-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="AR3 video" /></a>
      <br /><sub>Also: <a href="https://ar3-paypal.onrender.com/">PayPal demo</a> · <a href="https://ar3-payments.streamlit.app">UPI and card demo</a> · Built for the Nebius × NVIDIA Global AI Hackathon and the PayPal AI Hackathon</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🧭 <a href="https://github.com/punar4/neuroroute/tree/v2">NeuroRoute</a></h3>
      <sub><b>Self-optimizing router for AI requests</b></sub>
      <p>For every request it picks the cheapest model that can handle it, escalates to a bigger one only when confidence is low, and answers repeated questions from a cache with no model call. OpenAI-compatible API, runs fully offline in mock mode.</p>
      <ul>
        <li>Decides each route in <b>1.4 ms</b>, before any model call</li>
        <li>Hardened for public use: admin-only request log, signed sessions, spend caps, upload checks, CSP</li>
        <li>CI runs ruff, bandit and pip-audit; <b>81 tests</b></li>
        <li>Built for SNH'26 (SpectoV National Hackathon)</li>
      </ul>
      <p><i>In simple words: like a hospital front desk that sends a cold to the nurse and a heart problem to the specialist, so nobody waits and nobody overpays.</i></p>
      <p>
        <code>Python</code> <code>FastAPI</code> <code>kNN routing</code> <code>Semantic cache</code> <code>Docker</code>
      </p>
      <a href="https://github.com/punar4/neuroroute/tree/v2"><img src="https://img.shields.io/badge/GITHUB-171717?style=for-the-badge&logo=github&logoColor=white" alt="NeuroRoute GitHub" /></a>
      <a href="https://neuroroute4.onrender.com"><img src="https://img.shields.io/badge/LIVE_DEMO-3B82F6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="NeuroRoute live demo" /></a>
      <a href="https://youtu.be/tJ1UqWVmnC8"><img src="https://img.shields.io/badge/VIDEO-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="NeuroRoute video" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🗣️ <a href="https://github.com/punar4/med-voice">MedVoice</a></h3>
      <sub><b>Kannada voice assistant for elders' prescriptions</b></sub>
      <p>An elder presses one button, asks about their tablets in spoken Kannada, and hears the answer from their own confirmed prescription. Emergencies are checked first (one-tap 108), and no answer is AI-written.</p>
      <ul>
        <li><b>66% → 97%</b> on 38 real voice clips, then <b>12/12</b> on unseen clips with every emergency caught</li>
        <li><b>140 tests</b>; built solo for the Gnani.ai Great Indian AI Internship Challenge</li>
      </ul>
      <p><i>In simple words: like a grandchild who knows every tablet in the box and answers the same question patiently, every time.</i></p>
      <p>
        <code>FastAPI</code> <code>React</code> <code>TypeScript</code> <code>Gnani Prisma + Timbre</code> <code>Postgres</code>
      </p>
      <a href="https://github.com/punar4/med-voice"><img src="https://img.shields.io/badge/GITHUB-171717?style=for-the-badge&logo=github&logoColor=white" alt="MedVoice GitHub" /></a>
      <a href="https://med-voice-afia.onrender.com/elder/FJ8uBWhh2cVQ5CTUUyPK2Q"><img src="https://img.shields.io/badge/LIVE_DEMO-3B82F6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="MedVoice live demo" /></a>
      <a href="https://youtu.be/eC4Pf11Z2jo"><img src="https://img.shields.io/badge/VIDEO-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="MedVoice video" /></a>
    </td>
    <td width="50%" valign="top">
      <h3>🧾 <a href="https://github.com/punar4/filesignal">FileSignal</a></h3>
      <sub><b>File Ready + Portal Watch · for SME finance teams</b></sub>
      <p>Pre-filing GST and TDS checks for SME finance teams, built the day after a finance-automation founder described the problem at Bengaluru Tech Summit.</p>
      <ul>
        <li><b>File Ready (part of FileSignal):</b> matches a Tally/Zoho purchase register with GSTR-2B and checks TDS under section 393 of the new Income-tax Act; on a sample month it finds <b>₹51,660</b> of ITC on hold and <b>₹29,160</b> of missed TDS; 15 tests</li>
        <li><b>Portal Watch (part of FileSignal):</b> alerts the team when the GST, income tax or TRACES portal is back up, with quiet hours for nightly maintenance; no AI model, nothing stored; 12 tests</li>
      </ul>
      <p><i>In simple words: File Ready is like a proofreader who checks your tax papers before you hand them in. Portal Watch is like a friend who texts you the moment the government office reopens.</i></p>
      <p>
        <code>Node.js</code> <code>Express</code> <code>Docker</code> <code>GST / TDS</code>
      </p>
      <a href="https://github.com/punar4/filesignal"><img src="https://img.shields.io/badge/FILE_READY-171717?style=for-the-badge&logo=github&logoColor=white" alt="File Ready GitHub" /></a>
      <a href="https://github.com/punar4/filesignal-watch"><img src="https://img.shields.io/badge/PORTAL_WATCH-171717?style=for-the-badge&logo=github&logoColor=white" alt="Portal Watch GitHub" /></a>
      <a href="https://filesignal.onrender.com"><img src="https://img.shields.io/badge/LIVE_DEMO-3B82F6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="File Ready live demo" /></a>
      <a href="https://filesignal-watch.onrender.com"><img src="https://img.shields.io/badge/WATCH_DEMO-3B82F6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portal Watch live demo" /></a>
    </td>
  </tr>
</table>

<br />

## 🧰 stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,cpp,java,c,ts,fastapi,nodejs,express,react,postgres,docker&perline=12&theme=dark" alt="Languages and frameworks" />
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=git,github,githubactions,vscode&perline=12&theme=dark" alt="Tools" />
</p>

<p align="center">
  <sub><b>AI:</b> NVIDIA Nemotron · MCP · evaluation sets and held-out testing · safety checks · semantic caching</sub>
</p>

<br />

## 🏆 highlights

- 🚀 **4 projects live** with public demos; **391 tests** across them (AR3 143, NeuroRoute 81, MedVoice 140, File Ready 15, Portal Watch 12)
- 🧪 AR3 tested on a **286-case held-out set** built from real public gateway error codes, alongside its 150-case design set
- 🛡️ Security passes on AR3 (kill switch, signed decisions, rate limits) and NeuroRoute (signed sessions, spend caps, CI security scans)
- 🏗️ Projects built for the Nebius × NVIDIA Global AI Hackathon, PayPal AI Hackathon, SNH'26 and the Gnani.ai Great Indian AI Internship Challenge
- 🤝 Built FileSignal the day after a finance-automation founder described the problem at Bengaluru Tech Summit, and demoed it to him in person

<br />

## 🔭 now

- AR3: a rule fix for the 3 unsafe held-out cases, then held-out run 2
- NeuroRoute: rerunning the benchmark on a larger set, and adding Isoquant as a provider
- MedVoice: reminder calls at dose time, and testing with more voices

<br />

## 📊 GitHub activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=punar4&layout=compact&theme=dark&hide_border=true&bg_color=0A0A0A&title_color=D4D4D4&text_color=FFFFFF&langs_count=6" alt="Top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=punar4&theme=dark&hide_border=true&background=0A0A0A" alt="GitHub streak" />
</p>

<br />

<p align="center">
  <b>Open to SDE and AI engineering roles.</b>
</p>

<p align="center">
  <a href="mailto:punarnava4@gmail.com"><img src="https://img.shields.io/badge/SAY_HI-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email me" /></a>
</p>
