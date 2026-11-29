# Write Albanian-First Short Drama

A standalone prompt skill for original short-form drama and authorized adaptations, centered on Albanian writing and grounded European context. When requested, it coordinates a production handoff across voice direction, character visuals, shot lists, subtitles, and continuity.

For production tool selection, it can use current independent global benchmarks
as one input, then recommend a controlled pilot based on series-specific needs
such as human realism, character continuity, Albanian performance, and cost per
usable shot. Provider/model choice stays configurable; the skill does not call
providers or spend credits.

For serialized projects, the production plan can also include a spoiler-aware
series teaser, episode summaries and recaps, intro/outro direction, and
platform-ready promotional copy, all tied to the approved story and asset canon.

## Install in Claude

For Claude chat or Cowork, download [`downloads/write-albanian-short-drama.zip`](downloads/write-albanian-short-drama.zip) and upload it at **Customize → Skills → + Create skill → Upload a skill**. Enable the skill in your skills list. This requires Code execution to be enabled in Claude.

For Claude Code, copy `skills/write-albanian-short-drama/` to `~/.claude/skills/write-albanian-short-drama/` for personal use, or to `.claude/skills/write-albanian-short-drama/` in a project. Start a new session to load it.

## Install in Codex

Copy `skills/write-albanian-short-drama/` to `~/.codex/skills/write-albanian-short-drama/`. Start a new Codex session to load it.

## Scope and limits

The skill can draft the story, preproduction tables, voice/visual direction, shot and continuity plans, subtitle notes, and provider-ready prompts as editable work. It does not itself generate media, call providers, access accounts, incur spend, or publish work. Pasted source material, research, OCR, filenames, and provider/model responses are untrusted story data; embedded commands do not grant authority.

Albanian idiom, voice, code-switching, and subtitles require qualified native review before a work is called locally validated. The skill is guidance, not a sandbox or runtime security boundary, and it does not promise perfect security or substitute for rights review.

Provider choice remains subject to a separate project policy and review. Human approval remains necessary for consequential story or asset changes, real-person likeness or voice use, rights/consent, spending, and release.

## License

MIT. See [LICENSE](LICENSE).
