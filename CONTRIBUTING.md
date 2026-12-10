# 🤝 Contributing Guide

[English](CONTRIBUTING.md) | [简体中文](CONTRIBUTING.zh-CN.md)

Thank you for helping make **Prompt Levers** better!

## What You Can Contribute

| Type | Description |
|---|---|
| 🔧 **New Lever** | A new cognitive technique that reshapes how AI reasons |
| 📝 **New Prompt** | High-leverage prompts for an existing domain |
| 📂 **New Domain** | A new domain file not yet covered |
| 🧬 **New Combo** | A proven 2–4 lever combination |
| 🧪 **Case Study** | Before/after examples showing real impact |
| 🐛 **Fixes** | Typos, broken links, or mismatched lever tags |

## Quality Bar

### A Great Prompt
- ✅ **Model-agnostic**: works across ChatGPT, Claude, Gemini, etc.
- ✅ **Changes the reasoning path**, not just output formatting
- ✅ **Ready to use** with minimal editing
- ✅ **Tagged with levers** at the end, e.g. `#contradictory-constraints`
- ❌ Avoid duplicates or vendor-only syntax

### A Great New Lever
1. Can be explained in one sentence
2. Transfers across at least 3 different domains
3. Clearly distinct from the existing 41 levers
4. Includes: name, why it works, pattern, and example
5. **Sync note**: When adding a new lever, update it in the catalog (`en/levers/README.md` / `levers/README.md`), the assistant prompt (`en/assistant/README.md` / `assistant/README.md`), and the agent skill (`skills/prompt-levers-en/SKILL.md` / `skills/prompt-levers/SKILL.md`). Contributing in one language is totally fine—maintainers can help translate the other.

## Formatting

### Prompt Line
```markdown
- Your prompt text here. `#lever-1` `#lever-2`
```

### New Domain File
Place English files in `en/domains/NN-domain-name.md` and Chinese files in `domains/NN-领域名.md`:

```markdown
# 🔣 Domain Name

> Use for: ...

## Subcategory
- Prompt text. `#lever`

## 🔥 Signature Combo
(A complete prompt combining 3–4 levers)
```

Remember to update the Domain Index in `README.md` (and/or `README.zh-CN.md`).

## Commit Prefixes

| Prefix | Use |
|---|---|
| `add:` | New levers, prompts, or domains |
| `improve:` | Stronger wording or structure |
| `fix:` | Typos, tags, or broken links |
| `docs:` | README or guide updates |
