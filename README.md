# hermes-job-drop

Post a job link in Discord, tag your [Hermes](https://github.com/NousResearch/hermes-agent) bot,
and get a submitted application back: a resume and cover letter built only from your own
verified profile, the form filled in your own signed-in Chrome, and the result written to a
local ledger. If the form asks something only you can answer, the bot stops and asks you.

## At a glance

![Architecture](docs/architecture.svg)

**What it is.** A Python kit + Hermes skill: a job link posted in Discord with the bot mentioned becomes a resume and cover letter built only from your verified profile, a form filled in your own Chrome and submitted, and a ledger row recording SUBMITTED or PARKED.

**Who it's for.** People who already run Hermes with its Discord gateway and Chrome, and want to apply with their own profile, templates and model choices. Not a hosted service.

**How to run it.**

```bash
git clone https://github.com/mwaxman1/hermes-job-drop.git
cd hermes-job-drop && bash install.sh
python3 -m pip install --user pyyaml
python3 ~/.hermes/skills/hermes-job-drop/scripts/ingest_profile.py ~/path/to/your-resumes   # then review the draft once
python3 ~/.hermes/skills/hermes-job-drop/scripts/config.py --doctor                          # after filling the six model slots
python3 -m pip install pytest pyyaml pypdf && python3 -m pytest tests -q                      # the checks
```

Then post a job link in Discord and mention the bot; it replies in a thread with SUBMITTED, PARKED, DUPLICATE or FAILED. Details: [Run it](#run-it), [INSTALL.md](INSTALL.md).

**Deliberately not built.**
- A standalone CDP browser driver (`scripts/chrome_cdp.py`) — planned; form driving uses the Hermes Chrome tools.
- A new bot, token or hosted service — the kit reuses Hermes' Discord gateway and runs on your machine.
- Hand-written per-ATS selectors — the browser model reads each form from a screenshot and the DOM.
- Bundled personal data or a default model — `examples/` are synthetic; every one of the six model slots is yours to fill.
- A "may I submit?" approval prompt — submit is the default (`SKILL.md` rule 2); the run only stops to park.

### Verified locally — 2026-12-06
- CI (`.github/workflows`) declares Python 3.12 and `pip install pytest pyyaml pypdf`.
- Locally, in a fresh venv: `python -m pytest -q` → `78 passed in 18.19s`. No test changes were needed.

## Problem

Applying for jobs is the same 40 minutes repeated: read the posting, re-order the resume, write
a letter, retype your history into a form that ignores the resume you just uploaded. AI tools
make the writing faster and the trust problem worse. Generic "AI apply" bots invent experience,
guess at EEO and work-authorization questions, and send things the applicant never saw. For the
person whose name is on the application, one fabricated claim costs more than the time saved.

## What it does

- Pulls the posting from a URL (title, company, description, which ATS, where the form really is).
- Builds a tailored resume as a PDF. The job description only **selects and orders** bullets
  from your verified profile; it never rewrites one.
- Writes a cover letter and runs it through hard gates (length, paragraph count, no leaked tool
  or model names) before it can be used.
- Drives the application form in your own Chrome and submits it.
- Records every attempt in a SQLite ledger: **SUBMITTED** (what went where, with which documents)
  or **PARKED** (the one question it needs you to answer).

## How it works

- **One source of truth for claims.** `~/.hermes/jobdrop/profile.yaml` holds everything the
  kit may say about you. `scripts/ingest_profile.py` drafts it from the folder where your
  resumes already live (PDF, DOCX, ODT, HTML, MD, TXT), lists what it could not find, and you
  review it once.
- **Parking is a correct outcome.** `scripts/field_matching.py` maps a form label to a profile
  value; an empty match means "not grounded". A required field with no grounded answer parks
  the application and asks in Discord. Nothing in the engine produces a value the profile
  doesn't contain.
- **Six model slots, no default model.** Vision, tooling, browser, python, resume and cover
  letter each name their own model and provider in `config.yaml`. `scripts/llm.py` is the only
  place a model gets called, over any OpenAI-compatible endpoint. A missing slot is a hard error,
  and `config.py --doctor` checks key presence and reachability without printing secrets.
- **The model reads the form; Python does the mechanics.** The browser model perceives each
  form from a screenshot plus DOM. Python handles uploads, ledger writes and files. There are no
  hand-written per-ATS selectors to rot.
- **Deterministic documents.** `build_resume.py` fills an HTML template and renders the PDF with
  headless Chrome (throwaway profile, hard timeout), falling back to WeasyPrint.
  `build_cover_letter.py` gets content from its slot as JSON for the template's tokens, then
  enforces 250 to 400 words and 3 to 5 paragraphs.
- **The ledger wins.** `scripts/ledger.py` dedupes by job URL and is the only record of what
  happened. If a log line and the ledger disagree, the ledger is right.
- **Privacy enforced in CI.** Your profile, documents and ledger live in `~/.hermes/jobdrop/`,
  never in the repo. `scripts/audit_no_personal_data.py` scans every tracked file on each push
  and fails the build on a personal-data pattern; `install.py --audit-user-data` checks that
  your data directory isn't inside any git repo.

The procedure the agent follows is in [`hermes-job-drop/SKILL.md`](hermes-job-drop/SKILL.md),
with references for ATS form shapes, answer grounding, captchas, cover-letter gates and
submission recording. The full design is in [`specs/SPEC-master.md`](specs/SPEC-master.md).

## Stack

Python 3.9+ (stdlib plus PyYAML; pypdf for tests), SQLite, headless Chrome for PDFs, Hermes
Agent skills and its Discord gateway, any OpenAI-compatible model provider. GitHub Actions runs
the privacy audit, 78 pytest tests, and an installer smoke test in a throwaway `$HOME`.

## Run it

Requirements: Hermes with its Discord gateway set up (the kit adds no new bot or token), Google
Chrome or Chromium, Python 3.9+ with PyYAML, and API keys for the providers you pick.

```bash
git clone https://github.com/mwaxman1/hermes-job-drop.git
cd hermes-job-drop && bash install.sh

# draft your profile from your existing resumes, then review it once
python3 -m pip install --user pyyaml
python3 ~/.hermes/skills/hermes-job-drop/scripts/ingest_profile.py ~/path/to/your-resumes

# pick one model + provider per slot (see examples/example_config.yaml), export the keys, then:
python3 ~/.hermes/skills/hermes-job-drop/scripts/config.py --doctor
```

Then post a job link in Discord and tag the bot. Model picking and troubleshooting:
[INSTALL.md](INSTALL.md).

Run the checks yourself:

```bash
python3 -m pip install pytest pyyaml pypdf
python3 scripts/audit_no_personal_data.py
python3 -m pytest tests -q
```

## Status

The skill doctrine and the engine are built and tested: profile ingestion, per-slot model
config, JD extraction, the tailored resume, the gated cover letter, and the ledger. Form
driving uses the Hermes Chrome tools. A standalone CDP fallback driver (`scripts/chrome_cdp.py`)
is planned and not built yet.

This kit is a clean-room generalization of a private, single-user job-search system. The
techniques carried over; none of the original data did.

## License

MIT. See [LICENSE](LICENSE).
