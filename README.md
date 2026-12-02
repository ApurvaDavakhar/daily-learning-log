# Daily Learning Log

A running record of what I learn each day: concepts, code snippets, resources, and reflections.

## Why

- **Consistency:** a small entry every day adds up.
- **Retention:** writing things down helps them stick.
- **Reference:** a searchable archive of notes to come back to later.

## Structure

Entries are organized by year and month, one Markdown file per day:

```
logs/
└── 2026/
    └── 12/
        ├── 2026-12-01.md
        └── 2026-12-02.md
```

## Entry Template

Copy this into a new file named `YYYY-MM-DD.md`:

```markdown
# YYYY-MM-DD

## Topics
- 

## What I Learned
- 

## Code / Examples

## Resources
- 

## Questions / Next Steps
- 
```

## Workflow

1. Create today's file under `logs/YYYY/MM/`.
2. Fill in the template as you learn.
3. Commit at the end of the day:

   ```bash
   git add logs/
   git commit -m "Log: YYYY-MM-DD"
   git push
   ```

## Tips

- Keep entries short; a few bullet points is enough.
- Link to sources so you can revisit them.
- Use tags like `#python` or `#algorithms` in entries to make searching easier.
