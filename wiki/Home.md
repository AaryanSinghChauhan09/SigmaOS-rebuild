# SigmaOS-rebuild

see docs/FUTURE_PLAN_DISTROS.md in the main.

## Overview

`SigmaOS-rebuild` — Declarative system rebuild engine (NixOS-style) — profile standard/validate/describe/execute, kernel and saved-state records. It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, AAA-tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
