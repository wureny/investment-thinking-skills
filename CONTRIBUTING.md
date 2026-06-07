# Contributing

Contributions are welcome when they improve decision quality, portability, or clarity.

## Principles

- Keep skills operational, not decorative. A skill should change how the agent behaves.
- Prefer sharp workflows over long encyclopedic notes.
- Use English as the default language for public documentation and project framing.
- Keep bilingual trigger examples only when they materially improve activation.
- Do not add personal research logs, private investment notes, credentials, API keys, or machine-specific paths.
- Use relative paths for bundled references and generated local memory.

## Skill Structure

Each skill should live in its own root-level directory and include:

- `SKILL.md`
- any required `references/` files
- any required `assets/` templates

Avoid hidden runtime dependencies. If a skill asks the agent to read a reference file, that file must be included in the same skill directory.

## Portability

Do not use absolute local paths such as `/Users/...`.

Persistent user-generated files should be created in the user's current workspace. For investment post-mortem memory, use:

```text
investment-process/error-library.md
investment-process/error-patterns.md
```

## Pull Requests

Before opening a pull request:

```bash
find . -name SKILL.md
rg "private key|api key|token" .
rg "references/|assets/" .
```

Make sure all referenced files exist and no private paths or credentials are included.
