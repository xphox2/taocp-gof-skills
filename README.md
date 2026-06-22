# taocp-gof-skills

OpenCode skills distilling Gang of Four Design Patterns and Knuth's *The Art of Computer Programming* for modern code review — **165 lessons** across **23 patterns** and **5 volumes**.

## What's here

Two OpenCode skills, each a single `SKILL.md` file inside a folder named after the skill:

| Skill | Source | Lessons | Coverage |
|---|---|---|---|
| [`design-patterns/`](./design-patterns/SKILL.md) | Gamma et al., *Design Patterns* (1994) | 46 | All 23 canonical GoF patterns × 2 lessons (when to apply, when NOT to apply) |
| [`taocp/`](./taocp/SKILL.md) | Knuth, *The Art of Computer Programming* (Vols 1–4B) | 119 | Fundamental algorithms, seminumerical, sorting/searching, combinatorial |

Each pattern / lesson entry includes intent, problem, solution sketch, and **explicit "reviewer rule" or "code-review test"** callouts that can be quoted directly into PR comments.

## Why these two books

Two of the most cited works in computer science, both packed with lessons that are routinely violated in modern codebases — yet almost no engineer reads them cover to cover. This repo distills the high-signal material into scannable, code-review-ready form.

## Install (OpenCode)

### Option A — copy to global skills directory

```bash
git clone https://github.com/xphox2/taocp-gof-skills
cp -r taocp-gof-skills/design-patterns ~/.config/opencode/skills/
cp -r taocp-gof-skills/taocp ~/.config/opencode/skills/
```

Then **quit and restart OpenCode** — the skill loader is not hot-reloaded.

### Option B — register via OpenCode config

Add to your `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": {
    "paths": ["/absolute/path/to/taocp-gof-skills"]
  }
}
```

Then restart OpenCode.

## What triggers each skill

### `design-patterns`

Triggers on: `design pattern`, `GoF`, `Gang of Four`, `pattern selection`, `is this a Singleton`, `Observer vs pub/sub`, `Strategy vs State`, `when to use <pattern>`, `anti-pattern`, `refactor to pattern`.

Use ONLY for canonical GoF patterns. For architectural patterns (microservices, event-driven, CQRS, hexagonal) consult separate references.

### `taocp`

Triggers on: `Knuth`, `TAOCP`, `Art of Computer Programming`, `binary search`, `quicksort`, `hash table`, `load factor`, `Big-O`, `asymptotic`, `PRNG`, `CSPRNG`, `modulo bias`, `Fisher-Yates`, `reservoir sampling`, `GCD`, `Euclid`, `modular exponentiation`, `backtracking`, `SAT solver`, `DPLL`, `CDCL`, `Dancing Links`, `B-tree`, `trie`, `red-black tree`, `shuffling`, `sort stability`.

Use ONLY for Knuth-anchored algorithmic content.

## Repository layout

```
taocp-gof-skills/
├── README.md                       (this file)
├── design-patterns/
│   └── SKILL.md                    23 GoF patterns, 46 lessons
└── taocp/
    └── SKILL.md                    Vol 1–4B, 119 lessons
```

Both `SKILL.md` files use the OpenCode skill format (`name` + `description` frontmatter + body) and can be loaded automatically when their trigger keywords appear in a conversation.

## Source attributions

- Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides. *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley, 1994. ISBN 0-201-63361-2.
- Donald E. Knuth. *The Art of Computer Programming*, Volumes 1 (3rd ed.), 2 (3rd ed.), 3 (2nd ed.), 4A, 4B. Addison-Wesley. <https://www-cs-faculty.stanford.edu/~knuth/taocp.html>

The lesson distillation is original work — these are summaries anchored to specific chapters and sections, **not** reproductions of the source texts. Consult the original books for full treatment.

## Cross-references used during distillation

- Wikipedia: <https://en.wikipedia.org/wiki/Design_Patterns>, <https://en.wikipedia.org/wiki/The_Art_of_Computer_Programming>
- Refactoring.Guru: <https://refactoring.guru/design-patterns>
- SourceMaking: <https://sourcemaking.com/design_patterns>
- Knuth's faculty page: <https://www-cs-faculty.stanford.edu/~knuth/taocp.html>
- Knuth's pre-fascicle drafts: <https://www-cs-faculty.stanford.edu/~knuth/fasc0.html>

## Stats

- **23** GoF patterns covered (5 creational + 7 structural + 11 behavioral)
- **119** TAOCP lessons across Vol 1 (Ch 1–2), Vol 2 (Ch 3–4), Vol 3 (Ch 5–6), Vol 4A (Ch 7 §7.1–§7.2.1), Vol 4B (Ch 7 §7.2.2)
- **0** external runtime dependencies — pure markdown
- **~99 KB** total file size

## What's NOT covered

- TAOCP Vol 4C, 4D, 4E, 4F (forthcoming; not yet published)
- Architectural patterns (microservices, event-driven, CQRS, hexagonal) — separate domain
- Domain-specific patterns (enterprise integration, cloud design, etc.)
- Anything outside Knuth's published algorithmic work

## Contributing

Open a PR if you spot a missing lesson, an inaccurate cross-reference, or want to extend coverage to a forthcoming TAOCP volume. Source attribution is mandatory for any added material.

## License

All rights reserved. No license is granted for reuse, redistribution, or modification of the distilled lessons or this README. The source books retain their own copyrights:

- *Design Patterns* © 1994 Addison-Wesley (the "Gang of Four")
- *The Art of Computer Programming* © Donald E. Knuth

If you want to reuse the distillation under a permissive license, open an issue and we can discuss relicensing.
