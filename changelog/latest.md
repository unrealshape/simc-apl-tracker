# APL Changelog – 2026-12-22

Generated: 2026-12-22 09:59 UTC

## Druid

### Guardian
File: `apl/default/druid/guardian.simc`

Changes:
  + `actions.bear+=/rip,if=buff.cat_form.up&buff.feline_potential.up&active_enemies<=2&refreshable`
  + `actions.bear+=/ferocious_bite,if=buff.cat_form.up&buff.feline_potential.up`
  - `actions.bear+=/ironfur,use_off_gcd=1,if=buff.gory_fur_ironfur.up`
  - `actions.bear+=/ironfur,use_off_gcd=1,if=rage>=40&!talent.killing_blow.enabled&!buff.answered_calling.up&!buff.dream_conduit.up`
  - `actions.bear+=/ironfur,use_off_gcd=1,if=(!buff.ironfur.up&rage>=40|rage>=80)&!talent.killing_blow.enabled&buff.answered_calling.up`
  - `actions.bear+=/ironfur,use_off_gcd=1,if=(!buff.ironfur.up&rage>=40|buff.bs_inc.up&rage>=40)&!buff.answered_calling.up&talent.killing_blow.enabled&!buff.ravage.up&!buff.dream_conduit.up`
  - `actions.bear+=/ironfur,use_off_gcd=1,if=(!buff.ironfur.up&rage>=40|buff.bs_inc.up&rage>=100)&buff.answered_calling.up&talent.killing_blow.enabled&!buff.ravage.up`
  - `actions.bear+=/thrash,target_if=refreshable|(dot.thrash.stack<5&talent.flashing_claws.rank=2|dot.thrash.stack<4&talent.flashing_claws.rank=1|dot.thrash.stack<3&!talent.flashing_claws.enabled)`
  - `actions.bear+=/thrash,if=buff.sundering_roar.up&(dot.thrash.stack<10&talent.flashing_claws.rank=2|dot.thrash.stack<9&talent.flashing_claws.rank=1|dot.thrash.stack<8&!talent.flashing_claws.enabled)`
  - `actions.bear+=/mangle,if=buff.answered_calling.up&(active_enemies=1|(buff.bs_inc.up&active_enemies=3))&talent.fount_of_strength.enabled`
  + `actions.bear+=/ironfur,use_off_gcd=1,if=!buff.ironfur.up|rage.deficit<=15|buff.gory_fur_ironfur.up`
  + `actions.bear+=/ironfur,use_off_gcd=1,if=!buff.answered_calling.up&(!talent.killing_blow.enabled|buff.bs_inc.up)&!buff.dream_conduit.up&!buff.ravage.up`
  + `actions.bear+=/thrash,target_if=refreshable|dot.thrash.stack<3+talent.flashing_claws.rank`
  + `actions.bear+=/thrash,if=buff.sundering_roar.up&dot.thrash.stack<8+talent.flashing_claws.rank`
  + `actions.bear+=/mangle,if=buff.answered_calling.up&(active_enemies=1|(buff.bs_inc.up&active_enemies<=3))&talent.strike_for_the_heart.enabled`
  - `actions.bear+=/maul,if=buff.dream_conduit.up&!talent.fount_of_strength.enabled&!buff.answered_calling.up`
  - `actions.bear+=/maul,if=rage>=55&talent.killing_blow.enabled&!buff.answered_calling.up`
  - `actions.bear+=/maul,if=rage>=80&talent.killing_blow.enabled&buff.answered_calling.up`
  - `actions.bear+=/maul,if=buff.gory_fur_maul.up&talent.raze.enabled`
  - `actions.bear+=/maul,if=buff.gory_fur_maul.up&!talent.raze.enabled&active_enemies<3`
  - `actions.bear+=/thrash,if=active_enemies>=3&talent.fount_of_strength.enabled`
  - `actions.bear+=/mangle,if=dot.red_moon.ticking|(buff.gorestained_claws.up|buff.answered_calling.up)&talent.fount_of_strength.enabled`
  + `actions.bear+=/mangle,if=dot.red_moon.ticking&active_enemies=1`
  + `actions.bear+=/maul,max_rage=1,if=buff.ravage.up|(buff.dream_conduit.up&!buff.answered_calling.up)`
  + `actions.bear+=/mangle,if=dot.red_moon.ticking`
  + `actions.bear+=/maul,max_rage=1,if=(!buff.answered_calling.up|buff.gory_fur_maul.up)&(talent.raze.enabled|active_enemies<=2)`
  + `actions.bear+=/maul,max_rage=1,if=buff.answered_calling.up&rage.deficit<=20&talent.killing_blow.enabled&(talent.raze.enabled|active_enemies<=2)`
  + `actions.bear+=/thrash,if=active_enemies>=3&(buff.answered_calling.up|!buff.bs_inc.up)`
  - `actions.bear+=/call_action_list,name=feline_potential`
  - `actions.bear+=/red_moon,if=cooldown.mangle.up&!dot.red_moon.ticking&(!talent.convoke_the_spirits.enabled|talent.convoke_the_spirits.enabled&cooldown.convoke_the_spirits.remains>=5)`
  - `actions.bear+=/maul,if=!buff.ravage.up&rage>=90&talent.fount_of_strength.enabled&!talent.raze.enabled`
  - `actions.bear+=/mangle,if=buff.bs_inc.up|talent.red_moon.enabled&(cooldown.red_moon.remains>3&(((rage<88)&!talent.fount_of_strength.enabled)|((rage<83)&!talent.fount_of_strength.enabled&talent.soul_of_the_forest.enabled)|((rage<108)&talent.fount_of_strength.enabled)|((rage<103)&talent.fount_of_strength.enabled&talent.soul_of_the_forest.enabled)))`
  - `actions.bear+=/mangle,if=!talent.red_moon.enabled&(((rage<88)&!talent.fount_of_strength.enabled)|((rage<83)&!talent.fount_of_strength.enabled&talent.soul_of_the_forest.enabled)|((rage<108)&talent.fount_of_strength.enabled)|((rage<103)&talent.fount_of_strength.enabled&talent.soul_of_the_forest.enabled))`
  + `actions.bear+=/red_moon,if=!dot.red_moon.ticking&(!talent.convoke_the_spirits.enabled|talent.convoke_the_spirits.enabled&cooldown.convoke_the_spirits.remains>=5)`
  + `actions.bear+=/mangle,if=active_enemies=1|(buff.bs_inc.up&active_enemies<=3)`
  - `actions.bear+=/moonfire,if=talent.lunation.enabled&buff.bear_form.up&!talent.red_moon.enabled&(buff.galactic_guardian.up|active_enemies<3|refreshable)`
  - `actions.bear+=/swipe_bear,if=!talent.lunation.enabled|(talent.lunation.enabled&talent.red_moon.enabled)|talent.lunation.enabled&active_enemies>3`
  + `actions.bear+=/mangle`
  + `actions.bear+=/maul,max_rage=1,if=talent.raze.enabled|active_enemies<=2`
  + `actions.bear+=/moonfire,cycle_targets=1,if=hero_tree.elunes_chosen&!talent.red_moon.enabled&!buff.bs_inc.up&active_enemies>=2&!dot.moonfire.ticking`
  + `actions.bear+=/moonfire,if=hero_tree.elunes_chosen&buff.bear_form.up&!talent.red_moon.enabled&(buff.galactic_guardian.up|active_enemies<3|refreshable)`
  + `actions.bear+=/swipe_bear,if=!hero_tree.elunes_chosen|talent.red_moon.enabled|active_enemies>3`
  - `actions.cooldowns+=/berserk,if=!cooldown.thrash.up&((fight_style.dungeonroute&raid_event.pull.remains>=15)|(!fight_style.dungeonroute&(!raid_event.adds.up|raid_event.adds.remains>=15)))`
  + `actions.cooldowns+=/berserk,if=!cooldown.thrash.up&((fight_style.dungeonroute&raid_event.pull.remains>=15)|(!fight_style.dungeonroute&(raid_event.adds.remains>=15|!raid_event.adds.up&active_enemies>0)))`
  - `actions.feline_potential=ferocious_bite,if=(buff.cat_form.up&buff.feline_potential.up&buff.bs_inc.up&!dot.rip.refreshable)`
  - `actions.feline_potential+=/rake,if=!buff.cat_form.up&talent.fluid_form.enabled&buff.feline_potential_counter.stack=6&talent.wildpower_surge.enabled&active_enemies<=2`
  - `actions.feline_potential+=/rip,if=(buff.cat_form.up&buff.feline_potential.up)&active_enemies<=2`
  - `actions.feline_potential+=/mangle,if=((buff.bs_inc.up&buff.feline_potential_counter.stack<6&talent.wildpower_surge.enabled))`
  - `actions.feline_potential+=/shred,if=(buff.feline_potential_counter.stack=6&!buff.cat_form.up&!dot.rake.refreshable&talent.fluid_form.enabled)`
  - `actions.feline_potential+=/rake,if=(buff.feline_potential_counter.stack=6&!buff.cat_form.up&talent.fluid_form.enabled)`
  ... and 4 more changes

