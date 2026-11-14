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
Action: [one filmable action path including physical contact logic]
Dialogue & performance: [speaker objective, listener interpretation/reaction]
Props: [owner/hand, transfer, final rest position]
Expected exit state: [position, emotion, scene direction, unresolved action]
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
[Shot size / camera angle / movement / lens feel appropriate to scene]
[Visible motivated action and choreography in chronological order]
[Who speaks, natural dialogue/performance, who listens/reacts]
[What physically and emotionally remains true at the cut]
[Sound/light/format settings only when known and supported]
```

Separate character identity, current scene state and an optional illustrative style reference. Never turn a storyboard frame into authoritative stable facial identity. Don't command unsupported camera or audio features as guaranteed.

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
