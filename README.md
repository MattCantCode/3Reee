# 3Reee
3Reee — A 3Rs (Reduce, Reuse, Recycle) social web app created for university group project
A lightweight, single-file social web app built around the 3Rs (**Reduce, Reuse, Recycle**) so students can share daily eco-wins, build sustainable habits, and track community impact together.

## Features
- **Social Feed & Daily Eco-Wins:** Share text or photo posts and short stories, cheer with double-tap reactions, comment, bookmark, report posts, and filter by category or campus.
- **3R Tips Hub:** 12 interactive sustainability habits, a Daily Spotlight tip, weekly waste-saved tracking (kg/week), mastery levels (Seedling to 3R Champion), and a Malaysian 3-bin sorting guide (Blue, Brown, Orange).
- **Live Leaderboard:** Real-time Firestore rankings (+20 pts per post, +10 pts per completed tip), a top-3 podium, campus tabs, and a live Reduce vs. Reuse vs. Recycle post scoreboard bar.
- **Smart Image Compression:** Automatic client-side compression (15 MB max upload → ≤ 500 KB WebP/JPEG), EXIF stripping, magic-byte validation, Eco Saver/Standard/HD presets, and hold-to-compare preview.
- **Safety & Moderation:** Verified `@student.mmu.edu.my` / `@mmu.edu.my` Firebase Auth access, on-demand client-side NSFW image screening (TensorFlow.js + NSFWJS), 10-photo per-user limit, anti-spam link filtering, persistent rate limiting, and server-verified Firestore admin rules.
- **Profile & UI:** Customizable display name, bio, campus, avatar accent color, and **3R Focus** (sets your default post category), with live username syncing, light/dark mode, and a responsive liquid-glass layout.

## Tech Stack
- Single-file **HTML5**, **Tailwind CSS** (CDN), and vanilla **JavaScript** 
- **Firebase Authentication** & **Cloud Firestore**
- Deployed on **Vercel**
