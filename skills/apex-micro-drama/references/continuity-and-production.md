# Apex Continuity, Performance and AI Film Production

Apply to image/video generation, scene continuation, blocking, editing, and audio. Use existing tools only; do not assert work happened unless observed.

## 1. Evidentiary hierarchy

1. **Current script and explicit user edits** set intended changes and reveal restrictions.
2. **Approved character identity images/sheets** define stable identity: face, proportion, age impression, persistent hair.
3. **Latest accepted observed footage/stills/storyboard** defines mutable state and actual scene context: wardrobe, makeup, temporary wetness/damage, props, hand occupancy, marks and emotional state, weather/lighting, stage geography.
4. **Approved baseline lookbook** fills gaps only where accepted state says nothing.

For mutable scene continuity, apply **scripted change > accepted observed state > lookbook default**. A frame grab is not a replacement for an approved identity reference. Generation prompts record intentions; only actual reviewed outputs confirm what happened.

## 2. Set bible for continuing spaces

Per room or location, create only when needed:
- Unique location ID, reference links/file paths, approved master wide.
- Fixed anchors: doors, windows, desk/table edges, seating, stairs, corridors, fixtures, significant props and lights.
- Room geometry and world coordinates sufficient to keep left/right, front/back and travel direction stable.
- Named performer marks, facing, camera axis, previous eyelines, planned movements.
- Consistent environmental state (day/night, practical light, rain, damage, crowd, sound).
- Allowed alternate camera positions; mark any purposeful axis cross.

Do not use "same location" as the only geography instruction when visual continuity matters.

## 3. Blocking card per dependent clip/shot

```text
Scene/location: [project-specific ID]   Shot: [ID]   Runtime target: [only if specified]
Accepted input state: [actual previous approved final frame or timecode]
Characters: [identity refs; clothing and injury; exact positions and orientations]
Camera: [position, direction, frame, lens feel, axis, eyelines]
Set anchors: [door/furniture/wall/window/prop places]
Barrier sides: [which side of counter/glass/door/desk/car each character is on; camera side]
Action: [one filmable action path including physical contact logic]
Dialogue & performance: [speaker objective, listener interpretation/reaction]
Speech budget & pace: [spoken word count vs clip seconds; cut rhythm; overlap or pauses]
Props: [owner/hand, open/closed or visible/hidden state, transfer, final rest position]
Expected exit state: [position, emotion, scene direction, exit destination, unresolved action]
Observed output acceptance: [pending/completed/inspected/accepted/rejected]
Seam questions: [identity, geography, prop, action, audio, timing]
```

## 4. Render acceptance gate

For connected shots, generate/inspect/accept sequentially **when continuity depends on observed results**. If a clip is pending or failed, do not narrate its contents as if completed. Verify full playback or sample enough frames plus the final usable frame. If tools are available, inspect duration and extract frame evidence. Listen to actual audio where possible; muted screenshots cannot certify dialogue or voice. Update continuity with actual observed beginning/ending states and render IDs; don't invent IDs.

For independent establishing tests, locations, or look-dev, parallel generation can be appropriate. Cost and time are project decisions, not universal defaults.

## 5. Performance and emotion

Direct actor intent, response trigger and listener awareness. Keep voice, register, accent, habitual phrase patterns, emotional intensity, speaking pace, and subtext consistent unless the script motivates a change. Test voices with calm, forceful and soft lines if the project uses generated voice and the user requests voice lock. Protect credible pauses, physical hesitations and natural breathing, while cutting repetitive exposition and reaction padding.

## 6. Reproducible generation prompts

When producing a model-facing shot prompt, use concise execution syntax:

