| Section  | Subsection | Setting Name                      | AKA                           | Data Type      | Default Value                           |
|:-------- |:---------- |:--------------------------------- | ----------------------------- |:-------------- | --------------------------------------- |
| graphics | hud        | min_lock_box_size                 | absolute_minimum              | float          | 0.001F                                  |
| graphics | hud        | MaxMissileBracketSize             | start_reticle                 | float          | 2.05F                                   |
| graphics | hud        | MinMissileBracketSize             | end_reticle                   | float          | 1.05F                                   |
| graphics | hud        | RotatingBracketSize               | bracket_size                  | float          | 0.58F                                   |
| graphics | hud        | RotatingBracketInner              | bracket_inner_or_outer        | boolean        | true                                    |
| graphics | hud        | RotatingBracketWidth              | bracket_width                 | float          | 0.1F                                    |
| graphics | hud        | LockConfirmLineLength             | lock_line                     | float          | 1.5F                                    |
| graphics | hud        | DiamondSize                       | diamond_size                  | float          | 2.05F                                   |
| graphics | hud        | DiamondRotationSpeed              | theta_speed                   | float          | 1.0F                                    |
| AI       |            | HullPercentForComm                | hull_percent_for_comm         | float          | 0.75F                                   |
| AI       |            | ShieldDamageAnger                 | shield_damage_anger           | int32_t        | 1                                       |
| AI       |            | HullDamageAnger                   | hull_damage_anger             | int32_t        | 10                                      |
| AI       |            | assist_friend_in_need             | assist_ally_in_need           | boolean        | true                                    |
| physics  |            | nebula_shield_recharge            | nebula_shields                | float          | 0.5F                                    |
| physics  |            | no_damage_to_docked_ships         | no_dock_damage                | boolean        | true                                    |
| physics  |            | difficulty_based_enemy_damage     | apply_difficulty_enemy_damage | boolean        | true                                    |
| physics  |            | eject_cargo_percent               | cargo_eject_percent           | float          | 1.0F                                    |
| physics  |            | max_dumped_cargo                  | max_dump_cargo                | uint32_t       | 15                                      |
| physics  |            | autoeject_percent                 | auto_eject_percent            | float          | 0.5F                                    |
| physics  |            | player_autoeject                  |                               | boolean        | true                                    |
| physics  |            | system_damage_on_armor            |                               | boolean        | false                                   |
| physics  |            | indiscriminate_system_destruction | system_failure                | float          | 0.25F                                   |
| graphics | hud        | switchToTargetModeOnKey           |                               | boolean        | true                                    |
| graphics | hud        | projectile_means_missile          |                               | boolean        | false                                   |
| graphics | hud        | AsteroidsNearMessage              |                               | escaped_string | `"#ff0000Asteroids Near#000000"`        |
| graphics | hud        | PlanetNearMessage                 |                               | escaped_string | `"#ff0000Planetary Hazard Near#000000"` |