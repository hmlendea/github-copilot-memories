---
description: "Use when authoring skills. Covers discovery, procedure placement and the 1024-character frontmatter limit."
applyTo: "**/SKILL.md"
---

## Skill Frontmatter Contract

- Every `SKILL.md` starts with YAML frontmatter delimited by `---` lines and containing `name` and `description`.
- `name` must equal the containing directory name.
- `description: ` value must be at most **1024 characters**, counted on the raw value as written between the quotes. This is a hard host limit; a longer description is a load error and makes the skill undiscoverable. Verify by measurement, never by estimation.
- Quote the description as a single-line double-quoted scalar and escape nothing unnecessarily. Never use a multi-line or folded scalar.
- An unquoted description fails to parse as soon as it contains `: ` or starts with a reserved YAML indicator, so quoting is mandatory, not stylistic. Verify that the frontmatter parses as YAML before finishing.
- Describe when to select the skill in terms the user would use. Place the procedure and its observable completion criterion in the body. For optional detail, link the reference at the decision that requires it and state when to consult it.
- Before creating a skill, inspect the existing instructions, skills, agents, and references. Extend an existing home when its trigger and result match; use a scoped instruction for a rule that applies whenever its files change, a skill for an on-demand procedure, a reference for optional detail, and an agent for a distinct role or tool boundary.
- Ensure each skill remains usable on its own: do not assume a companion skill or instruction has loaded. State when the user must load a companion skill, and retain the essential procedure and constraints needed to complete the skill's task.
- Preserve fixed template prose, third-party licence text, quotations, public or external identifiers, and established names verbatim. Edit only the placeholders or conditional regions the governing contract permits.
- Use consistent frontmatter within a family of related skills.

## Verification

Measure the description value and parse the frontmatter before finishing:

```bash
python3 - <<'PY'
import re, sys, yaml, pathlib
failed = False
for path in sorted(pathlib.Path('skills').glob('*/SKILL.md')):
    head = re.match(r'^---\n(.*?)\n---\n', path.read_text(encoding='utf-8'), re.S).group(1)
    try:
        data = yaml.safe_load(head)
    except yaml.YAMLError as error:
        print(f'{path}: unparsable frontmatter: {error}')
        failed = True
        continue
    description = str(data.get('description', ''))
    if len(description) > 1024:
        print(f'{path}: description is {len(description)} characters')
        failed = True
    if data.get('name') != path.parent.name:
        print(f"{path}: name does not match directory")
        failed = True
sys.exit(1 if failed else 0)
PY
```

Report the measured length; an unmeasured claim that a description fits is not evidence.
