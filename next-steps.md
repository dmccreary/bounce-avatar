# Next Steps: Animated, Speaking Mascots for the Intelligent Textbooks

Bounce shows that a hand-traced vector mascot can talk convincingly in a browser.
This note covers what it would take to give every mascot at
[dmccreary.github.io/book-mascots](https://dmccreary.github.io/book-mascots/)
a voice and animation in the textbooks. It looks at four questions:

1. Does it help students learn, and where could it hurt?
2. How do we test whether it works?
3. How do we keep deployment cost at zero?
4. How do we make 30-second promo videos with the mascots?

It ends with a short list of concrete asks for the avatar code.

## 1. Pedagogy: Pros and Cons

### Pros

- **Persona effect.** Students tend to rate lessons with a friendly agent as more
  engaging, and they stay with them longer. This matters most for younger learners
  and for self-paced reading.
- **Narration beside a visual helps.** Having the mascot narrate a diagram or
  MicroSim, instead of adding more text, is one of Mayer's best-supported findings
  (the modality principle).
- **Accessibility.** Audio helps struggling readers, students with dyslexia and
  English learners. A conversational voice also helps a little (the
  personalization principle).
- **Pointing at things.** A gesture or glance toward the key idea can direct
  attention.

### Cons

- **The face itself adds little.** Mayer's image principle finds that showing the
  agent's image adds almost nothing to learning. The gains come from the voice and
  the conversational style.
- **Distraction.** Idle bouncing, glancing around and the springy dots compete
  with the content for attention. In Bounce, the idle animation is the riskiest
  part.
- **Redundancy.** Reading aloud exactly the text already on the page can hurt
  learning for fluent readers. It is fine when the learner chooses to play it.
- **Novelty fades,** and college or adult readers may find a bouncing mascot
  childish. The books cover a wide range of ages.
- **Accessibility duties:**
    - captions for every clip;
    - a way to pause any animation that runs longer than 5 seconds (WCAG 2.2.2);
    - respecting the "reduce motion" setting (`prefers-reduced-motion`);
    - never playing automatically.
- **Upkeep.** Every edit to the text means its audio has to be generated again.

### Recommendation

Use the mascot only where the books already have mascot callouts: the chapter
welcome, tips, warnings and encouragement. Make each clip click-to-play, show
captions, and add a mute/off switch the browser remembers. Keep the mascot still
when it is not talking.

## 2. Testing Whether It Works

- **Three randomized groups,** not two: static mascot, voice only, and animated
  plus voice. The voice-only group shows whether the animation adds anything
  beyond the voice. Assign each reader once, from an anonymous ID stored in the
  browser.
- **What to measure:**
    - **Learning:** chapter quiz scores, plus a delayed retention quiz.
    - **Engagement:** time on page, scroll depth, chapter completion, MicroSim
      interactions and return visits.
    - **Mascot use:** play rate, replays, mutes and clips abandoned partway
      through. A high mute rate is a strong warning sign.
    - **Opinion:** one or two Likert questions.
- **Tools that cost nothing:** GA4 custom events, or xAPI statements sent to
  LRS-Lite. Record no personal information, because many readers are minors.
- **Sample size:** a small effect (d = 0.2) needs about 400 learners per group to
  detect reliably (80% power). A medium-small effect (d = 0.3) needs about 175.
  Pilot one book with a lot of traffic, and decide the metrics before looking at
  the results.
- **Watch real students:** 5–8 think-aloud sessions with them, plus teacher
  feedback. This catches "it's annoying" weeks before the numbers would.

## 3. Keeping Deployment at Zero Cost

- **Generate the audio once, at build time, never live.**
    - Run an open-source text-to-speech model locally, such as Kokoro or Piper,
      or Chatterbox to clone the voice from `voice.wav`.
    - Take phoneme timings from the model if it provides them. If not, run a
      forced aligner such as Montreal Forced Aligner on the audio and text.
    - Save one small audio file per clip (about 60–90 KB for 30 s in Opus) and
      one JSON timing file.
- **Host everything on GitHub Pages:** the player, the audio and the timing files.
  No server, no paid API, nothing called at run time.
- **Don't rely on the browser's built-in speech** (`speechSynthesis`). It is free,
  but voices differ on every device, and it reports only when each word starts,
  not each sound. Bounce keeps its mouth at rest without phoneme times, so it
  would not move.
- **Only regenerate clips whose text changed.** Name each audio file after a hash
  of its text, so a build skips clips that are already current.

## 4. 30-Second Promo Videos

- **Render frame by frame** with headless Chromium, add a synthesized music bed,
  and combine with ffmpeg. Produce two formats: portrait 1080×1920 (YouTube Shorts,
  Reels) and landscape 1920×1080 (YouTube, LinkedIn).
- **Script of about 75 words:**
    - 0–3 s: a hook;
    - 3–10 s: the problem the book solves;
    - 10–22 s: MicroSim clips with the mascot narrating;
    - 22–30 s: the book's URL.
- **Captions come almost free:** the word timings already drive the mouth, so
  they can also drive word-by-word burned-in captions. Most people watch muted.
- **Duck the music** under the voice whenever the mascot speaks.

## Asks for the Avatar Code

1. **A plain-web-page host.** A small script that loads a clip's audio and timing
   JSON and posts them to `frame.html`, so the avatar works on a static MkDocs page
   without a Babel3 daemon.
2. **One player, many rigs.** Separate the shared player code from each mascot's
   drawing set (traced shapes, 9 mouth shapes, blink and poses), so one player
   serves every mascot and fixes land once.
3. **A deterministic render mode.** A way to set the clock to time *t* and draw
   that frame, with a seeded random generator for blinks and glances. This allows
   smooth frame-by-frame video rendering and repeatable output.
4. **Accessibility switches.** Respect `prefers-reduced-motion`, offer a still
   (no idle motion) mode, and expose pause/mute to the host page.
5. **A licence grant for the books and promos.** The traced artwork is a
   derivative released under CC BY-NC-SA 4.0. A short written grant letting the
   textbooks and their promo videos (including on platforms that may show ads)
   use the traces would remove any doubt about the "non-commercial" term.

## Suggested Order

1. Build the plain-web-page host (ask 1) and add Bounce to one chapter of one book
   as click-to-play callouts.
2. Run the three-group test on that book for a term.
3. If the results hold up, split out the rigs (ask 2) and trace the next mascots.
4. Add the render mode (ask 3) and produce the first 30-second promo.
