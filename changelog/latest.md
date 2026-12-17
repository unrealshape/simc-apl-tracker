# APL Changelog – 2026-12-17

Generated: 2026-12-17 09:32 UTC

## Warlock

### Affliction
File: `apl/assisted_combat/warlock/affliction.simc`

Changes:
  - `actions.assisted_combat+=/infernal_bolt,if=buff.nightfall.stack>=2`
  + `actions.assisted_combat+=/malefic_grasp,if=buff.nightfall.stack>=2`
  + `actions.assisted_combat+=/drain_soul,if=buff.nightfall.stack>=2`
  - `actions.assisted_combat+=/infernal_bolt,if=buff.nightfall.up&buff.nightfall.remains<=3`
  + `actions.assisted_combat+=/malefic_grasp,if=buff.nightfall.up&buff.nightfall.remains<=3`
  + `actions.assisted_combat+=/drain_soul,if=buff.nightfall.up&buff.nightfall.remains<=3`
  - `actions.assisted_combat+=/infernal_bolt,cooldown_allow_casting_success=1`
  + `actions.assisted_combat+=/malefic_grasp,cooldown_allow_casting_success=1`
  + `actions.assisted_combat+=/drain_soul,cooldown_allow_casting_success=1`
  - `actions.assisted_combat+=/infernal_bolt`
  + `actions.assisted_combat+=/malefic_grasp`
  + `actions.assisted_combat+=/drain_soul`

### Affliction
File: `apl/default/warlock/affliction.simc`

Changes:
  - `actions.HC_st+=/dark_harvest,if=execute_time<(dot.agony.remains<?dot.corruption.remains)`
  + `actions.HC_st+=/dark_harvest,if=execute_time<(dot.agony.remains<?dot.wither.remains)`

### Demonology
File: `apl/default/warlock/demonology.simc`

Changes:
  - `actions.diabolist+=/implosion,if=buff.wild_imps.stack>=6&(active_enemies>2|talent.to_hell_and_back.enabled)`
  + `actions.diabolist+=/implosion,if=available_imps>=6&(active_enemies>2|talent.to_hell_and_back.enabled)`
  - `actions.soulharvest+=/implosion,if=buff.wild_imps.stack>=6&(active_enemies>2|talent.to_hell_and_back.enabled)`
  + `actions.soulharvest+=/implosion,if=available_imps>=6&(active_enemies>2|talent.to_hell_and_back.enabled)`

