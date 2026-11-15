# Apex Micro Drama

Version **2.1.1** — the Apex Artist instruction skill for dramatic storytelling and film production, from one-minute serial episodes to short films, longer series, and full-length live-action-style films.

## Contents

- [`skills/apex-micro-drama/SKILL.md`](skills/apex-micro-drama/SKILL.md): main instructions and quality checks.
- [`skills/apex-micro-drama/references/`](skills/apex-micro-drama/references/): serial and long-form structure, continuity, production, and the original Academy/Apex source reference.
- [`skills/apex-micro-drama/agents/openai.yaml`](skills/apex-micro-drama/agents/openai.yaml): skill interface configuration.
- [`plugin.json`](plugin.json) and [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json): plugin manifests.

## Use

- **Claude:** ZIP the `skills/apex-micro-drama` folder, preserving `SKILL.md` and its `references` and `agents` subdirectories, then upload the ZIP through Customize > Skills > Create skill > Upload a skill and enable it. For a local Claude Code installation, place the complete folder in your Claude Code skills directory. Start a new session if needed for discovery.
- **Codex:** copy the complete `skills/apex-micro-drama` directory into your Codex skills directory, retaining its references and agents subdirectories. Start a fresh session if needed for discovery.
- **ChatGPT:** install the plugin, or attach `SKILL.md` with the references it needs.

Example requests:

- Use Apex Micro Drama to plan a one-minute episode for my story.
- Use Apex Micro Drama to structure my full-length live-action film.
- Use Apex Micro Drama to review continuity in this scene.

The skill follows the project's chosen genre, characters, runtime, language, format, and approved canon. It provides writing, planning, direction, and quality guidance; generating or editing media requires separately available tools and authorization.

## Changelog

### 2.1.1

- Claude added to the tool-agnostic section and to the install instructions.
- Timecoded blocks: use them when the selected model follows them, confirmed on a test clip, instead of only when a model formally documents them.

### 2.1.0

- Speech-paced clips: budget each generated clip by spoken length (about 2.5 words per second; roughly 45–55 words for 30 seconds as a starting estimate), leaving room for action and reactions without adding filler.
- Scene-appropriate pacing in video prompts, with timecoded blocks only where supported by the selected model.
- Locks restated in every clip prompt: prop state, which side of a barrier each character and the camera are on, and exit destinations.
- Pace-test one representative clip before batch generation.
- Blocking card and prompt template updated with these fields; timing quality check covers clip word counts.

## Source

Version 2.0.0 preserved the installed Apex Micro Drama package unchanged; 2.1.0 adds the pacing and continuity-lock guidance listed above. No project footage, account credentials, or channel research files are included.