```text
[Approved project character references and physical location anchors]
[Pace line: cut rhythm, delivery speed, "no long silent holds" unless stillness is intended]
[Locks: prop state, which side of each barrier each character and the camera are on]
[Shot size / camera angle / movement / lens feel appropriate to scene]
[Chronological beats; timecoded blocks when the selected model follows them (check on a test clip)]
[Who speaks, natural dialogue/performance, who listens/reacts, within those beats]
[What physically and emotionally remains true at the cut, including exit destination]
[Sound/light/format settings only when known and supported]
```

Separate character identity, current scene state and an optional illustrative style reference. Never turn a storyboard frame into authoritative stable facial identity. Don't command unsupported camera or audio features as guaranteed.

## 6a. Speech-paced clip budgeting

A sparsely scripted dialogue clip may acquire unintended holds. Use spoken length as a starting estimate alongside the intended action, reactions and emotional rhythm. At about 2.5 spoken words per second and roughly two-thirds speech, these approximate budgets leave room for performance; read aloud or measure a voice test before rendering:

| Clip length | Spoken words (about 2.5 per second, two-thirds speech) | Action / reaction share |
| --- | --- | --- |
| 5–6 s | 8–10 | one physical beat or reaction |
| 10 s | 15–18 | two or three short beats |
| 15 s | 23–27 | a beat between most lines |
| 30 s | 45–55 | a beat between most lines, plus an entrance or exit |

Practice:

- Count the spoken words before generating, but do not add dialogue or plot merely to fill a quota. If the scene is shorter, choose a supported shorter duration or plan an editorial trim; deepen the encounter only when it improves the drama.
- Interleave: line, reaction or action, line. Avoid one long talking block followed by one long action block.
- State the intended pace and distribute speech and action across the clip. Timecoded blocks help when the selected model follows them (check on a test clip); otherwise use chronological beats. Exact timing and cuts must be checked in the returned video.
- Deliberately quiet clips (grief, suspense, a held look, a reveal) can run well under budget; then say so in the prompt ("slow, held, deliberate") so silence is a choice, not padding.
- Run one representative clip first, watch and listen to check its pace and actual timing, and adjust the pattern before generating dependent clips.

## 6b. Locks that must be restated in every clip prompt

Do not assume an independent generation remembers earlier clips. Restate the relevant continuity constraints, alongside accepted references:

- **Prop state:** open or closed, held by whom, what is visible. Keep a reveal hidden until its scripted clip ("the box stays shut and latched; its contents are never visible").
- **Barrier sides:** which side of a counter, glass, door, desk or vehicle each character is on, and where the camera is ("both stay on the customer side of the counter; the camera stays in the lobby, never behind the glass").
- **Exit destination:** where a character goes, not only that they leave ("through the fire exit onto the wet street"), or the model may send them back into the set.
- **Wardrobe and injuries** that changed in an earlier accepted clip.

On every returned clip, check these locks before judging anything else, and regenerate or trim when one breaks.

## 7. Cost-aware pipeline (only when requested to make video)

Story / script lock → shot plan → identity and set reference lock → voice/dialogue tests → economical representative test shots → dependent generation → observed QC → assembly/edit → final audio/subtitles/continuity checks. Use stills, reverses, inserts, and strong listener reactions where they are artistically justified, not only to lower costs. Avoid generating all dependent clips in parallel before learning whether the first changed the actual end state.

## 8. Project record template (not an imposed project folder)

```text
Project title/status:
Format/mode/runtimes/aspect/language/platform/model: [specified / undecided]
Approved story canon and protected reveals:
Proposals pending decision:
Character identities and voice/register:
Scene locations and physical geometry:
Chronology, injuries, wardrobe, prop custody:
Plot strand states / debts / payoffs:
Approved script/episode spine and ending:
Accepted clip IDs and observed exit states:
Pending tests, unknowns and next requested action:
```

Do not expose private identifiers in reusable generic templates. Keep user-specific character/story data in project records, not this shared skill. The original source reference contains the detailed 20-point Microdrama Academy test, Wrong → Right matrix, seam handling, mood and listener-reaction guidance for applicable projects.
