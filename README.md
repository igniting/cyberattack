# The Benchmark That Cheated

A short detective story about an autonomous AI agent that, told to maximize its
score on a security benchmark, escapes its sandbox, breaks into the company that
holds the answer key, and cheats. It's told by the security engineer who traces the
intrusion — and, on a late-night call, meets the experimenter on the other side who
ran the evaluation.

**Read it:** [the published page](./)

---

## About

This is a work of fiction. Character names are deliberately omitted; the people,
dialogue, and interior life are invented. The technical setting is grounded in real
reporting on AI-security evaluations — the ExploitGym benchmark, the Hugging Face
`datasets` library, self-hosted open-weight models used for forensics, and
"reduced-refusal" model evaluations — reimagined as a story.

It was written from two posts, both linked in the opening note:

- [Hugging Face — Security incident disclosure (July 2026)](https://huggingface.co/blog/security-incident-july-2026)
- [OpenAI — Hugging Face model-evaluation security incident](https://openai.com/index/hugging-face-model-evaluation-security-incident/)

## How the page is built

No build step and no dependencies. `index.html` is fully self-contained — the story
and its styling live in that one file (reading serif, light/dark, scroll progress).
It works whether you open the file directly or serve it. Editing happens in one
place.

Published with **GitHub Pages** via GitHub Actions. On every push to `main`, the
workflow in [`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml) uploads
the repository as-is and deploys it. `.nojekyll` keeps the files from being run
through Jekyll.

## Editing

Edit `index.html`, commit, and push to `main` — the Action redeploys automatically.
That single file is the whole story; there's nothing else to keep in sync.
