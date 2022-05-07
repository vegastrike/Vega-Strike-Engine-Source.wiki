# All Known Config Settings

| Section  | Subsection | Setting Name                         | AKA                           | Data Type      | Default Value                           |
|:-------- |:---------- |:------------------------------------ | ----------------------------- |:-------------- | --------------------------------------- |
| graphics | hud        | min_lock_box_size                    | absolute_minimum              | float          | 0.001F                                  |
| graphics | hud        | MaxMissileBracketSize                | start_reticle                 | float          | 2.05F                                   |
| graphics | hud        | MinMissileBracketSize                | end_reticle                   | float          | 1.05F                                   |
| graphics | hud        | RotatingBracketSize                  | bracket_size                  | float          | 0.58F                                   |
| graphics | hud        | RotatingBracketInner                 | bracket_inner_or_outer        | bool           | true                                    |
| graphics | hud        | RotatingBracketWidth                 | bracket_width                 | float          | 0.1F                                    |
| graphics | hud        | LockConfirmLineLength                | lock_line                     | float          | 1.5F                                    |
| graphics | hud        | DiamondSize                          | diamond_size                  | float          | 2.05F                                   |
| graphics | hud        | DiamondRotationSpeed                 | theta_speed                   | float          | 1.0F                                    |
| AI       |            | HullPercentForComm                   | hull_percent_for_comm         | float          | 0.75F                                   |
| AI       |            | ShieldDamageAnger                    | shield_damage_anger           | int32_t        | 1                                       |
| AI       |            | HullDamageAnger                      | hull_damage_anger             | int32_t        | 10                                      |
| AI       |            | assist_friend_in_need                | assist_ally_in_need           | bool           | true                                    |
| physics  |            | nebula_shield_recharge               | nebula_shields                | float          | 0.5F                                    |
| physics  |            | no_damage_to_docked_ships            | no_dock_damage                | bool           | true                                    |
| physics  |            | difficulty_based_enemy_damage        | apply_difficulty_enemy_damage | bool           | true                                    |
| physics  |            | eject_cargo_percent                  | cargo_eject_percent           | float          | 1.0F                                    |
| physics  |            | max_dumped_cargo                     | max_dump_cargo                | uint32_t       | 15U                                     |
| physics  |            | autoeject_percent                    | auto_eject_percent            | float          | 0.5F                                    |
| physics  |            | player_autoeject                     |                               | bool           | true                                    |
| physics  |            | system_damage_on_armor               |                               | bool           | false                                   |
| physics  |            | indiscriminate_system_destruction    | system_failure                | float          | 0.25F                                   |
| graphics | hud        | switchToTargetModeOnKey              |                               | bool           | true                                    |
| graphics | hud        | projectile_means_missile             |                               | bool           | false                                   |
| graphics | hud        | AsteroidsNearMessage                 |                               | escaped_string | `"#ff0000Asteroids Near#000000"`        |
| graphics | hud        | PlanetNearMessage                    |                               | escaped_string | `"#ff0000Planetary Hazard Near#000000"` |
| graphics | hud        | EnemyNearMessage                     |                               | escaped_string | `"#ff0000Enemy Near#000000"`            |
| graphics | hud        | StarshipNearMessage                  |                               | escaped_string | `"#ff0000Starship Near#000000"`         |
| graphics | hud        | AlreadyNearMessage                   |                               | escaped_string | `"#ff0000Already Near#000000"`          |
| graphics | hud        | radar_search_extra_radius            | unitRad                       | float          | 1000.0F                                 |
| graphics | hud        | drawAllTargetBoxes                   | draw_all_boxes                | bool           | false                                   |
| graphics | hud        | drawLineToTarget                     | draw_line_to_target           | bool           | false                                   |
| graphics | hud        | drawLineToTargetsTarget              | draw_line_to_targets_target   | bool           | false                                   |
| graphics | hud        | drawLineToITTS                       | draw_line_to_itts             | bool           | false                                   |
| graphics | hud        | drawAlwaysITTS                       | always_itts                   | bool           | false                                   |
| graphics | hud        | radarType                            | radar_type                    | string         | `"WC"`                                  |
| graphics | hud        | invert_friendly_shields              |                               | bool           | false                                   |
| graphics | hud        | invert_view_shields                  |                               | bool           | false                                   |
| graphics | hud        | gun_list_columns                     | weaponcolumns                 | int32_t        | 1                                       |
| graphics | hud        | print_request_docking                | print_docking                 | bool           | true                                    |
| graphics | hud        | scale_relationship_color             | scale_rel_color               | float          | 10.0F                                   |
| graphics | hud        | radarRange                           | computer.default_max_range    | float          |                                         |
| graphics | hud        | display_warp_energy_if_no_jump_drive | warpifnojump                  | bool           | true                                    |
| graphics | hud        | display_relative_velocity            | use_relative_velocity         | bool           | true                                    |
| graphics |            | draw_heading_marker                  | drawHeadingMarker             | bool           | false                                   |
| graphics | hud        | draw_star_direction                  | draw_star_destination_arrow   | bool           | true                                    |
| graphics | hud        | DrawTargettingBoxes                  | draw_any_boxes                | bool           | true                                    |
| graphics | hud        | DrawTargettingBoxesInside            | draw_boxes_inside_only        | bool           | true                                    |
| graphics | hud        | crosshairs_on_chasecam               |                               | bool           | false                                   |
| graphics | hud        | crosshairs_on_padlock                |                               | bool           | false                                   |
| graphics | (hud)      | draw_rendered_crosshairs             | drawCrosshairs                | bool           | true                                    |
| graphics | hud        | debug_position                       |                               | bool           | false                                   |
| graphics | hud        | draw_arrow_to_target                 | drawarrow                     | bool           | true                                    |
| graphics | hud        | draw_arrow_on_pancam                 | drawarrow_on_pancam           | bool           | false                                   |
| graphics | hud        | draw_arrow_on_pantgt                 | drawarrow_on_pantgt           | bool           | false                                   |
| graphics | hud        | draw_arrow_on_chasecam               | drawarrow_on_chasecam         | bool           | true                                    |
| graphics | hud        | PadlockViewLag                       |                               | float          | 1.5F                                    |
| graphics | hud        | PadlockViewLagFixZone                | PadlockViewLag_fix            | float          | 0.0872F                                 |
| graphics | hud        | draw_unit_on_chasecam                |                               | bool           | true                                    |
| graphics | hud        | min_target_box_size                  |                               | float          | 0.01F                                   |
| graphics | hud        | DiamondLineThickness                 | diamondthick                  | float          | 1.0F                                    |
| graphics | hud        | LockCenterCrosshair                  | center                        | bool           | false                                   |
| graphics | hud        | text_background_alpha                | background_alpha              | float          | 0.0625F                                 |