# Bounce

Bounce is a talking avatar: a cartoon ball with arms, sneakers and a headband, drawn as vectors and animated live in the browser while he speaks. He is the mascot Dan McCreary drew for his free online textbooks, traced shape by shape into a face that moves with its voice.

- His mouth takes one of nine drawn shapes for each sound, timed from the speech's phoneme times.
- He blinks, glances around, and bounces as in his reference clip, with a landing sound.
- A few gestures fire on words: a hand to his chin on "hmm", both arms up on "whoa"; he pushes the blue dots beside him when idle.

Nothing here is a video. One short reference clip was generated once and used only to trace from; everything you see is drawn live.

## Files

| File | What it is |
|---|---|
| `frame.html` | The whole avatar: one self-contained page (vector shapes, motion, triggers). |
| `manifest.json` | Name, version, features, credit, licence, and a sha256 for every file. |
| `player.js` | A host for ordinary web pages: plays a clip and makes him talk (Apache-2.0). |
| `tools/make-clip.py` | Makes a clip (audio + phoneme timeline) offline with the Kokoro voice. |
| `demo/` | A static page showing the player, with a sample clip. |
| `voice.wav` | A 9 s sample of his voice, for voice cloning (e.g. Chatterbox Turbo). |
| `assets/*.wav` | His sound effects: landings and the springy dots. |
| `LICENSE-ART` | CC BY-NC-SA 4.0, for the artwork. |
| `LICENSE-CODE` | Apache-2.0, for the code. |

## Using him

`frame.html` speaks the `b3plugin/0` message protocol used by Babel3 avatar slots: the host page loads it in a sandboxed iframe and posts the speech timeline (words and phoneme times) to it. To install in a Babel3 daemon, copy this folder to `~/.b3/plugins/avatars/bounce/` and pick "Bounce" in the avatar menu.

To use him elsewhere, load `frame.html` in an iframe and post it the same messages; the protocol is read from the top of the file.

### On an ordinary web page

`player.js` is that host for a plain static page (a MkDocs book, GitHub Pages), with no server and no daemon. Copy `frame.html`, `player.js` and `assets/` together, then:

```html
<script src="player.js" defer></script>
<div class="bounce-player" data-clip="clips/welcome.json"></div>
```

It shows Bounce with **Play** and **Mute** buttons and the words as captions, the spoken word highlighted. Nothing plays, and no sound effect sounds, until the reader presses Play. `demo/index.html` is a working example; serve the repo folder (for example `python3 -m http.server`) and open `/demo/`.

A clip is an audio file plus a JSON timeline (format `bounce-clip/1`: words with phoneme times, in ms from the start of the audio). Make one offline, for free, with the open-source Kokoro voice:

```bash
conda activate tts   # python 3.11 with: pip install "numpy<2" "torch==2.2.2" kokoro soundfile
python tools/make-clip.py "Hi! I'm Bounce." demo/clips/hello
```

That writes `demo/clips/hello.mp3` and `demo/clips/hello.json`. `ffmpeg` must be on the PATH.

## Credit and licence

Two licences, for two kinds of content:

- **The artwork** (the character's drawing as traced into the vector shapes, the mouth shapes and poses, the voice sample and the sound effects) is a derivative of Dan McCreary's drawing ([github.com/dmccreary/book-mascots](https://github.com/dmccreary/book-mascots), CC BY-NC-SA 4.0) and is shared under the same licence, **CC BY-NC-SA 4.0** (`LICENSE-ART`): non-commercial use, with credit, and derivatives under the same licence.
- **The code** (the player, timing, motion and protocol logic in `frame.html`) is **Apache-2.0** (`LICENSE-CODE`), free for any use including commercial. It is not covered by the artwork's non-commercial terms.

Character and drawing: **Dan McCreary**.
