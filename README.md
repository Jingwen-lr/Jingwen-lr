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

## Can I see the code?

Both products belong to my employer, so their code is private. To show how I write code, I rebuild individual pieces from scratch as small public projects. They use public data and contain nothing from work.

| What the product does | Where to see it working | Code you can read |
|---|---|---|
| Lets ChatGPT and Claude search a library, only after the owner signs in and approves it | Thinker's ChatGPT and Claude plugin | [library-mcp](https://github.com/Jingwen-lr/library-mcp) |
| Finds the right passage for a question, and measures how often it gets it right | Every Thinker answer shows its source | [library-mcp](https://github.com/Jingwen-lr/library-mcp) (the `evals` folder) |
| Several AI agents hold one conversation, and an AI moderator decides who speaks next | [Debate](https://thinker.aristai.io/debate) and [Panel](https://thinker.aristai.io/panel) | Private |
| An assistant that takes actions for you: searches, reads, drafts documents | The assistant inside [Thinker](https://thinker.aristai.io) | Private |
| Remembers each student's progress, and teachers approve what the AI does before it goes live | [AI eTextbook](https://ebook.aristai.io) (course login) | Private |
| A voice tutor you can talk to out loud | [AI eTextbook](https://ebook.aristai.io) (course login) | Private |

I am happy to walk through any of the private parts in an interview.

## Public project

**[library-mcp](https://github.com/Jingwen-lr/library-mcp)**: lets an AI assistant like Claude or ChatGPT search your documents, but only after you sign in and choose what it may see. It also tests its own search on 60 questions: it finds the right passage 77% of the time, against 60% for plain keyword search.

## Contact

[LinkedIn](https://linkedin.com/in/jingwen-hu-46100b321)
