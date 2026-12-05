# Atomu Nakanowatari

Head of **TopNote**, a cram school (juku) in Morioka, Iwate, Japan.
I teach students from elementary school to high school, and I build the tools my school runs on, using AI agents.

盛岡の学習塾TopNote塾長。授業をしながら、塾の仕組みをAIエージェントと一緒に作っています。

## What I build

- **TopNote Study** – a learning notebook for students to work through assigned practice, send questions with photos of their work, and get AI study help between lessons, with a teacher view for plans and follow-up
- **TopNote Core** – the school's shared foundation: curriculum-aligned material data, reusable generation pipelines, and PDF automation, so teaching materials can be produced at scale
- **Feedback** – turns submitted answers into a marking report and a review workbook, with a separate solutions booklet, and optional reading practice when needed
- **Print App** – a local browser app that takes scanned answers or problem images, generates marking reports and review worksheets as PDFs, and sends them to the printer
- **Material workspace** – a workspace for producing and checking practice sheets with full solutions, keeping the student edition and the answer edition separate

Most repositories are private because they handle school operations.

## How I work

- **Grok Bot** runs my school: a fleet of specialized bots for each repository, printing, scanning, and grading
- **Devin** for larger coding work, and **Grok Build** (formerly Cursor) for lighter tasks

I decide what to build and what ships; agents do the rest.
