# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

This is a small personal repo, not a software project with a build pipeline. It currently contains exactly two tracked files:

- `README` — a one-line description of the *intended* purpose: "Fetch Routinehub Shortcuts data in JSON and Push to GitHub for other shortcut". No such fetching code exists yet in this repo — treat this as aspirational, not a description of current contents.
- `toilet-exhaust-fan.yaml` — the actual substantive content: a Home Assistant Blueprint (see below). This is what's really here today, despite the repo/README framing around Apple Shortcuts/RoutineHub.

Don't assume Shortcuts-fetching scripts, a JSON pipeline, or GitHub Actions exist — they don't. If asked to implement the README's stated goal, that's new work, not an existing feature to locate.

## No build/lint/test tooling

There is no package manager, linter, test framework, or CI config in this repo. Nothing to install, build, lint, or test — don't invent commands for these.

## Structure of `toilet-exhaust-fan.yaml`

A single Home Assistant `automation` blueprint (~2450 lines) that turns on an exhaust fan (and optionally lights) when triggered by a sensor, with configurable timing, night-time lighting, manual overrides, and restart-safety behavior. Layout:

- `blueprint.input` — the large user-facing configuration schema, grouped into named sections (each a collapsible group in the HA UI): `trigger_settings`, `fan_settings`, `lights`, `night_lights`, `manual_settings`, `notify_time_restrictions_settings`, `bypass_settings`, `global_conditions_settings`, `ha_restart`. When adding/editing an option, find the right section first rather than searching the whole file.
- `mode: restart` / `max_exceeded: silent` — automation-level execution behavior; relevant when touching triggers or actions, since a new trigger firing restarts the whole run.
- `variables` — templated values derived from the inputs, consumed by the conditions/actions below.
- `trigger` — the HA triggers.
- `condition` (with nested `conditions:` blocks) — gating logic.
- `action` — the actual sequence (turning the fan/lights on/off, delays, etc.).

## Conventions

- Follow Home Assistant Blueprint conventions already used in this file: 2-space indentation, the Markdown `description` as a `>` block scalar, entity/target selectors for `input` entries (not free-text), and Jinja2 templates only where used in `variables`/`condition`/`action`.
- For any change touching automations, triggers, conditions, helpers, or entity references, use the `home-assistant-best-practices` guidance available in this environment (e.g. prefer `entity_id` over `device_id`, use proper selectors instead of hardcoding, don't hand-roll Jinja where a native HA option exists).
- There is no established multi-file/directory layout yet. If adding new blueprints or scripts (e.g. the RoutineHub/Shortcuts fetcher implied by the README), choose a sensible structure since none currently exists — the repo today is just flat files at the root.
