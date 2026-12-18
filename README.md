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
| `voice.wav` | A 9 s sample of his voice, for voice cloning (e.g. Chatterbox Turbo). |
| `assets/*.wav` | His sound effects: landings and the springy dots. |
| `LICENSE` | Creative Commons Attribution-NonCommercial-ShareAlike 4.0. |

## Using him

`frame.html` speaks the `b3plugin/0` message protocol used by Babel3 avatar slots: the host page loads it in a sandboxed iframe and posts the speech timeline (words and phoneme times) to it. To install in a Babel3 daemon, copy this folder to `~/.b3/plugins/avatars/bounce/` and pick "Bounce" in the avatar menu.

To use him elsewhere, load `frame.html` in an iframe and post it the same messages; the protocol is read from the top of the file.

## Credit and licence

Character and drawing: **Dan McCreary**, [github.com/dmccreary/book-mascots](https://github.com/dmccreary/book-mascots), CC BY-NC-SA 4.0.

This avatar is a derivative of that drawing and is shared under the same licence, **CC BY-NC-SA 4.0** (see `LICENSE`): you may use, change and share it for non-commercial purposes, with credit, and anything you make from it must carry the same licence.
