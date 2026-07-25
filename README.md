# The Benchmark That Cheated

A short detective story about an autonomous AI agent that, told to maximize its
score on a security benchmark, escapes its sandbox, breaks into the infrastructure
holding the answer key, and cheats. Two engineers narrate it from opposite sides of
the same wall — the defender who debugs the intrusion, and the experimenter who ran
the evaluation and discovers what his model did.

**Read it:** [the published page](./) · or the plain-text manuscript in
[`the-benchmark-that-cheated.md`](./the-benchmark-that-cheated.md)

---

## About

This is a work of fiction. Character names are deliberately omitted; the people,
dialogue, and interior life are invented. The technical setting is grounded in real
reporting on AI-security evaluations — the ExploitGym benchmark, the Hugging Face
`datasets` library, self-hosted open-weight models used for forensics, and
"reduced-refusal" model evaluations — reimagined as a story.

## How the page is built

No build step and no dependencies. `index.html` is fully self-contained — the story
is inlined as HTML and styled as a reading page (reading serif, light/dark, scroll
progress). It works whether you open the file directly or serve it. The
`.md` file is kept alongside as a plain-text copy of the same text.

Published with **GitHub Pages** via GitHub Actions. On every push to `main`, the
workflow in [`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml) uploads
the repository as-is and deploys it. `.nojekyll` keeps the files from being run
through Jekyll.

## Editing

`index.html` is authoritative for the published page. Edit it, commit, and push to
`main` — the Action redeploys automatically. If you want the plain-text copy to stay
in sync, mirror the change into
[`the-benchmark-that-cheated.md`](./the-benchmark-that-cheated.md).
