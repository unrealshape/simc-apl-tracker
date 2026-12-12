# APL Changelog – 2026-12-12

Generated: 2026-12-12 17:56 UTC

## Druid

### Guardian
File: `apl/default/druid/guardian.simc`

Changes:
  + `actions+=/call_action_list,name=racial`
  - `actions.bear+=/ironfur,use_off_gcd=1,if=rage>=80&!talent.killing_blow.enabled&buff.answered_calling.up`
  - `actions.bear+=/ironfur,use_off_gcd=1,if=(!buff.ironfur.up|buff.bs_inc.up)&!buff.answered_calling.up&talent.killing_blow.enabled&!buff.ravage.up&!buff.dream_conduit.up`
  - `actions.bear+=/ironfur,use_off_gcd=1,if=(!buff.ironfur.up|buff.bs_inc.up)&rage>=80&buff.answered_calling.up&talent.killing_blow.enabled&!buff.ravage.up&!buff.dream_conduit.up`
  + `actions.bear+=/ironfur,use_off_gcd=1,if=(!buff.ironfur.up&rage>=40|rage>=80)&!talent.killing_blow.enabled&buff.answered_calling.up`
  + `actions.bear+=/ironfur,use_off_gcd=1,if=(!buff.ironfur.up&rage>=40|buff.bs_inc.up&rage>=40)&!buff.answered_calling.up&talent.killing_blow.enabled&!buff.ravage.up&!buff.dream_conduit.up`
  + `actions.bear+=/ironfur,use_off_gcd=1,if=(!buff.ironfur.up&rage>=40|buff.bs_inc.up&rage>=100)&buff.answered_calling.up&talent.killing_blow.enabled&!buff.ravage.up`
  + `actions.bear+=/thrash,if=buff.sundering_roar.up&(dot.thrash.stack<10&talent.flashing_claws.rank=2|dot.thrash.stack<9&talent.flashing_claws.rank=1|dot.thrash.stack<8&!talent.flashing_claws.enabled)`
  - `actions.cooldowns=blood_fury`
  - `actions.cooldowns+=/berserking`
  - `actions.cooldowns+=/fireblood`
  - `actions.cooldowns+=/ancestral_call`
  - `actions.cooldowns+=/bristling_fur,if=!target.cooldown.pause_action.remains&cooldown.mangle.remains&cooldown.thrash.remains&(rage<60&talent.killing_blow.enabled|rage<40&!talent.killing_blow.enabled)&!buff.ravage.up`
  + `actions.cooldowns=bristling_fur,if=!target.cooldown.pause_action.remains&cooldown.mangle.remains&cooldown.thrash.remains&(rage<60&talent.killing_blow.enabled|rage<40&!talent.killing_blow.enabled)&!buff.ravage.up`
  - `actions.cooldowns+=/berserk,if=(!cooldown.heart_of_the_wild.up&(talent.heart_of_the_wild.enabled)|!talent.ravage.enabled|!talent.heart_of_the_wild.enabled)&(!cooldown.thrash.up|(buff.cat_form.up&!talent.convoke_the_spirits.enabled))&(!raid_event.adds.up|raid_event.adds.remains>=15)`
  - `actions.cooldowns+=/wild_guardian,if=!buff.answered_calling.up&buff.lunar_beam.up`
  + `actions.cooldowns+=/berserk,if=!cooldown.thrash.up&((fight_style.dungeonroute&raid_event.pull.remains>=15)|(!fight_style.dungeonroute&(!raid_event.adds.up|raid_event.adds.remains>=15)))`
  + `actions.cooldowns+=/wild_guardian,if=!buff.answered_calling.up&(buff.lunar_beam.up|!talent.fount_of_strength.enabled)`
  + `actions.cooldowns+=/frenzied_regeneration,use_off_gcd=1,if=buff.bear_form.up&health.pct<60&!dot.frenzied_regeneration.ticking`
  + `actions.cooldowns+=/survival_instincts,use_off_gcd=1,if=buff.bear_form.up&health.pct<35&!buff.survival_instincts.up`
  - `actions.items=potion,if=buff.lunar_beam.up`
  + `actions.items=potion,if=!potion.liquid_luster&buff.bs_inc.remains>=20`
  + `actions.items+=/potion,if=potion.liquid_luster&(cooldown.bs_inc.remains<=10|buff.bs_inc.remains>=20)&(!raid_event.adds.up|raid_event.adds.remains>=30)`
  + `actions.racial=blood_fury`
  + `actions.racial+=/berserking`
  + `actions.racial+=/fireblood`
  + `actions.racial+=/ancestral_call`

