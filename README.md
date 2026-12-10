# Krishnan Kamatchi: Resume & Job Search Kit

**Senior Software Engineer** · TypeScript · Rust · AI/LLM systems · Edge/CDN · AWS
Chennai, India · open to **Chennai or remote** roles

[Portfolio](https://krishnankamatchi.dev/) · [GitHub](https://github.com/KrishnanKamatchi) · [LinkedIn](https://linkedin.com/in/krishnankamatchi) · [dev.to](https://dev.to/krishnankamatchi)

---

## What's in this repo

| Path | Purpose |
|---|---|
| [`Krishnan_Kamatchi_Resume_ATS.tex`](Krishnan_Kamatchi_Resume_ATS.tex) | ATS-friendly LaTeX source of my resume |
| [`docs/`](docs/README.md) | Job search plan: target companies, interview prep, negotiation, tracker |

## Job search docs

**Goal:** a Senior / SDE-2 role at a product company, ₹25 LPA+ fixed, in Chennai or remote.

| # | Doc | What it covers |
|---|---|---|
| 01 | [Job targets](docs/01-job-targets.md) | Chennai and remote companies, reported pay, where to search |
| 02 | [8-week preparation plan](docs/02-preparation-plan.md) | Weekly schedule, daily routine, mistake log |
| 03 | [DSA guide](docs/03-dsa.md) | Patterns, must-do problems, TypeScript pitfalls, heap template |
| 04 | [System design](docs/04-system-design.md) | Framework, numbers to remember, designs drawn from my own production work |
| 05 | [Behavioral stories (STAR)](docs/05-behavioral-stories.md) | 8 ready stories, a question map, 90-second intro |
| 06 | [AI / LLM interviews](docs/06-ai-llm-interview.md) | RAG, agents, evals, guardrails, cost and latency |
| 07 | [Frontend & full-stack](docs/07-frontend-fullstack.md) | JS/TS, React/Next.js, Node, Postgres, Redis, AWS, Rust, OWASP |
| 08 | [Company playbooks](docs/08-company-playbooks.md) | Interview loops and pitch angles per company |
| 09 | [Resume variants & applications](docs/09-resume-and-applications.md) | Three resume variants, channels, referral and email templates |
| 10 | [Salary negotiation](docs/10-salary-negotiation.md) | Anchors, scripts, offer comparison |
| 11 | [Application tracker](docs/11-application-tracker.md) | Pipeline, interview log, weekly summary |

## Build the resume PDF

```bash
# Needs TeX Live with the tgheros, titlesec, enumitem, and microtype packages
pdflatex Krishnan_Kamatchi_Resume_ATS.tex
```

The output is `Krishnan_Kamatchi_Resume_ATS.pdf`. The source uses `glyphtounicode` so ATS parsers can extract the text cleanly.

## Repository policy

This is a personal repository. It is public for reading only.

- External pull requests and edits are not accepted.
- `main` is protected: no force-pushes or deletions, and changes go through pull requests.
- Please don't reuse the personal contact details in this repo.
