---
title: "CVperJob — a CV rewritten for each job offer"
summary: "My own product: paste your CV and a job offer, and get a CV rewritten for that offer, a cover letter and a match report, as PDF or DOCX."
role: "Founder and sole developer"
period: "Nov 2026 – present"
named: true
liveUrl: "https://cvperjob.com"
order: 2
stack: ["Next.js", "TypeScript", "Tailwind CSS", "shadcn/ui", "Supabase", "PostgreSQL", "Claude API", "Playwright"]
facts:
  - value: "8"
    label: "document templates, each downloadable as PDF and DOCX"
    source: "https://cvperjob.com/en/pricing"
  - value: "7"
    label: "languages the documents can be written in"
    source: "https://cvperjob.com/en/pricing"
  - value: "3,900+"
    label: "automated tests, from unit tests to full browser journeys"
    source: "repo:cvperjob"
  - value: "370+"
    label: "commits, all written by me"
    source: "repo:cvperjob"
image: "../../../assets/work/cvperjob.png"
imageAlt: "CVperJob homepage with a tailored CV and its match report"
---

## The product

CVperJob turns a CV and one job offer into three documents written for that offer: a tailored CV, a cover letter and a match report. The report scores the fit out of 100 and lists what the offer asks for, what the CV covers and what is missing. The visitor edits the documents on the page and downloads them as PDF or DOCX. The first application is free; after that there are three monthly plans. The site is in English and French.

## My role

It's my own product. I wrote the product and design specs, built the whole stack and run it on my own server. All of its commits are mine.

## What I built

- **An AI that never invents.** Documents are rewritten only from the person's own CV. Names, dates, numbers and other facts in the result are checked against the original, gaps are reported instead of filled, and a list shows what changed and why.
- **Any CV, any offer.** The CV can be pasted or uploaded as PDF or DOCX, and the offer pasted as text or as a link.
- **Eight templates.** Classic, Modern, Elegant, Executive, Sidebar, Timeline, Compact and Creative, with free template switches on a finished application and documents in seven languages.
- **Passwordless sign-in.** A magic link, Google or LinkedIn, behind an anti-robot check.
- **Monthly plans.** Three plans by the number of applications a month, paid through Whop, with a ledger that counts every application.
- **Self-hosted.** The Next.js app and a self-hosted Supabase (PostgreSQL with row-level security, private storage for CV files) run on my own VPS, under a strict content security policy.

## Hard problems

- **Honest output from a language model.** A model asked to "improve" a CV tends to add skills the person doesn't have. Parsing and tailoring are separate steps, and the fact check and the change list make every edit traceable.
- **One document, two formats.** Each of the eight templates renders the same content as a PDF and as an editable Word file, so what the visitor edits is what they download.
