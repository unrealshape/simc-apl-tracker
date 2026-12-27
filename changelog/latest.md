# APL Changelog – 2026-12-27

Generated: 2026-12-27 10:00 UTC

## Deathknight

### Unholy
File: `apl/default/deathknight/unholy.simc`

Changes:
  - `actions.aoe+=/soul_reaper,target_if=is_boss,if=buff.dark_transformation.up&cooldown.dark_transformation.remains<38|target.health.pct<35`
  + `actions.aoe+=/soul_reaper,target_if=target.is_boss,if=buff.dark_transformation.up&cooldown.dark_transformation.remains<38|target.health.pct<35`

