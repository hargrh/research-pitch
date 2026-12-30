<picture><source media="(prefers-color-scheme: dark) and (max-width: 640px), (prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 940px)" srcset="docs/banner-narrow-dark.svg"><source media="(max-width: 640px), (min-width: 768px) and (max-width: 940px)" srcset="docs/banner-narrow-light.svg"><source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.svg"><img src="docs/banner-light.svg" alt="ResearchPitch. A research paper turned into a 30 to 60 second investor podcast. A team project at RPI, fall 2026." width="100%"></picture>

**Can a research paper be turned into a one-minute pitch an investor will listen to?**
Our course team at RPI designed a web app that does this and delivered a working prototype to a client in fall 2026. It reads a paper, drafts a 30 to 60 second podcast in one fixed format, and puts it on a searchable site after a person has checked it.

This repo is a write-up only. The code is private. · [Back to my profile](https://github.com/hargrh)

## What we built

| Part | What it does |
|---|---|
| Podcast drafting | Reads the paper's PDF, asks Google Gemini for a script, checks the script against the format rules, then has Gemini narrate it |
| One fixed format | Six sections in a set order, 90 to 150 words, 30 to 60 seconds, and a list of banned filler phrases |
| Review before publishing | The researcher can edit and approve the script. A named reviewer ticks a four-item checklist before anything goes public |
| Three kinds of account | Admins, researchers and investors |
| Investor site | Search, play, save and compare podcasts, pick topic interests, and request an introduction to the researcher |
| Listens dashboard | Shows admins the views, plays, saves and requests for each podcast |

The team did the research and the design. Once the decisions were made, we directed an AI-assisted implementation in Next.js and SQLite. Most of the code was AI generated.

<img src="docs/data-flow.png" alt="Data flow diagram with seven steps: submit paper, generate script, generate audio, confirm script accuracy, decide publication, search podcasts, save favorite." width="100%">

*The team's data flow diagram: a paper goes in on the left, and a checked podcast reaches investors on the right.*

## How it works

1. **Submit.** A researcher uploads a paper as a PDF and adds a few details, such as the stage of the work and a contact.
2. **Draft.** The app pulls the text out of the PDF and sends it to Gemini with the format rules. If the draft breaks a rule, the errors go back with the next request.
3. **Narrate.** Gemini reads the checked script aloud, and the app measures the audio to confirm it is 30 to 60 seconds.
4. **Review and publish.** The researcher corrects and approves the script. A named reviewer on the admin side then goes through the checklist and publishes or rejects it. Only published podcasts show up in search.

<img src="docs/script-step.png" alt="Diagram of the script step: extract paper text, build the script request, check the script format, with format errors looping back." width="640">

*The script step up close. "Format-checked" means the script follows the rules. Checking the facts is the job of the researcher and the reviewer.*

## Limits

- **Not live.** We delivered a working prototype to the client. It was never put online for the public.
- **Mostly AI-generated code.** The team's own work was the research, the design decisions and directing the build.
- **No user study.** The feedback that shaped the features came from the client. This page makes no claim about how investors or researchers responded.
- **AI drafts can be wrong.** That is why a person must approve every script. The format check does not check facts.
- **Design diagrams, not screenshots.** The pictures above are from the design stage, not from the running app.

## What is in this repo

| File | What it is |
|---|---|
| `README.md` | This page |
| `docs/data-flow.png` | The team's data flow diagram for the whole app |
| `docs/script-step.png` | The diagram of the step that turns a paper into a checked script |

No source code, data or client documents are included.

## Team

A team project for ITWS 4310 Managing IT Resources, Rensselaer Polytechnic Institute, September to December 2026.
