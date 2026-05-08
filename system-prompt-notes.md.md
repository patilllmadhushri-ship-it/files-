# Pi System Prompt Customization

## Task
Understand how to customize Pi’s system prompt and check whether it works globally or per-project. Also explored the difference between replacing the prompt and appending to it.

---

## Research Process

I started by reading the Pi documentation and searched for `SYSTEM.md` and `APPEND_SYSTEM.md`.

From the docs, I found that Pi supports three important files:

- `APPEND_SYSTEM.md` → adds extra instructions to the default prompt
- `SYSTEM.md` → completely replaces the default prompt
- `AGENTS.md` → provides project-related context

---

## File Locations

### Global Configuration

These settings apply to all projects:

```text
C:\Users\ADMIN\.pi\agent\APPEND_SYSTEM.md
C:\Users\ADMIN\.pi\agent\SYSTEM.md
```

### Project-Specific Configuration

These settings apply only to a specific project:

```text
project-folder\.pi\APPEND_SYSTEM.md
project-folder\.pi\SYSTEM.md
```

`AGENTS.md` is placed in the project root folder.

Project-level files override global files.

---

## Testing APPEND_SYSTEM.md

I created a test file:

```text
.pi/APPEND_SYSTEM.md
```

Added:

```text
Be extremely concise
Maximum 2 sentences per response
```

After running Pi and asking questions, the responses became much shorter, confirming that the append system worked correctly.

---

## Testing SYSTEM.md

Next, I created:

```text
.pi/SYSTEM.md
```

Added:

```text
You are a code-only assistant.
Output ONLY raw code.
No explanations.
```

When I asked for a Python Hello World example, Pi returned only the code without explanations or markdown formatting.

I also noticed that when `SYSTEM.md` exists, `APPEND_SYSTEM.md` is ignored because the system prompt is fully replaced.

---

## Testing AGENTS.md

Created an `AGENTS.md` file in the project folder:

```markdown
# My E-Commerce API

Tech Stack: Node.js, Express, PostgreSQL
Current work: Building authentication
```

When I asked Pi about the project, it automatically understood the project details from the file.

---

## Docker Testing

I also tested the same setup inside Docker by mounting the project folder:

```powershell
docker run -it -e KIMI_API_KEY=xxx -v C:\myproject:/workspace pi-dev-harness
```

Pi successfully loaded the custom prompt files from the mounted folder, showing that the same setup works inside Docker too.

---

## CLI Flag Testing

I found that prompts can also be added temporarily using command-line flags:

```bash
pi --append-system "Be brief"
```

This works only for the current session and does not create any files.

---

## Key Findings

### APPEND_SYSTEM.md
- Adds custom instructions to Pi’s default behavior
- Easier and safer for most use cases
- Recommended for small behavior changes

### SYSTEM.md
- Completely replaces the default system prompt
- Gives more control
- Requires writing the full prompt manually

### AGENTS.md
- Used for project context only
- Helps Pi understand the project automatically
- Useful for teams and shared projects

---

## Priority Order

```text
SYSTEM.md > APPEND_SYSTEM.md
Project-level > Global-level
```

---

## Conclusion

I successfully tested all three configuration methods locally and inside Docker. The experiments helped me understand how Pi loads prompts, how customization priority works, and how project-specific behavior can be managed using simple markdown files.
