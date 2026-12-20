# Polyglot

A personal study app for Spanish, French and Hebrew, built around saving sentences from daily life.

It started as a Claude artifact and is moving to a standalone web app (installable on a phone as a PWA), one step at a time.

## Roadmap

1. **App screens (this step).** The full interface. Data is saved in this browser only. Features that need Claude, voice or the mic stay hidden until later steps.
2. **Hosting.** Deploy to Vercel from this repository.
3. **Accounts and saved data.** Supabase sign-in and database, plus a one-time import of the data saved in the Claude version.
4. **Claude features.** A small server function that calls the Claude API: sentence checks, topic examples, level tests and marking, song notes.
5. **Voice and mic.** Browser speech synthesis and speech recognition.
6. **Music.** Embedded Spotify players for the song of the day.

## Run locally

Any static file server works, for example `python3 -m http.server` in this folder, then open http://localhost:8000.
