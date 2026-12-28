# APL Changelog – 2026-12-28

Generated: 2026-12-28 11:06 UTC

## Druid

### Guardian
File: `apl/default/druid/guardian.simc`

Changes:
  - `actions.precombat+=/bear_form,if=buff.bear_form.down&!talent.heart_of_the_wild.enabled`
  - `actions.precombat+=/cat_form,if=buff.bear_form.down&talent.heart_of_the_wild.enabled`
  - `actions.precombat+=/variable,name=trinket_sync_slot,value=1,if=trinket.1.has_cooldown&trinket.1.has_stat.any_dps&(!trinket.2.has_stat.any_dps|trinket.1.cooldown.duration>=trinket.2.cooldown.duration)|!trinket.2.has_cooldown`
  - `actions.precombat+=/variable,name=trinket_sync_slot,value=2,if=trinket.2.has_cooldown&trinket.2.has_stat.any_dps&(!trinket.1.has_stat.any_dps|trinket.2.cooldown.duration>trinket.1.cooldown.duration)|!trinket.1.has_cooldown`
  + `actions.precombat+=/bear_form,if=!talent.heart_of_the_wild`
  + `actions.precombat+=/cat_form,if=buff.bear_form.down&talent.heart_of_the_wild`
  + `actions.precombat+=/variable,name=sync_slot,value=1,if=trinket.1.has_use_buff&(!trinket.2.has_use_buff|trinket.1.cooldown.duration>=trinket.2.cooldown.duration)`
  + `actions.precombat+=/variable,name=sync_slot,value=2,if=trinket.2.has_use_buff&!variable.sync_slot`
  + `actions+=/call_action_list,name=variables`
  - `actions.bear=bear_form,if=!buff.bear_form.up&!buff.feline_potential.up&!talent.fluid_form.enabled`
  - `actions.bear+=/rip,if=buff.cat_form.up&buff.feline_potential.up&active_enemies<=2&refreshable`
  - `actions.bear+=/ferocious_bite,if=buff.cat_form.up&buff.feline_potential.up`
  + `actions.bear=bear_form,if=!buff.feline_potential.up&!talent.fluid_form`
  + `actions.bear+=/rip,if=buff.feline_potential.up&active_enemies<=2&refreshable`
  + `actions.bear+=/ferocious_bite,if=buff.feline_potential.up`
  - `actions.bear+=/ironfur,use_off_gcd=1,if=!buff.answered_calling.up&(!talent.killing_blow.enabled|buff.bs_inc.up)&!buff.dream_conduit.up&!buff.ravage.up`
  + `actions.bear+=/ironfur,use_off_gcd=1,if=buff.ravage.down&buff.dream_conduit.down&buff.answered_calling.down&(!talent.killing_blow|buff.bs_inc.up)`
  - `actions.bear+=/mangle,if=buff.answered_calling.up&(active_enemies=1|(buff.bs_inc.up&active_enemies<=3))&talent.strike_for_the_heart.enabled`
  - `actions.bear+=/thrash,if=talent.lunar_calling.enabled|set_bonus.midnight_season_2_4pc&(active_enemies>1|buff.answered_calling.up)`
  + `actions.bear+=/mangle,if=variable.mangle_first&talent.strike_for_the_heart&buff.answered_calling.up&(active_enemies>1|!talent.red_moon|cooldown.red_moon.remains>=cooldown.mangle.duration)`
  + `actions.bear+=/thrash,if=talent.lunar_calling|set_bonus.midnight_season_2_4pc&(active_enemies>1|buff.answered_calling.up)`
  - `actions.bear+=/maul,max_rage=1,if=buff.ravage.up|(buff.dream_conduit.up&!buff.answered_calling.up)`
  + `actions.bear+=/maul,max_rage=1,if=buff.ravage.up|buff.dream_conduit.up&buff.answered_calling_summon.down`
  - `actions.bear+=/maul,max_rage=1,if=(!buff.answered_calling.up|buff.gory_fur_maul.up)&(talent.raze.enabled|active_enemies<=2)`
  - `actions.bear+=/maul,max_rage=1,if=buff.answered_calling.up&rage.deficit<=20&talent.killing_blow.enabled&(talent.raze.enabled|active_enemies<=2)`
  - `actions.bear+=/thrash,if=active_enemies>=3&(buff.answered_calling.up|!buff.bs_inc.up)`
  + `actions.bear+=/maul,max_rage=1,if=talent.raze&(buff.answered_calling.down|buff.gory_fur_maul.up)`
  + `actions.bear+=/maul,max_rage=1,if=active_enemies<=2&buff.answered_calling.down&(!talent.killing_blow|buff.gory_fur_maul.up)`
  + `actions.bear+=/maul,max_rage=1,if=variable.maul_allowed&talent.killing_blow&rage.deficit<=20`
  + `actions.bear+=/thrash,if=active_enemies>=3&(buff.answered_calling.up|buff.bs_inc.down)`
  - `actions.bear+=/red_moon,if=!dot.red_moon.ticking&(!talent.convoke_the_spirits.enabled|talent.convoke_the_spirits.enabled&cooldown.convoke_the_spirits.remains>=5)`
  - `actions.bear+=/mangle,if=active_enemies=1|(buff.bs_inc.up&active_enemies<=3)`
  + `actions.bear+=/red_moon,if=!dot.red_moon.ticking&(!talent.convoke_the_spirits|cooldown.convoke_the_spirits.remains>=5)`
  + `actions.bear+=/mangle,if=variable.mangle_first`
  - `actions.bear+=/maul,max_rage=1,if=talent.raze.enabled|active_enemies<=2`
  - `actions.bear+=/moonfire,cycle_targets=1,if=hero_tree.elunes_chosen&!talent.red_moon.enabled&!buff.bs_inc.up&active_enemies>=2&!dot.moonfire.ticking`
  - `actions.bear+=/moonfire,if=hero_tree.elunes_chosen&buff.bear_form.up&!talent.red_moon.enabled&(buff.galactic_guardian.up|active_enemies<3|refreshable)`
  - `actions.bear+=/swipe_bear,if=!hero_tree.elunes_chosen|talent.red_moon.enabled|active_enemies>3`
  + `actions.bear+=/maul,max_rage=1,if=variable.maul_allowed`
  + `actions.bear+=/moonfire,cycle_targets=1,if=hero_tree.elunes_chosen&!talent.red_moon&!buff.bs_inc.up&active_enemies>=2&!dot.moonfire.ticking`
  + `actions.bear+=/moonfire,if=hero_tree.elunes_chosen&buff.bear_form.up&!talent.red_moon&(buff.galactic_guardian.up|active_enemies<3|refreshable)`
  + `actions.bear+=/moonfire,if=hero_tree.druid_of_the_claw&buff.galactic_guardian.up&!talent.red_moon`
  + `actions.bear+=/swipe_bear,if=!hero_tree.elunes_chosen|talent.red_moon|active_enemies>3`
  - `actions.cooldowns=bristling_fur,if=!target.cooldown.pause_action.remains&cooldown.mangle.remains&cooldown.thrash.remains&(rage<60&talent.killing_blow.enabled|rage<40&!talent.killing_blow.enabled)&!buff.ravage.up`
  + `actions.cooldowns=bristling_fur,if=!target.cooldown.pause_action.remains&cooldown.mangle.remains&cooldown.thrash.remains&(rage<40|rage<60&talent.killing_blow)&!buff.ravage.up`
  - `actions.cooldowns+=/heart_of_the_wild,if=(active_enemies<=5&talent.moonkin_form.enabled&buff.cat_form.up|!talent.moonkin_form.enabled&buff.cat_form.up)|buff.moonkin_form.up&active_enemies>=6&talent.moonkin_form.enabled`
  + `actions.cooldowns+=/heart_of_the_wild,if=buff.cat_form.up&(active_enemies<=5|!talent.moonkin_form)|buff.moonkin_form.up&active_enemies>=6&talent.moonkin_form`
  - `actions.cooldowns+=/sundering_roar,if=(dot.thrash.stack>4&talent.flashing_claws.rank=2|dot.thrash.stack>3&talent.flashing_claws.rank=1|dot.thrash.stack>2&!talent.flashing_claws.enabled)&!cooldown.thrash.up`
  - `actions.cooldowns+=/berserk,if=!cooldown.thrash.up&((fight_style.dungeonroute&raid_event.pull.remains>=15)|(!fight_style.dungeonroute&(raid_event.adds.remains>=15|!raid_event.adds.up&active_enemies>0)))`
  - `actions.cooldowns+=/wild_guardian,if=!buff.answered_calling.up&(buff.lunar_beam.up|!talent.fount_of_strength.enabled)`
  ... and 17 more changes

