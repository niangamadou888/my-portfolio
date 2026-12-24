---
title: "SunuVideo — video ads from one product photo"
summary: "Built for a client: sellers upload one product photo and get a 15-second vertical video ad with a voice-over, music and subtitles."
role: "Sole developer (for a client)"
period: "Nov 2026 – present"
named: true
liveUrl: "https://sunuvideo.com"
order: 3
stack: ["Python", "FastAPI", "Next.js", "TypeScript", "PostgreSQL", "FFmpeg", "Docker", "Claude API"]
facts:
  - value: "15 s"
    label: "vertical 9:16 ads with a voice-over, music and burned-in subtitles"
    source: "https://sunuvideo.com"
  - value: "~10 min"
    label: "from one product photo to a video ready to post"
    source: "https://sunuvideo.com"
  - value: "900+"
    label: "automated tests across the API, the worker and the web app"
    source: "repo:sunuvideo"
  - value: "115"
    label: "commits, all written by me"
    source: "repo:sunuvideo"
image: "../../../assets/work/sunuvideo.png"
imageAlt: "SunuVideo homepage with a product photo turned into a four-shot video script"
---

## The product

SunuVideo is a video ad studio for small sellers in Senegal and West Africa who sell on WhatsApp, TikTok, Instagram and Facebook. A seller uploads one photo of a product and adds its name, price and call to action. About ten minutes later they download a 15-second vertical ad with a French voice-over, music and burned-in subtitles. The app is in French and made for mid-range Android phones on mobile data.

## My role

I built it end to end for a client, from the generation pipeline to the production server. All 115 commits are mine.

## What I built

- **A generation pipeline.** Claude writes a four-shot storyboard and the voice-over script. Each shot is generated as video from the seller's photo through Magnific, the voice-over is spoken by an ElevenLabs voice, and FFmpeg cuts everything together with music and subtitles.
- **A job queue the seller can follow.** A Python worker takes jobs from a PostgreSQL queue, and the seller watches each step (script, video, voice-over, editing) until the MP4 is ready.
- **Accounts with guard rails.** Open sign-up with email and password, rate limits on sign-in and sign-up, and daily caps per account. The first video is free, with a watermark.
- **Credits and payments.** Credit packs paid through PayTech, with an admin area that shows payments and balances.
- **Production.** Docker Compose on a VPS behind nginx, with S3-compatible storage for the photos and videos.

## Hard problems

- **Keeping the product recognizable.** Each shot is generated with the seller's photo as its reference, so the product stays recognizable from the studio shot to the market scene.
- **Honest promises on a costly pipeline.** Every ad spends real generation credits, so the app has daily caps, shows the progress of each job and promises about ten minutes, never a few seconds. Wolof voice-over stays "coming soon" until native speakers have approved it.
