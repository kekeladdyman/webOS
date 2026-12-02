# Handoff notes — paste this into a new session

Everything from the previous long session, so a new session can pick up without re-asking.

---

## 1. About the user and how they like to work

- Makes short edits and animated shorts for TikTok-style posting. Sends reference edits and expects the result to match their *vibe*, not just their surface features.
- Very sensitive to anything that looks **cheap**: fake chrome/metal 3D text, glitch effects, ghost/echo copies, pop-art dot backgrounds, stock sparkle or chime sounds, generic filters.
- Wants things **creative, not literal** (don't just illustrate the lyrics word for word).
- Wants sound effects that **fit the song**: bass on a transition, things built from the song itself. Not random SFX.
- Prefers **one strong version** over many numbered rounds (asked for 20 rounds once, then said not to do that again).
- Gives short, informal messages with typos. Read for intent.
- Wants to be able to use lots of agents in parallel when the task is big ("use all 15 agents").
- Asked for notes in Obsidian. That isn't possible from a cloud session unless they share the vault folder through Remote Control in the Claude desktop app.
- Has a free Higgsfield account with 0 credits. AI video generation is not an option unless they top up.

---

## 2. Project A — Dead Mount Death Play anime edit (DONE, awaiting feedback)

**Goal:** a TikTok-style anime edit of *Dead Mount Death Play*, built from episode files in the user's Google Drive folder "anime clips", modelled on their reference edits (JPOXI, VRENS, MARATHON, TOJI, KATON, MASSACRE styles).

**Song:** "SYNTHETIC" (TikTok sound, 123 BPM, C# minor, ~41 s, ends 40.55 s). Uninterrupted. Dialogue from the show is placed over it, MARATHON-style:
- Misaki: "Can you say your own name?"
- Polka: "The body that I'm in right now, its name is Polka Shinoyama."
- Lisa, after the song ends: "Whoever you are… not Polka Shinoyama… at least not on the inside."

**Correct lyrics** (re-checked with a large Whisper model; earlier on-screen words were wrong):
- Verse: "Face to face with old face… still wrestle with all these feelings, I'm asking… with tears… it's these demons, I'm asking — what?"
- Drop: "What?" ad-libs.
- Outro: "…straight in the mirror… I don't even recognize myself / I feel like I disappeared / I put on a mask… I got a mouth full of —"
- Do NOT use UNMASKED, ARMAGEDDON or NOTHING as lyrics. Those were mishearings.

**History:**
- v1–v20: a round-by-round experiment, which the user said not to repeat.
- v21: composited re-edit (manga panels, cut-out characters, new fonts, key-matched sound). The user **liked the first 10 seconds**: the manga-page intro where panels build, the character breaks out of his panel, then the logo, the skull with ゴゴゴ, FACE behind the skull, and the FACE TO FACE split screen.
- v22: carried that style through the whole edit. The user said it had cheap effects.
- **v23 (latest, delivered):** removed the fake metal text, echo copies, coloured dot fields, glitches, shatter, strips and dot dissolve. Now black-and-white manga pages with a camera that whips between panels, real motion blur, white comic caption boxes (Comic Neue Bold Italic), a flat heavy italic (Anton) for the few big words, and only 13 song-derived sound events. **No feedback received on v23 yet.**

**What the user liked:** the concept of the first cut; some creative fonts; the v21 opening 10 seconds.

**What the user disliked:**
- Fonts in almost every version, and where they were placed.
- Whole-scene raw clips.
- SFX that didn't fit.
- Cheap effects (v22).
- Not matching the references' vibe.

**Code:** committed to `kekeladdyman/webOS`, branch `claude/death-mount-anime-edit-6hvkqf`, folder `anime-edit/`.
- `render9.py` / `tl9.py` / `audio9.py` = v23.
- `fxcomp.py` = manga/ink/cut-out toolkit.
- `fxtype.py` = type treatments.
- `NOTES.md` and `NOTES_working.md` = full technical log.
- `SESSION_NOTES.md` = what was wanted and liked.

The source episodes, caches and rendered videos lived only in the old session's temporary folder and are gone. A new session must re-download the episodes from Drive ("anime clips" folder) to re-render.

---

## 3. Project B — "noise.mp4" 3D short polish (IN PROGRESS, nothing delivered yet)

**User's request (verbatim spirit):** "Improve this, polish it, add details like smoke to the engine, better and proper lighting, more scenic, timing to the note switch and beat — not always, but depending on the scene. Fine-tune this to the maximum as if it went through all the stages of a movie production. Use as much as possible to get this done."

**The file:** `noise.mp4` — 48.17 s, 1920x1080, 30 fps, 1445 frames, H.264 + AAC stereo 48 kHz, -12.2 LUFS. It's a finished render: there is no 3D project file. I searched Drive, Higgsfield 3D projects and the repo and found nothing. **The new session needs the user to re-upload noise.mp4** (the old upload folder won't carry over).

**What the short shows** (approximate shot timing):

| Time | What happens |
|---|---|
| 0–4.9 s | **Storm exterior A.** Passenger jet at night in heavy rain: landing-light cones, cabin window strip, red/green nav lights, blue palette. Cuts near 1.07, 2.13, 2.7, 4.07 s. |
| 4.9–5.25 s | Black. |
| 5.25–10.6 s | **Cabin window.** A real person's face, photo-mapped, smiles through the round window. Slow push-ins to an eye close-up; near-black at ~10.3 s. |
| 10.6–16.2 s | **Warm hotel corridor walk** (POV): sconces, a wet-floor sign, warm amber. |
| 16.2–17.9 s | **Blackout.** Then red eyes appear. |
| 17.9–22.1 s | **Red corridor.** A cat-eared creature with glowing red eyes; rush down the corridor toward a red lift door; white flash at 22.1–22.2 s. |
| 22.2–25.3 s | **Storm exterior B.** A red lift door flies out of the sky and hits the jet; the jet dives, lit red underneath. |
| 25.3–28.3 s | **Face in the rain**, lit red; eyes close; black 28.27–28.97 s. |
| 29.0–33.5 s | **Heaven:** clouds, god-rays, a silhouette with glowing eyes and a halo. |
| 33.5–36.8 s | A giant hand's finger pushes the jet back up; a bald god figure with a halo in the clouds, arm reaching. |
| 36.8–39.2 s | Three angel faces with wings and halos, feathers. |
| 39.2–41.8 s | God reaching; pull back to a gold-framed painting of the scene on a green wall. |
| 41.8–44.5 s | Three faces laughing in the jet's windows, then one close-up. |
| 44.5–48.1 s | Fast montage to the beat; last warm close-up of the face. |

Faces are photos of real people: describe them neutrally and don't guess identities.

**The soundtrack** is a song whose lyrics the picture illustrates. Separated with Demucs, transcribed with Whisper large-v3:
- 0–10.3 s: low drone, no vocal. Near-silences at ~5.0–5.25 s and ~10.3–10.5 s.
- 10.5–33.3 s: sung verse with accompaniment only (no bass, no drums).
- 33.3–44.5 s: bass-heavy section.
- 44.5–48.1 s: drums plus stuttered vocal.
- Tempo detected ~172 BPM (beat ~0.35 s). Not yet verified; it may be half or double that.

Lyrics with start times (s):
- 11.06 "Tough luck, yeah, you're running out of time"
- 13.68 "All the walls closing in from every side"
- 17.02 "On a red-eye, straight to the back"
- 19.14 "If you wanna live, gotta cut the ties"
- 22.90 "Oh, you're not afraid to die"
- 24.82 "All I see is red when I close my eyes"
- 28.78 "As I look up to the sky"
- 30.46 "God showed up at the perfect time"
- 36.74 "Angels all around me, Semper Fi, yeah!"
- 41.72 "See the look on their face 'cause they thought we died"
- 45.42 "Yeah!"
- 46.08 "But we still alive"

**Quality observations from frame review:**
- Rain streaks are flat and uniform.
- Engines have no smoke, heat haze or exhaust.
- Landing-light cones are flat, with no volumetric depth or rain catching the light.
- Night sky backgrounds are empty, with no cloud layers or lightning.
- Blacks are crushed in places.
- Banding in dark blue gradients, and soft, mushy detail.
- Face textures stretch at the edges.
- The corridor is flat-lit.
- Heaven clouds look like plastic.
- The painting shot is fine.
- Cuts are not yet checked against the beat.

**Planned approach** (no 3D source exists, so this is 2.5D compositing on the rendered frames):
1. **Breakdown:** a frame-accurate shot list for all ~70 shots, plus a music map (beat grid, sung-note onsets, accents).
2. **Toolkit:**
   - Linear-light pipeline.
   - Depth maps per frame (Depth-Anything-V2-Small works well on this footage: jet, faces, hand and clouds separate cleanly; ~1.9 s/frame on CPU).
   - Object mattes (SAM2 video tracking works but is slow: ~5 s/frame at 960x540 on CPU, and point prompts on the jet leaked into the sky; needs box prompts or depth-gated masks).
   - Procedural noise, smoke, volumetric light, rain, clouds, lightning, grade, grain.
3. **Per-shot VFX:**
   - Engine smoke / heat haze / contrails tracked to the engine positions.
   - Volumetric landing-light cones with rain catching light.
   - Layered storm clouds plus lightning that motivates lighting changes.
   - Better corridor practical-light glow and dust.
   - Red-light volumetrics and haze for the creature.
   - Impact sparks and debris for the lift door.
   - Fire and smoke trailing the falling jet.
   - Real god-rays and soft volumetric heaven clouds.
   - Lens effects (bloom, halation, subtle anamorphic flare), grain, a consistent grade per sequence.
4. **Re-timing:** shift cuts to note changes and beats where it suits the scene; hold longer on slow sections; keep the song uninterrupted.
5. **Sound:**
   - Master the song.
   - Add design that fits it: storm, engine roar, corridor tone, impact, heaven air, built to sit in the song's key and rhythm, no stock sparkles.
   - Mix to -14 LUFS.
6. **Delivery:** 1080p master; review panels before sending; send an early before/after of two hero shots (opening storm shot and the burning dive) to confirm direction.

**Status when the session ended:**
- Only steps 1–2 had started.
- A depth pass had done 146 / 1445 frames.
- A shared library had been written (`lib/nz/core.py`: colour pipeline, frame reader; `lib/nz/fields.py`: procedural noise), plus small analysis files.
- 15 analyst agents (12 shot sequences + 3 music mappers) were launched in parallel, but **all hit the 5-hour usage limit before finishing**, so there is no completed shot list or music map.
- All of it lived in the session's temporary folder and will not carry over. **Nothing for Project B has been committed or delivered.**

**Engine position reference** (opening shot, frame 15, 1920x1080 coordinates):
- Under-wing engine nacelle centre ~(1360, 690); exhaust end faces right, around x≈1440.
- Landing-light sources at ~(1200, 690) and ~(1010, 760).
- Red beacon ~(1125, 388); green nav light ~(225, 405).
- Jet nose left; flying right-to-left.

**To restart Project B in a new session:**
1. Re-upload `noise.mp4`.
2. Extract frames and audio; separate stems (Demucs htdemucs); transcribe (faster-whisper large-v3, pass numpy audio arrays).
3. Run the shot/music breakdown with parallel agents (12 sequences above + beat/note/accent mappers). Give each one a tight scope to stay inside usage limits.
4. Build the toolkit, prototype the two hero shots, send a before/after, then do all sequences, sound, assembly, QC.

---

## 4. Technical notes that save time

- **Python env:** OpenCV, numpy, scipy, librosa, soundfile, pyloudnorm, demucs, faster-whisper, rembg (isnet-anime), torch CPU, transformers.
  - torchvision must be the `+cpu` build that matches torch, or transformers image models fail with "operator torchvision::nms does not exist". Fix: `pip install --force-reinstall --no-deps "torchvision==<ver>+cpu" --index-url https://download.pytorch.org/whl/cpu`.
- **SAM2 video (transformers `Sam2VideoModel` / `Sam2VideoProcessor`):** add all objects in ONE `add_inputs_to_inference_session` call, then `propagate_in_video_iterator`. Separate calls per object raise "maskmem_features … cannot be empty".
- **Fonts:** GitHub raw downloads are blocked by the proxy. Fetch Google Fonts via the CSS API (`fonts.googleapis.com/css2?family=…` → `fonts.gstatic.com` URL).
- **Mixkit SFX** downloads work via `assets.mixkit.co/active_storage/sfx/<id>/<id>.wav`, but the user dislikes library SFX. Prefer sounds made from the song.
- **Memory:** 4 render workers at 1080p hit the 15 GB limit. Use `maxtasksperchild` and render in 1-second chunks that can be re-rendered individually.
- **Disk:** about 17 GB free after clean-up. Episode files and caches are large.
- **Loudness target:** -14 LUFS integrated, -1 dBFS true peak. Always check for black frames before delivering.
- **Git:** develop on branch `claude/death-mount-anime-edit-6hvkqf` (or whatever branch the new session is told to use); never open a PR unless asked.
