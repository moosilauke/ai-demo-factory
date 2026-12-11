# The AI demo factory

A playbook for making a polished, narrated product demo video with Claude Code. Download it, hand it to Claude Code, and it becomes your production team.

I'm Kevin Cole, Head of Product Marketing at [Dreeze](https://www.dreeze.com). I made our 3:33 launch demo this way, with no video editor. It took hours of my own time, spread over a few days, and six review versions. A good demo video has always taken me weeks. This file is everything I'd tell you before you start, including what went wrong.

## How to use this file

1. Make an empty folder and save this file in it as `PLAYBOOK.md`.
2. Open Claude Code in that folder.
3. Paste this:

   > Read PLAYBOOK.md. You're my production team for a product demo video. Start by asking me for everything in "What you bring" that I haven't given you yet. Don't build anything until we've agreed on the script.

Sections marked **For Claude Code** are instructions to it. You can skim those. Everything else is for you.

You need to be comfortable in Claude Code: approving commands, dropping files into folders, running a script when asked. You don't need to know React, video editing or audio engineering.

## What you'll end up with

- A finished MP4 with narration, music, an animated cursor, zooms, highlights and callouts, already mixed and mastered. No editing left for you.
- A caption file (SRT) for YouTube and LinkedIn.
- An editable project, so the next round of changes takes minutes, not a rebuild.
- Every version in one review stack, so reviewers can compare v1 against v6.

## What you bring

