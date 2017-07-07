## Targets
- mob (the mob the event relates to, if any)
- player (the player the event relates to, if any)
- world (the world the event occured in)
- every_player (every player on the server)
- every_world (every world/dimension in the game)
- block (the block the event relates to, if any)
- attacker (the attacking mob, for damage-related events)
- sender (the sender of the message/command)
- target_dimension (the dimension the mob is traveling to, for the dimension_travel event)
- tamer (the mob taming the target, for the animal_tame event)

## Target filters
### For mob targets
- type
- name
- id
- held_item
- active_potion
- active_hand
### For world targets
- time
- difficulty
- gamemode
- id
### For block targets
- name
### For player targets
- min_xp_level
- max_xp_level
- min_xp
- max_xp
- min_total_xp
- max_total_xp
- min_food_level
- max_food_level
- min_saturation
- max_saturation

If no matching targets are found, the action is not executed.