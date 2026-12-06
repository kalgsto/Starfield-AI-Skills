# Starfield AI Skills

Public reusable Agent Skills for Starfield Creation Engine 2 modding, xEdit / SF1Edit Pascal scripting, plugin auditing, and BA2 workflows in Gemini, Google Antigravity, and compatible AI agent harnesses.

## Included Skills

| Skill | Focus |
| :--- | :--- |
| `skills/starfield-xedit-reference` | Ground-truth xEdit / SF1Edit (up to v4.1.5s) reference, Creation Engine 2 plugin/subrecord/FormID rules, Pascal Edit Script invariants, and BSArch v1.1 x64 packaging. |

## Quick Install

```bash
# 1-command CLI install
npx skills add kalgsto/Starfield-AI-Skills
```

```powershell
# PowerShell 7 (copies to ~/.gemini/skills)
git clone --depth 1 https://github.com/kalgsto/Starfield-AI-Skills.git "$env:TEMP\Starfield-AI-Skills"
Get-ChildItem -LiteralPath "$env:TEMP\Starfield-AI-Skills\skills" -Directory | Copy-Item -Destination "$env:USERPROFILE\.gemini\skills" -Recurse -Force
```

Or download the [latest release ZIP](https://github.com/kalgsto/Starfield-AI-Skills/releases/latest) and upload `skills/starfield-xedit-reference/` in Gemini's **Skills Manager**.

For general-purpose AI, developer workflow, and UI/UX skills, see [kalgsto/Shared_AI_Skills](https://github.com/kalgsto/Shared_AI_Skills).

## License

MIT License. See [LICENSE](LICENSE).