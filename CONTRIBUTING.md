# Contributing

Thank you for helping improve Academic Slide Minimalist.

## Good Contributions

- clearer academic presentation workflows;
- stronger source-grounding and evidence checks;
- improved figure readability rules;
- domain-specific navigation patterns;
- better oral-defense and speaker-note guidance;
- quality gates that are deterministic and reusable;
- fixes for broken links, unclear instructions, or inconsistent terminology.

## Before Opening a Pull Request

1. Keep `SKILL.md` focused on the core workflow.
2. Put detailed guidance in `references/`.
3. Keep references one level deep from `SKILL.md`.
4. Do not add private paths, secrets, credentials, or personal information.
5. Do not add publisher PDFs, paper figures, screenshots, or templates unless redistribution rights are clear.
6. Run the skill validator:

```bash
python quick_validate.py academic-slide-minimalist
```

7. Verify every file referenced from `SKILL.md` exists.

## Pull Request Description

Explain:

- the presentation problem being addressed;
- the changed workflow or rule;
- a realistic example prompt;
- how the change was validated;
- any compatibility or copyright considerations.

