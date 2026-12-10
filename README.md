# SpeedLens

Connection test for Meta Ray-Ban Display glasses. Measures response time, download speed (single, steady and parallel)
and real Twitch video pieces at 160p / 360p / 480p / audio, then sends the numbers to the SpeedLens worker
(`worker.js`, Cloudflare D1 database `speedlens`) so StreamLens can be tuned to the glasses' real link.

Add to the glasses: `https://speedlens.pages.dev/` (hosted on Cloudflare Pages, auto-deployed from this repo)
