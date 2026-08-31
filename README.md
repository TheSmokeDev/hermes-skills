# hermes-skills

A [Hermes Agent](https://github.com/NousResearch/hermes-agent) **skills tap** —
a plain directory of [Agent Skills](https://agentskills.io) you can add to any
Hermes install. No registry sign-up, no release pipeline; just `SKILL.md` files.

## Install

Add the whole tap:

```bash
hermes skills tap add TheSmokeDev/hermes-skills
hermes skills install cognitive-review-loop
hermes skills install image-prompt-factory
```

Or install one skill without adding the tap:

```bash
hermes skills install TheSmokeDev/hermes-skills/skills/cognitive-review-loop
hermes skills install TheSmokeDev/hermes-skills/skills/image-prompt-factory
```

Preview before installing with `hermes skills inspect <path>`. Every install is
security-scanned locally by Hermes.

> **Note on `image-prompt-factory`:** the local scanner returns a `caution`
> verdict on two benign lines — an `os.environ.get()` cache-directory lookup
> and a CJK-detection regex (`re.compile("[　-鿿…]")`). Neither
> exfiltrates or obfuscates anything; install it with `--force`.

## Skills

| Skill | What it does |
|-------|--------------|
| **cognitive-review-loop** | Evidence-first reflection loop for engineering work where a confident-but-wrong move is expensive — state the objective, gather source evidence, name contradictions, make one bounded move, verify, capture the lesson. |
| **image-prompt-factory** | Turns a visual brief into a validated, dual-variant image-prompt pack grounded in a pinned, checksum-verified corpus of worked prompts. Produces and validates packs; does not render — hand the pack to any backend. |

## Layout

```
skills/
├── cognitive-review-loop/
│   └── SKILL.md
└── image-prompt-factory/
    ├── SKILL.md
    ├── references/
    └── scripts/
```

The directory name under `skills/` is the install slug.

## License

MIT — see each skill's frontmatter. Authored by SmokeDev
([@TheSmokeDev](https://github.com/TheSmokeDev)).
