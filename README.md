# Jingwen Hu

I build AI products that students and professors use every day. Two are live:

### 1. [Thinker](https://thinker.aristai.io): talk to an AI version of a professor or a famous thinker

Open to everyone, no sign-up. I built it alone, from the first line of code.

- **Try it:** [watch AI thinkers debate each other](https://thinker.aristai.io/debate) or [ask a panel of them your own question](https://thinker.aristai.io/panel).
- A professor uploads papers, lectures and recordings, and Thinker turns them into an AI teaching assistant that answers in their voice and shows which source each answer came from.
- It also works inside ChatGPT and Claude as a plugin.

### 2. [AI eTextbook](https://ebook.aristai.io): a textbook with a tutor inside

Used in university courses, so it needs a course login. I led the engineering.

- Students ask the book questions by text or by voice, in English, Spanish or Chinese.
- It remembers what each student has and hasn't understood, and suggests what to review next.
- Chapters include AI-generated videos and 3D practice labs.

## Code

Both products belong to my employer, so their code is private. My public projects are pieces I rebuilt from scratch on public data, with nothing from work in them.

**[library-mcp](https://github.com/Jingwen-lr/library-mcp)**: lets an AI assistant like Claude or ChatGPT search your documents, but only after you sign in and choose what it may see. This is how Thinker's ChatGPT and Claude plugin works. It also tests its own search on 60 questions: it finds the right passage 77% of the time, against 60% for plain keyword search.

**[global-talent-jobs](https://github.com/Jingwen-lr/global-talent-jobs)** (in progress): an open database of job postings for international job seekers. Every hour it reads postings straight from companies' own career pages, cleans them up, and makes them searchable through a free API. Written in Go, runs on Kubernetes.

**[harness-ants-team](https://github.com/Jingwen-lr/harness-ants-team)**: the setup I use to build software with AI agents. One agent pins down the requirement, one writes the code, one reviews it, and one tests the result like a first-time user.

## Contact

[LinkedIn](https://linkedin.com/in/jingwen-hu-46100b321)
