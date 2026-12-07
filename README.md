# claude-skills

Five custom [agent skills](https://docs.claude.com/en/docs/claude-code/skills) I wrote for Claude Code and other agents that read `SKILL.md` files. Each skill is a single, self-contained `SKILL.md`: a role, a list of hard prohibitions, a working method, and a self-check checklist the agent runs before handing over its result.

I build with AI agents ("vibe coding"). These skills encode the rules I kept repeating in prompts, so the agent follows them by default.

| Skill | What it does | Use it for |
|---|---|---|
| [`sparring-partner`](skills/sparring-partner/SKILL.md) | Makes the agent object instead of agreeing. It catches its own first (average) answer, compares it with a strong expert answer, tries to beat both, tries to refute its own recommendation, and marks every key claim as `[verified]`, `[known]` or `[assumption]`. | Architecture and design decisions, choosing a library, plans, reviews, debugging, brainstorming |
| [`app-design-mastery`](skills/app-design-mastery/SKILL.md) | A product-design rulebook for mobile and responsive apps: 13 hard prohibitions (tap targets, nested cards, bottom navigation, dark patterns…), navigation and layout rules, a 4/8 px spacing system, typography and colour, filter and form mechanics, a required state matrix, motion and haptics, and a checklist. | Designing, laying out or auditing app screens |
| [`world-class-video-motion`](skills/world-class-video-motion/SKILL.md) | Editing and motion-design principles: pacing, the seven kinds of cut, easing curves with concrete parameters, typography for video, layered sound design and mixing. Includes an output format for edit plans and animation code (Remotion, Motion Canvas, After Effects, FFmpeg, GSAP). | Planning a YouTube edit, writing motion code, auditing a finished cut |
| [`youtube-scriptwriting-mastery`](skills/youtube-scriptwriting-mastery/SKILL.md) | A script-development sequence for YouTube: viewer portrait, title and thumbnail promise, a 45-second hook built from required parts, retention structure with re-captures, editing passes, and a fixed output template. Bans AI clichés and weak openings. | Long videos, video essays, Shorts, Reels |
| [`brand-logo-icon-mastery`](skills/brand-logo-icon-mastery/SKILL.md) | A logo and app-icon rulebook: 8 hard prohibitions (no category clichés, no words inside app icons, no baked masks or shadows), a strategy step before any drawing, optical-correction rules, iOS Liquid Glass and Android adaptive icon specs, a full brand-package matrix (lockups, colorways, file formats) and a pre-delivery checklist. | Designing logos, SVG marks, app icons, favicons and brand handover packages |

## Install

Copy the folder of the skill you want into your skills directory.

For Claude Code, personal skills:

```bash
mkdir -p ~/.claude/skills
cp -r skills/sparring-partner ~/.claude/skills/
```

For one project only, copy it into `.claude/skills/` inside that project instead. Other agents that support the `SKILL.md` format read their own skills folder (for example `~/.agents/skills/`).

The agent loads a skill when the task matches the `description` in its front matter, or when you call it by name (for example `/sparring-partner`).

## Notes

- The skills were originally written in Russian and translated to English for this repository. The agent still answers in the language you write in.
- They are plain Markdown with no scripts, so they are safe to read in full before using them.

## License

[MIT](LICENSE)
