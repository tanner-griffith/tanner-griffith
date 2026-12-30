# Tanner Griffith

Building dependable AI systems that solve real operational problems.  
[tannergriffith.me](https://tannergriffith.me)

## What I've built

**[Phono StoryForge](https://github.com/tanner-griffith/phono-storyforge)** (public, Apache 2.0) is a reading tutor for early, struggling, and dyslexic readers. I have kids with dyslexia, so this is something I actually need. It picks the next sound a kid is ready for, writes a book using only sounds they know, listens to them read it, and uses what they missed to choose the next one. The model writes the story. Plain Python checks every word, and a book that fails doesn't reach the kid. In a simulated study of 30 readers over 40 sessions, the adaptive version read about 5 more words correctly per minute than a fixed sequence. On one measure, sounds fully mastered, it did no better. Built on Google's Agent Development Kit. [Write-up](https://tannergriffith.me/projects/storyforge/)

**Agent Foundation** (private) is the set of rules, checks, and versioned releases I use to work with Claude Code, Codex, and Gemini. I test the rules like I'd test code. One of them, "make the smallest change," turned out to make agents leave work half done, so I replaced it. On two small synthetic tasks, agents succeeded in 14 of 14 runs with the current rules and 3 of 12 without them. I wrote those tasks myself, so I'm measuring it on real projects next. [Write-up](https://tannergriffith.me/projects/reuse-first/)

**CSM Copilot** (private, because it runs on customer data) helps me plan my week as a customer success manager, prepare for calls, and keep track of what I've promised people. Plain code works out what's due and what changed, and a model only drafts. Each draft is checked against the source data, and if the wording changes after that, it has to be checked again. Nothing sends without me. About 950 automated tests run without touching customer data. [Write-up](https://tannergriffith.me/projects/csm-copilot/)

**Personal Finance OS** (private) is the Django app my family uses to keep up with our spending. It connects to our banks through Plaid, signs us in with passkeys, and encrypts the bank tokens. I wrote the security and privacy policies Plaid asked for before approving it for live accounts. [Write-up](https://tannergriffith.me/projects/personal-finance-os/)

**[christourlifeanglican.com](https://christourlifeanglican.com)** is my parish's website. I built it with Next.js and Sanity so our staff can update it without calling me. I also built a Typst pipeline that typesets our bulletins into print-ready booklets.

**[tannergriffith.me](https://tannergriffith.me)** is my own site, a scroll through Van Gogh's paintings built with Vite, Three.js, and GSAP.

## How I work

- **The model proposes and plain code checks.** If a check fails, the work stops.
- **I report the result I got.** My first StoryForge study was too easy to win, so I rebuilt it with simulated readers the tutor wasn't designed for. The gain got smaller, and that's the number I use.
- **I decide what gets sent, published, or paid for.** Agents don't.

## Stack

**Languages & Frameworks**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Typst](https://img.shields.io/badge/Typst-239DAD?style=flat-square&logo=typst&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)

**AI & Agents**
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-412991?style=flat-square&logo=openai&logoColor=white)
![Google ADK](https://img.shields.io/badge/Google_ADK-4285F4?style=flat-square&logo=google&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square)

**Data & Infra**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Plaid](https://img.shields.io/badge/Plaid-000000?style=flat-square&logo=plaid&logoColor=white)
![Sanity](https://img.shields.io/badge/Sanity-F03E2F?style=flat-square&logo=sanity&logoColor=white)

## Background

Nearly twenty years in revenue and the relationships behind it. I managed a merchant-processing portfolio at a bank, spent twelve years starting and leading organizations, and I'm now in enterprise SaaS customer success. Building with Claude Code is what finally closed the gap between "I know what this account needs" and actually having the tool in front of me to do it.

📍 Raleigh-Durham, NC · [LinkedIn](https://www.linkedin.com/in/tanner-griffith-85455b23/) · tanner.griffith@gmail.com
