# SKILL 📖

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

The FatScript recipe book for AI coding agents.

This is an [Agent Skill](https://agentskills.io) that teaches AI coding assistants to
write, review and debug [FatScript](https://fatscript.org) code for the `fry`
interpreter.

FatScript is small enough to fit in a model's context, but too new to be in
its training data. This skill fills the gap: syntax, standard library, FFI,
project conventions, and the non-obvious semantics that trip up newcomers
(dynamic scoping, closure capture, block-vs-scope braces, error traps).

## Install in Claude Code

```
/plugin marketplace add https://gitlab.com/fatscript/skill.git
/plugin install fatscript@fatscript
```

The skill loads automatically when you work on `.fat` files or ask about
FatScript.

## Other agents

The skill itself is a plain folder: [`fatscript/skills/fatscript`](fatscript/skills/fatscript).
Copy it wherever your agent reads skills from, for example
`~/.claude/skills/fatscript` for a manual Claude Code install, or upload it as
a zip in claude.ai (Settings → Capabilities → Skills).

## Contents

| File                       | Covers                                              |
| -------------------------- | --------------------------------------------------- |
| `SKILL.md`                 | Entry point: key rules, tooling, which file to read |
| `references/semantics.md`  | Non-obvious behavior, with examples and fixes       |
| `references/syntax.md`     | Types, operators, flow control, loops, imports      |
| `references/stdlib.md`     | `fat.*` modules and type prototypes                 |
| `references/idioms.md`     | Library, test, README and app conventions           |
| `references/ffi.md`        | `fat.bridge`: calling C libraries                   |

Verified against fry 4.7.0.

## Contributing

Found a rule that is wrong or missing? Open an issue or merge request with a
minimal `.fat` snippet that shows the behavior and the `fry --version` you ran.

The main repository is [gitlab.com/fatscript/skill](https://gitlab.com/fatscript/skill).
The [GitHub copy](https://github.com/antonioprates/fatscript-skill) is a
read-only mirror: please open issues and merge requests on GitLab.

## License

[MIT](LICENSE) © 2026 Antonio Prates
