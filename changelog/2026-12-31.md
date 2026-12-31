# APL Changelog – 2026-12-31

Generated: 2026-12-31 10:29 UTC

## Demonhunter

### Devourer
File: `apl/default/demonhunter/devourer.simc`

Changes:
  - `actions.voidscarred_meta+=/reapers_toll,if=active_enemies>1&buff.hungering_slash.remains<gcd.max*2`
  + `actions.voidscarred_meta+=/reapers_toll,if=active_enemies>1&buff.reapers_toll.remains<gcd.max*2`
  - `actions.voidscarred_meta+=/predators_wake,if=!buff.hungering_slash.up`
  + `actions.voidscarred_meta+=/predators_wake,if=!buff.reapers_toll.up`
  + `actions.voidscarred_out+=/reapers_toll`

