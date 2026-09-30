# hermes-skills

Reusable skills (procedural memory) for [Hermes Agent](https://hermes-agent.nousresearch.com/) — the open-source AI agent framework by Nous Research.

## Skills

| Skill | Description |
|---|---|
| [windows-disk-space-audit](skills/windows-disk-space-audit/) | Audit & reclaim Windows disk space. PowerShell-based, avoids MSYS `du` hangs and GBK encoding bugs. |

## Install

```bash
# Install a single skill directly
hermes skills install kiss899/hermes-skills/windows-disk-space-audit

# Or add this repo as a skill source (tap), then browse/install from it
hermes skills tap add kiss899/hermes-skills
hermes skills browse
```

## Structure

```
hermes-skills/
├── README.md
└── skills/
    └── windows-disk-space-audit/
        └── SKILL.md
```

## License

MIT
