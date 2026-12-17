# Contributing to README HELP

Thanks for your interest! 🎉 New tricks, better examples and typo fixes are all welcome.

## Workflow

> [!IMPORTANT]
> Please **open a pull request**: don't push directly to `main`.

1. Fork the repo and create a branch: `git checkout -b add/my-section`
2. Edit `README.md`. Every example uses the same two-row table: a **Code** row with the Markdown in a ` ```md ` block, then a **Preview** row with the exact same Markdown, rendered. Copy an existing section to keep the layout.
3. Push the branch to your fork and open `README.md` on GitHub to check the rendering: the Code and Preview must match, and the links of the table of contents must work.
4. Commit following the convention below.
5. Open a pull request describing **what** you changed and **why**.

## Commit convention

This project uses a short tag in brackets, followed by a lowercase message in English:

```
[<tag>] <short description>
```

| Tag     | Use for                                                     |
| ------- | ----------------------------------------------------------- |
| `[add]` | a new section or example                                    |
| `[upd]` | a change to existing content (wording, better example…)     |
| `[fix]` | something broken: rendering, wrong anchor, dead link, typo |

Examples:

```
[add] mermaid diagrams
[upd] shorter intro for text effects
[fix] broken anchor in table of contents
```

## Reporting a problem

Open an issue with the section concerned, what you expected and what GitHub shows instead (a screenshot helps).
