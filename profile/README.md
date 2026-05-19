# 🦽 Wheelchair-Bot

**Tele-operation and assistive autonomy for commercial powered wheelchairs.**

[Project site](https://wheelchair-bot.github.io/) · [Main repo](https://github.com/Wheelchair-Bot/Wheelchair-Bot) · [Master tracking issue](https://github.com/Wheelchair-Bot/Wheelchair-Bot/issues/45)

---

> ## ⚠️ Project status (May 2026): pre-alpha
>
> Wheelchair-Bot is **not yet safe to operate on a real wheelchair**.
> A May 2026 architecture audit identified 26 deficiencies. The fix is
> tracked as a 6-phase, 18-month roadmap of stacked pull requests.
>
> Read first:
> - [Architecture audit](https://github.com/Wheelchair-Bot/Wheelchair-Bot/blob/audit/architecture-roadmap-2026-05/docs/AUDIT_architecture.md)
> - [Gap analysis + roadmap](https://github.com/Wheelchair-Bot/Wheelchair-Bot/blob/audit/architecture-roadmap-2026-05/docs/AUDIT_planning.md)
> - [Tracking issue #45](https://github.com/Wheelchair-Bot/Wheelchair-Bot/issues/45)

## Repositories

| Repo | Purpose |
|------|---------|
| [Wheelchair-Bot](https://github.com/Wheelchair-Bot/Wheelchair-Bot) | Main Python + Kotlin codebase; emulator; tele-op server; safety stack |
| [wheelchair-bot.github.io](https://github.com/Wheelchair-Bot/wheelchair-bot.github.io) | Public-facing site (markdown → static HTML) |
| [.github](https://github.com/Wheelchair-Bot/.github) | This org profile |

## What we are building toward

A retrofittable computer + sensor + CAN-bridge pack that lets a qualified
rider or attendant tele-operate any of the major commercial powered
wheelchairs (R-Net, Shark/DX, VR2, LiNX, Q-Logic) safely.

Target compute platform is **comma three / 3X** (and comma four when its
SDK ships) — we reuse openpilot's cereal IPC, panda safety modes, and
process-supervisor pattern. The **panda** sits on the chair's CAN bus
and refuses to send unless heartbeated. This gives a hardware-enforced
second watchdog on top of the software `CommandWatchdog`.

| Phase | Status |
|-------|--------|
| [0 — Stabilise](https://github.com/Wheelchair-Bot/Wheelchair-Bot/pull/46) | PR open |
| [1 — Safety MVP](https://github.com/Wheelchair-Bot/Wheelchair-Bot/pull/47) | PR open |
| [2 — Tele-op MVP](https://github.com/Wheelchair-Bot/Wheelchair-Bot/pull/48) | PR open |
| [3 — Tier-1 Adapters](https://github.com/Wheelchair-Bot/Wheelchair-Bot/pull/49) | PR open |
| [4 — comma.ai Integration](https://github.com/Wheelchair-Bot/Wheelchair-Bot/pull/50) | PR open |
| [5 — Beta + Regulatory](https://github.com/Wheelchair-Bot/Wheelchair-Bot/pull/51) | PR open |

## Motivation

About 1 in 100 people use a wheelchair. If you include scooters, it's
1 in 50. Half of us will spend time in a wheelchair. Only about 1 in 50
wheelchairs are electric.

Imagine not being able to move and use your arms at the same time.
Imagine falling and not being able to get up. Wheelchairs need to be
smart. 800 million people would live better lives.

## Contributing

See [CONTRIBUTING.md](https://github.com/Wheelchair-Bot/Wheelchair-Bot/blob/main/CONTRIBUTING.md) in the main repo, plus the
[PACKAGE_LAYOUT.md](https://github.com/Wheelchair-Bot/Wheelchair-Bot/blob/audit/architecture-roadmap-2026-05/docs/PACKAGE_LAYOUT.md)
rule from Phase 0 — new code goes into `src/wheelchair/`, never into
the deprecated `wheelchair_controller/` or `wheelchair_bot/` packages.

Any PR adding a `severity:S0` change MUST include a `@pytest.mark.safety`
test that passes the dedicated CI gate.

## License

[MIT](https://github.com/Wheelchair-Bot/Wheelchair-Bot/blob/main/LICENSE)
