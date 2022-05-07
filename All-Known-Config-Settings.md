| Section  | Subsection | Setting Name                         | AKA                           | Data Type      | Default Value                                 |
|:-------- |:---------- |:------------------------------------ | ----------------------------- |:-------------- | --------------------------------------------- |
| graphics | hud        | min_lock_box_size                    | absolute_minimum              | float          | 0.001F                                        |
| graphics | hud        | MaxMissileBracketSize                | start_reticle                 | float          | 2.05F                                         |
| graphics | hud        | MinMissileBracketSize                | end_reticle                   | float          | 1.05F                                         |
| graphics | hud        | RotatingBracketSize                  | bracket_size                  | float          | 0.58F                                         |
| graphics | hud        | RotatingBracketInner                 | bracket_inner_or_outer        | bool           | true                                          |
| graphics | hud        | RotatingBracketWidth                 | bracket_width                 | float          | 0.1F                                          |
| graphics | hud        | LockConfirmLineLength                | lock_line                     | float          | 1.5F                                          |
| graphics | hud        | DiamondSize                          | diamond_size                  | float          | 2.05F                                         |
| graphics | hud        | DiamondRotationSpeed                 | theta_speed                   | float          | 1.0F                                          |
| AI       |            | HullPercentForComm                   | hull_percent_for_comm         | float          | 0.75F                                         |
| AI       |            | ShieldDamageAnger                    | shield_damage_anger           | int32_t        | 1                                             |
| AI       |            | HullDamageAnger                      | hull_damage_anger             | int32_t        | 10                                            |
| AI       |            | assist_friend_in_need                | assist_ally_in_need           | bool           | true                                          |
| physics  |            | nebula_shield_recharge               | nebula_shields                | float          | 0.5F                                          |
| physics  |            | no_damage_to_docked_ships            | no_dock_damage                | bool           | true                                          |
| physics  |            | difficulty_based_enemy_damage        | apply_difficulty_enemy_damage | bool           | true                                          |
| physics  |            | eject_cargo_percent                  | cargo_eject_percent           | float          | 1.0F                                          |
| physics  |            | max_dumped_cargo                     | max_dump_cargo                | uint32_t       | 15U                                           |
| physics  |            | autoeject_percent                    | auto_eject_percent            | float          | 0.5F                                          |
| physics  |            | player_autoeject                     |                               | bool           | true                                          |
| physics  |            | system_damage_on_armor               |                               | bool           | false                                         |
| physics  |            | indiscriminate_system_destruction    | system_failure                | float          | 0.25F                                         |
| graphics | hud        | switchToTargetModeOnKey              |                               | bool           | true                                          |
| graphics | hud        | projectile_means_missile             |                               | bool           | false                                         |
| graphics | hud        | AsteroidsNearMessage                 |                               | escaped_string | `"#ff0000Asteroids Near#000000"`              |
| graphics | hud        | PlanetNearMessage                    |                               | escaped_string | `"#ff0000Planetary Hazard Near#000000"`       |
| graphics | hud        | EnemyNearMessage                     |                               | escaped_string | `"#ff0000Enemy Near#000000"`                  |
| graphics | hud        | StarshipNearMessage                  |                               | escaped_string | `"#ff0000Starship Near#000000"`               |
| graphics | hud        | AlreadyNearMessage                   |                               | escaped_string | `"#ff0000Already Near#000000"`                |
| graphics | hud        | radar_search_extra_radius            | unitRad, maxUnitRadius        | float          | 1000.0F                                       |
| graphics | hud        | drawAllTargetBoxes                   | draw_all_boxes                | bool           | false                                         |
| graphics | hud        | drawLineToTarget                     | draw_line_to_target           | bool           | false                                         |
| graphics | hud        | drawLineToTargetsTarget              | draw_line_to_targets_target   | bool           | false                                         |
| graphics | hud        | drawLineToITTS                       | draw_line_to_itts             | bool           | false                                         |
| graphics | hud        | drawAlwaysITTS                       | always_itts                   | bool           | false                                         |
| graphics | hud        | radarType                            | radar_type                    | string         | `"WC"`                                        |
| graphics | hud        | invert_friendly_shields              |                               | bool           | false                                         |
| graphics | hud        | invert_view_shields                  |                               | bool           | false                                         |
| graphics | hud        | gun_list_columns                     | weaponcolumns                 | int32_t        | 1                                             |
| graphics | hud        | print_request_docking                | print_docking                 | bool           | true                                          |
| graphics | hud        | scale_relationship_color             | scale_rel_color               | float          | 10.0F                                         |
| graphics | hud        | radarRange                           | computer.default_max_range    | float          |                                               |
| graphics | hud        | display_warp_energy_if_no_jump_drive | warpifnojump                  | bool           | true                                          |
| graphics | hud        | display_relative_velocity            | use_relative_velocity         | bool           | true                                          |
| graphics |            | draw_heading_marker                  | drawHeadingMarker             | bool           | false                                         |
| graphics | hud        | draw_star_direction                  | draw_star_destination_arrow   | bool           | true                                          |
| graphics | hud        | DrawTargettingBoxes                  | draw_any_boxes                | bool           | true                                          |
| graphics | hud        | DrawTargettingBoxesInside            | draw_boxes_inside_only        | bool           | true                                          |
| graphics | hud        | crosshairs_on_chasecam               |                               | bool           | false                                         |
| graphics | hud        | crosshairs_on_padlock                |                               | bool           | false                                         |
| graphics | (hud)      | draw_rendered_crosshairs             | drawCrosshairs                | bool           | true                                          |
| graphics | hud        | debug_position                       |                               | bool           | false                                         |
| graphics | hud        | draw_arrow_to_target                 | drawarrow                     | bool           | true                                          |
| graphics | hud        | draw_arrow_on_pancam                 | drawarrow_on_pancam           | bool           | false                                         |
| graphics | hud        | draw_arrow_on_pantgt                 | drawarrow_on_pantgt           | bool           | false                                         |
| graphics | hud        | draw_arrow_on_chasecam               | drawarrow_on_chasecam         | bool           | true                                          |
| graphics | hud        | PadlockViewLag                       |                               | float          | 1.5F                                          |
| graphics | hud        | PadlockViewLagFixZone                | PadlockViewLag_fix            | float          | 0.0872F                                       |
| graphics | hud        | draw_unit_on_chasecam                |                               | bool           | true                                          |
| graphics | hud        | min_target_box_size                  |                               | float          | 0.01F                                         |
| graphics | hud        | DiamondLineThickness                 | diamondthick                  | float          | 1.0F                                          |
| graphics | hud        | LockCenterCrosshair                  | center                        | bool           | false                                         |
| graphics | hud        | text_background_alpha                | background_alpha              | float          | 0.0625F                                       |
| graphics | hud        | DrawTacticalTarget                   | drawtactarg                   | bool           | false                                         |
| graphics | hud        | TacTargetThickness                   |                               | float          | 1.0F                                          |
| graphics | hud        | TacTargetLength                      |                               | float          | 0.1F                                          |
| graphics | hud        | TacTargetFoci                        |                               | float          | 0.5F                                          |
| graphics | hud        | drawNavSymbol                        | draw_nav_symbol               | bool           | false                                         |
| graphics | hud        | ITTSUseAverageGunSpeed               | ITTS_averageguns              | bool           | true                                          |
| graphics | hud        | ITTSForLockable                      | ITTS_for_locks                | bool           | false                                         |
| graphics | hud        | ITTSForBeams                         | ITTS_for_beams                | bool           | false                                         |
| graphics | hud        | ITTSLineToMarkAlpha                  | line_to_itts_alpha            | float          | 0.1F                                          |
| graphics | hud        | drawNavSymbol                        | draw_nav_symbol               | bool           | false                                         |
| graphics | hud        | BoxLineThickness                     | box_thickness                 | float          | 1.0F                                          |
| graphics | hud        | DiamondLineThickness                 | diamond_thickness             | float          | 1.0F                                          |
| graphics | hud        | NavCrossLineThickness                | cross_thickness               | float          | 1.0F                                          |
| graphics | hud        | print_fg_sub_id                      | confignums                    | bool           | false                                         |
| graphics | hud        | print_fg_name                        | printfgname                   | bool           | true                                          |
| graphics | hud        | print_ship_type                      | printshiptype                 | bool           | true                                          |
| graphics | hud        | basename:basename                    | namecolonname                 | bool           | true                                          |
| graphics | hud        | armor_hull_size                      | middle_point                  | float          | 0.55F                                         |
| graphics | hud        | top_view                             |                               | bool           | false                                         |
| graphics | hud        | shield_vdu_fade                      | do_shield_fade                | bool           | true                                          |
| graphics | hud        | shield_vdu_thresh0                   | `shthresh[0]`                 | float          | (varies)                                      |
| graphics | hud        | shield_vdu_thresh1                   | `shthresh[1]`                 | float          | (varies)                                      |
| graphics | hud        | shield_vdu_thresh2                   | `shthresh[2]`                 | float          | (varies)                                      |
| graphics | hud        | invert_friendly_sprite               |                               | bool           | false                                         |
| graphics | hud        | invert_target_sprite                 |                               | bool           | false                                         |
| graphics | hud        | invert_target_shields                |                               | bool           | false                                         |
| graphics | hud        | out_of_cone_distance                 | out_of_cone_information       | bool           | false                                         |
| graphics | hud        | print_faction                        | printFac                      | bool           | true                                          |
| graphics | hud        | message_prefix                       |                               | escaped_string | `""`                                          |
| graphics | hud        | switch_back_from_comms               |                               | bool           | true                                          |
| graphics | hud        | manifest_heading                     |                               | escaped_string | `"Manifest\n"`                                |
| graphics | hud        | simple_manifest                      |                               | bool           | false                                         |
| graphics | hud        | draw_damage_sprite                   |                               | bool           | true                                          |
| graphics | hud        | damage_report_heading                |                               | escaped_string | `"#00ff00DAMAGE REPORT\n\n"`                  |
| graphics | hud        | not_included_in_damage_report        | non_repair_screen_cargo       | string         | `"plasteel_hull tungsten_hull isometal_hull"` |
| graphics | hud        | print_damage_percent                 | print_percent_working         | bool           | true                                          |
| graphics | hud        | draw_vdu_view_shields                | draw_vdu_target_info          | bool           | true                                          |
| graphics | hud        | draw_weapon_sprite                   | drawweapsprite                | bool           | false                                         |
| graphics | hud        | mounts_list_empty                    | list_empty_mounts_as          | string         | `""`                                          |
| graphics | hud        | completed_objectives_last            |                               | bool           | true                                          |
| graphics | hud        | draw_nav_grid                        | draw_grid                     | bool           | true                                          |
| graphics | hud        | draw_significant_blips               |                               | bool           | true                                          |
| graphics | hud        | untarget_beyond_cone                 | untarget_out_cone             | bool           | false                                         |
| graphics | hud        | min_radarblip_size                   | minblipsize                   | float          | 0.0F                                          |
| graphics | hud        | draw_gravitational_objects           | allGravUnits                  | bool           | true                                          |
| graphics | hud        | draw_blips_on_both_radar             | draw_both                     | bool           | false                                         |
| graphics | hud        | show_negative_blips_as_positive      | negate_z                      | bool           | true                                          |