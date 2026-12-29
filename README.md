# Check-issues-games

A model-independent troubleshooting skill for diagnosing Windows PC game crashes, hangs, sign-in failures, loading failures, file corruption, and repeated application closures.

The skill is written for beginners and asks agents to work by evidence, isolate one likely cause at a time, protect important files, use official tools, and avoid unsafe random fixes.

## Public skill

The main skill is in [`.github/skills/windows-game-crash-triage/SKILL.md`](.github/skills/windows-game-crash-triage/SKILL.md).

## Scope

The skill covers:

- crash and freeze symptoms
- UI overlays and background application interference
- Windows, launcher, and game logs
- missing or damaged game files
- disk pressure and cleanup
- account, ownership, DNS, and network failures
- DirectX, Vulkan, and graphics-driver checks
- memory, temperature, power, and hardware escalation
- safe reinstall order
- a ten-exchange stop rule

## Safety

Do not use this skill to delete system folders manually or upload private crash reports publicly. Always prefer official Windows, launcher, game, and hardware-vendor tools.