| What | Why | Notes |
|---|---|---|
| A rough take | It's the raw material for the script. | Record yourself walking through the product, talking as you go. Rambling is fine. Mine was 17 minutes of rambling. If you already have a script, bring that instead. |
| Context | So the script says what you'd say, not what an AI guesses. | Your messaging or positioning doc, who the video is for, approved product terms, claims you can make, words to avoid, the call to action, a target length. |
| A demo environment | Everything on screen must be fake data. | You log in once yourself. Claude Code never sees a password. |
| Brand assets | Title cards, end card, colors on highlights. | Logo files (SVG if you have them), brand colors, fonts. |
| A voice | The narration. | An [ElevenLabs](https://elevenlabs.io) account. A paid plan covers commercial use. Pick a voice you like. |
| Music | Energy under the narration. | Generate a track (ElevenLabs Music, Suno) or license one. Instrumental, and calm enough not to distract. |
| Reviewers | People who'll catch what you miss. | A [Frame.io](https://frame.io) account (or any review tool) and 2 to 5 people whose notes you trust. |
| Your judgment | Four sign-offs. | Script, a 15-second style test, the rough cut, the final. |

## The stack, and why

| Job | Tool | Why this one |
|---|---|---|
| Runs everything | **Claude Code** | Writes the script and the code, drives the other tools, reads review comments and makes the fixes. |
| Screen capture | **[Playwright](https://playwright.dev)** | Drives a real browser through your demo and takes high-resolution screenshots. When the UI changes, you re-run the script instead of re-recording. |
| Narration | **ElevenLabs** | Natural voices. Use the app, the API or its MCP server. |
| Word timing | **[faster-whisper](https://github.com/SYSTRAN/faster-whisper)** | Free, runs locally, gives a timestamp for every word. Every click and highlight is timed to these. |
| Video | **[Remotion](https://www.remotion.dev)** | Builds the video in React code: camera moves, cursor, highlights, transitions. Change a line, re-render. |
| Mix and master | **ffmpeg** | Ducks the music under the voice and sets the final loudness. |
| Review | **Frame.io** with its MCP server | Claude Code uploads each version into one version stack and reads your reviewers' timestamped comments directly. |

### Remotion's license

Remotion is free for individuals and companies of up to three people. Anyone bigger needs a company license. At the time of writing, a "Creators" seat is $25 a month. Check [remotion.dev/license](https://www.remotion.dev/license) for current terms, and buy it before you publish, not after.

### Alternatives to Remotion

- **[Revideo](https://github.com/redotvideo/revideo)** (MIT). The closest open-source option: TypeScript, code-driven, renders without an editor. It draws on a canvas instead of HTML, so the overlay code differs. Pick it if you're starting fresh and want open source.
- **[Motion Canvas](https://motioncanvas.io)** (MIT). Lovely for animated explainers. Rendering is built around its editor.
- **[Editly](https://github.com/mifi/editly)** (MIT). A JSON list of clips with transitions. Fine for slideshows, too limited for cursors and camera moves.
- **[MoviePy](https://zulko.github.io/moviepy/)** (MIT). Python. It can do all of this, but every overlay is hand-built and rendering is slow.

## The pipeline

| Step | You | Claude Code |
|---|---|---|
| 1. Rough take | Record the walkthrough. Drop in the video. | Transcribes it, then turns it into beats: what's on screen, what's said. |
| 2. Script | Edit until it sounds like you. Approve it. | Writes the narration from your context. Runs it past critic agents first (see below). |
| 3. Narration | Generate one audio file per beat in ElevenLabs, or let Claude Code do it through the API or MCP. | Measures each file and times every word. |
| 4. Capture | Log in to the demo once when asked. | Drives the product with Playwright and screenshots every screen. Flags anything that doesn't match the script. |
| 5. Style test | Approve the look of a 10 to 15 second clip. | Renders one short scene with the full treatment before building the rest. |
| 6. Rough cut | Watch it. Listen to it. | Assembles the whole video, mixes music, masters the audio. |
| 7. Review | You and your reviewers comment in Frame.io. | Uploads each version to the same stack, reads the comments, makes the fixes, uploads the next version. |
| 8. Final | Sign off. | Final render, captions, any extra cuts (4K, vertical). |

### Critic agents and the agent debate

This is the trick I'd tell every marketer about. AI-generated work gets much better when other agents attack it before you see it.

- **On the script:** two critic agents, one playing a skeptical buyer and one a voiceover coach, each review the draft, then argue it out. You get a better draft and a list of what changed and why.
- **On a big round of notes:** five or six agents, each with a persona (production, script, product, project manager, your boss, a buyer), each propose changes, argue over each other's proposals over a few rounds, and agree on one plan. You approve the plan before anything gets built. When my team left a dozen notes on v3, this turned them into a plan that fixed every note without new problems.

The debate costs a lot of tokens. Save it for high-stakes rounds. For small notes, just make the fixes.

## For Claude Code: rules

1. **Demo data only.** Point everything at the demo environment. If anything on screen looks like real customer data, stop and flag it.
2. **Never touch credentials.** The human logs in. Save the browser session with Playwright's storage state and keep that file, and any `.env`, out of version control.
3. **Stop at the checkpoints.** Script, style test, rough cut, final. Don't build the full video before the style test is approved.
4. **Never show or say what the product can't do.** It's fine to fake data. It's never fine to fake a feature. If the app and the script disagree, list the mismatch for the human instead of quietly rewriting either one.
5. **Messaging comes from the human's docs.** Use their product terms. Don't invent numbers, capabilities or customer claims.
6. **Taste over flash.** Full screen by default. No spinning transitions or constant zooming.
7. **You can't watch or hear the video.** Check it as frames: make a contact sheet (a grid of frames, one every 2 seconds) after every render. For anything audible (music level, pronunciation, a sentence that rises like a question), ask the human to listen.
8. **Explain choices in plain English.** Keep the human out of technical decisions unless they change how the video looks or what it costs.

## For Claude Code: the technical recipe

### Capture

- **Take screenshots, not screen video.** A 1920 x 1080 viewport at `deviceScaleFactor: 3` gives stills sharp enough to zoom into. The camera moves happen later in Remotion, over the stills.
- **Record where things are.** For each screenshot, save the bounding boxes of every element you'll click, zoom to or highlight, in screenshot pixels, as JSON next to the image. Overlays and the cursor are placed from these boxes.
- **Fake data in the page, not in post.** Before a screenshot, edit the visible text in the DOM: fill empty cells with realistic values, rename a placeholder, set a plausible timestamp. Re-runnable and pixel-perfect.
- **Hide the real cursor** (move it to a corner) and draw your own later.
- **Many apps scroll an inner panel, not the window.** `window.scrollTo` does nothing. Find the scrolled ancestors and reset their `scrollTop`.
- **App state can live in `sessionStorage`.** A flow you start in one browser session may be invisible in the next. Start and follow a multi-step flow (for example, a job that runs for a while) in the same session.
- **Not every clickable thing is a button.** When role locators fail, fall back to text locators.
- **Write non-ASCII characters in scripts as `\u` escapes.** A shell re-saved one of our scripts with the wrong encoding, turned an em dash into garbage, and a data-fill step silently stopped matching. Nobody noticed until a reviewer asked where the labels went.
- **Show long processes as a time-lapse.** Screenshot every few seconds while the process runs, play the frames back quickly, and label it "Time-lapse" so nobody thinks it's real time.

### Narration

- **One audio file per beat** (`beat-00.mp3`, `beat-01.mp3`, ...). Short files are easy to regenerate and re-time.
- **Regenerate single lines** rather than whole reads. A statement that rises at the end like a question, or a mispronounced name, is one line.
- **Pauses:** ElevenLabs' `<break time="1.0s" />` tag doesn't work on Eleven v3 or v4, tops out at 3 seconds, and too many breaks make the audio unstable. The reliable way is to leave pauses out of the text and splice silence in with ffmpeg.
- **Spell acronyms the way you want them read.** "P.I.I." reads as letters, "PII" may not. Check product names too.
- **When the human re-records everything, splice only the beats that changed.** Keep the approved reads. A full re-read changes the pacing of scenes that were already signed off.
- **Level-match every beat** to about -16 LUFS at 48 kHz before timing.

### Timing

- Run faster-whisper with word timestamps on each beat. Save one file of cues: for each beat, its duration and every word with start and end times.
- Look things up by phrase, for example "the time 'Expand everything' starts in beat 2", and time every click, highlight and cut to its word. Never hard-code seconds.
- Keep the script, the audio and the cues in one place, so a changed line can't leave a scene out of sync.
- Short clips transcribe badly. If Whisper struggles with a single short beat, transcribe the full read and cut the timings out of it.

### The video

- **1920 x 1080 at 60 fps**, one scene per beat, half-second crossfades, a short lead-in before each narration starts.
- **Camera:** animate the visible rectangle over the still. Clamp each keyframe to the image first, then interpolate between them with a sine ease. Clamping after interpolating makes the camera jerk at the edges. Stay at full screen by default; zoom in (1.4x or more) only to make something readable, then come back.
- **Cursor:** an eased path between targets, a click ripple, and visible only in short windows around each action. A cursor drifting around between actions is distracting.
- **Highlights:** a ring around one element, a spotlight that dims everything else, a callout card that echoes the narration (use a few, they aren't captions), and small tags like "Time-lapse". Highlight a thing once; reviewers notice when the same element is ringed twice in ten seconds.
- **Spotlights built with SVG masks need unique ids** (React's `useId`). During a crossfade both scenes are on screen, and a shared id makes the incoming scene dim around the outgoing scene's hole. It shows as a one-frame flash in the wrong place.
- **Don't mount stills before they're needed or after they're covered.** Long sequences, like a 50-frame time-lapse, stay fast to render.
- **Render a style test first:** 10 to 15 seconds with the full treatment. It's where the human decides on the look, and it's cheap to change.

### Music and mastering

- **Duck the music under the voice** with ffmpeg's `sidechaincompress`, keyed by the narration. Our numbers: music bed at about -22 LUFS before ducking, compressor `threshold=0.03:ratio=3.5:attack=40:release=600`. That sits the music about 14 dB under the voice while it speaks and about 7 dB under in the pauses. Fade the music out over the last 4 seconds.
- **Master in two passes** with ffmpeg's `loudnorm` (measure, then apply with `linear=true`).
- **Pick the loudness for where it plays.** YouTube normalizes to -14 LUFS. Most other places a demo plays (your website, LinkedIn, a sales call, the review tool) don't normalize, and a dense narration-plus-music mix at -14 felt loud. We shipped at **-16 LUFS, true peak -1.5 dBTP**.
- **Keep the raw render** from before the music mix. Changing the music level is then a one-minute re-mix instead of a full re-render.

```sh
# Mix: music ducked under the voice (VO is input 0, music input 1)
ffmpeg -i raw.mp4 -i music.mp3 -filter_complex \
  "[1:a]volume=GAINdB,afade=t=out:st=FADE_START:d=4[m];[0:a]asplit=2[v][key]; \
   [m][key]sidechaincompress=threshold=0.03:ratio=3.5:attack=40:release=600[bed]; \
   [v][bed]amix=inputs=2:normalize=0[mix]" -map "[mix]" mix.wav
# Then loudnorm=I=-16:TP=-1.5:LRA=11 in two passes, copying the video stream.
```

### Review

- **Upload every version into one version stack** in Frame.io. With the MCP server, upload the file, then move it into the stack, so it becomes the newest version. Reviewers can then flip between versions.
- **Read the comments with their timecodes,** map each one to its beat and cue, and turn them into a change list. Ask the human about any comment you don't understand rather than guessing.
- **Expect four to six versions.** Early rounds are about story. Late rounds are a few small fixes.

### Captions

- Build the SRT from the same word timings, about one line per phrase. Keep a small map of fixes for names and casing (product names, acronyms), since the transcript won't get them right.

## What I learned

- **Script first, pixels later.** Every hour spent on the script saved several on the video.
- **Stills plus a camera beat screen recording.** Sharper, smoother, and when the UI changed mid-project we re-ran the capture script in minutes.
- **You have to listen.** Claude Code checked every frame, but it can't hear. Music level, a sentence that sounded like a question and a mispronounced acronym all needed my ears.
- **Most review notes asked for less.** Fewer highlights, less time on a table and more on the interesting view, one color instead of a gradient, staying on one screen instead of cutting away mid-sentence. When a note says "this isn't working", the fix is usually removing something.
- **Fake data, real features.** Faking numbers made the demo look lived-in. It never showed something the product couldn't do, and reviewers who know the product would have caught it immediately.
- **The agent debate earned its cost once.** For the biggest round of notes it produced a plan everyone signed off on. For small notes it would have been overkill.
- **Budget for the boring parts:** an ElevenLabs plan, a Frame.io plan, the Remotion license if your company is over three people, and a music license if you don't generate your own.
