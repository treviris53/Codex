# Project Rules

## Scope
Global rules for all changes in this repository.

## YAML
- Use LF line endings only.
- Ensure a newline at end of file.
- Do not leave trailing spaces.
- Keep YAML explicit and readable.

## Home Assistant
- Never rename existing `entity_id` values.
- Prefer additive changes over destructive rewrites.
- Do not introduce silent breaking changes.
- Keep helper ownership explicit.

## Home Assistant release guardrails (2026.7+)
- For new automations, prefer purpose-specific triggers and conditions.
- Do not use pre-2026.7 renamed purpose-specific keys.
- If editing legacy automations, replace old keys with current names:
  - `battery.low` -> `battery.became_low`
  - `battery.not_low` -> `battery.no_longer_low`
  - `lawn_mower.docked` -> `lawn_mower.returned_to_dock`
  - `schedule.turned_off` -> `schedule.block_ended`
  - `schedule.turned_on` -> `schedule.block_started`
  - `timer.time_remaining` -> `timer.remaining_time_reached`
  - `update.update_became_available` -> `update.became_available`
  - `vacuum.docked` -> `vacuum.returned_to_dock`
  - `climate.target_humidity` -> `climate.is_target_humidity`
  - `climate.target_temperature` -> `climate.is_target_temperature`
- SMTP connection/authentication is UI-managed in 2026.7+ and should not be reintroduced as YAML connection config.
- SMTP notifications may be used through dedicated notify actions/entities (for example `notify.email_smtp` or `notify.send_message` with SMTP notify targets).

## Scheduler
- Fixed slot models remain in place where they already exist.
- Do not introduce dynamic slot generation unless explicitly requested.

## Deployment
- Deploy only via project deployment scripts.
- Always review the diff before deployment.

## Change style
- Keep diffs minimal and stable.
- Preserve compatibility with existing dashboards, scripts, automations, and scenes.

## Documentation consistency
- Documented modules under `_ha_dokumentation/` must stay consistent with actual runtime behavior.
- Functional or architectural changes to a documented module require a documentation update in the same task.
- Update related `.drawio` diagrams when the documented control flow or operator workflow changes.
- Purely non-functional cleanup does not require documentation changes unless clarity, ownership, or operator guidance changed.
