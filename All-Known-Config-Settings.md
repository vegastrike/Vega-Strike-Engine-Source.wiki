| Section      | Subsection | Setting Name                               | Data Type | Default Value                                      |
|:------------ |:---------- |:------------------------------------------ |:--------- | -------------------------------------------------- |
| AI           |            | HullPercentForComm                         | float     | 0.75F                                              |
| AI           |            | ShieldDamageAnger                          | int32_t   | 1                                                  |
| AI           |            | HullDamageAnger                            | int32_t   | 10                                                 |
| AI           |            | assist_friend_in_need                      | bool      | true                                               |
| general      |            | debug_config                               | bool      | true                                               |
| general      |            | write_savegame_on_exit                     | bool      | true                                               |
| general      |            | times_to_show_help_screen                  | int32_t   | 3                                                  |
| general      |            | remember_savegame                          | bool      | true                                               |
| general      |            | new_game_save_name                         | string    | `"New_Game"`                                       |
| general      |            | quick_savegame_summaries_buffer            | size_t    | 16384U                                             |
| general      |            | empty_mission                              | string    | `"internal.mission"`                               |
| general      |            | custompython                               | string    | `"import custom;custom.processMessage"`            |
| general      |            | quick_savegame_summaries                   | bool      | true                                               |
| general      |            | garbagecollectfrequency                    | int32_t   | 20                                                 |
| general      |            | numoldsystems                              | int32_t   | 6                                                  |
| general      |            | deleteoldsystems                           | bool      | true                                               |
| general      |            | verbose_output                             | uint8_t   | 0U                                                 |
| general      |            | while_loading_starsystem                   | bool      | false                                              |
| general      |            | default_mission                            | string    | `"test/test1.mission"`                             |
| general      |            | galaxy                                     | string    | `"milky_way.xml"`                                  |
| general      |            | command_interpretor                        | bool      | false                                              |
| general      |            | load_last_savegame                         | bool      | false                                              |
| general      |            | intro1                                     | Rich Text | `"Welcome to Vega Strike! Use ...."`               |
| general      |            | intro2                                     | Rich Text | `"The #8080FFt#000000 key targets objects;...`     |
| general      |            | intro3                                     | Rich Text | `"go to another star system, buy a jump ..."`      |
| general      |            | intro4                                     | Rich Text | `"wireframe jump-point and press ..."`             |
| general      |            | intro5                                     | Rich Text | `"When you get close a green box will appear...."` |
| general      |            | debug_fs                                   | uint8_t   | 0U                                                 |
| general      |            | simulation_atom                            | float     | 0.1F                                               |
| general      |            | audio_atom                                 | float     | 0.05555555556F                                     |
| general      |            | trade_interface_tracks_prices_toprank      | size_t    | 10U                                                |
| general      |            | trade_interface_tracks_prices              | bool      | true                                               |
| general      |            | persistent_mission_across_ship_switch      | bool      | true                                               |
| general      |            | PercentageSpeedChangeToFaultSearch         | float     | 0.5F                                               |
| general      |            | pitch                                      | float     | 0.0F                                               |
| general      |            | yaw                                        | float     | 0.0F                                               |
| general      |            | roll                                       | float     | 0.0F                                               |
| general      |            | fuel_docking_fee                           | Currency  | 0.00                                               |
| general      |            | docking_fee                                | Currency  | 0.00                                               |
| general      |            | remove_downgrades_less_than_percent        | float     | 0.9F                                               |
| general      |            | remove_impossible_downgrades               | bool      | true                                               |
| general      |            | dockingtime                                | float     | 20.0F                                              |
| general      |            | jump_key_delay                             | float     | 0.125F                                             |
| general      |            | force_anonymous_mission_names              | bool      | true                                               |
| general      |            | wheel_increment_lines                      | int32_t   | 3                                                  |
| graphics     |            | draw_heading_marker                        | bool      | false                                              |
| graphics     | (hud)      | draw_rendered_crosshairs                   | bool      | true                                               |
| graphics     | hud        | min_lock_box_size                          | float     | 0.001F                                             |
| graphics     | hud        | MaxMissileBracketSize                      | float     | 2.05F                                              |
| graphics     | hud        | MinMissileBracketSize                      | float     | 1.05F                                              |
| graphics     | hud        | RotatingBracketSize                        | float     | 0.58F                                              |
| graphics     | hud        | RotatingBracketInner                       | bool      | true                                               |
| graphics     | hud        | RotatingBracketWidth                       | float     | 0.1F                                               |
| graphics     | hud        | LockConfirmLineLength                      | float     | 1.5F                                               |
| graphics     | hud        | DiamondSize                                | float     | 2.05F                                              |
| graphics     | hud        | DiamondRotationSpeed                       | float     | 1.0F                                               |
| graphics     | hud        | switchToTargetModeOnKey                    | bool      | true                                               |
| graphics     | hud        | projectile_means_missile                   | bool      | false                                              |
| graphics     | hud        | AsteroidsNearMessage                       | Rich Text | `"#ff0000Asteroids Near#000000"`                   |
| graphics     | hud        | PlanetNearMessage                          | Rich Text | `"#ff0000Planetary Hazard Near#000000"`            |
| graphics     | hud        | EnemyNearMessage                           | Rich Text | `"#ff0000Enemy Near#000000"`                       |
| graphics     | hud        | StarshipNearMessage                        | Rich Text | `"#ff0000Starship Near#000000"`                    |
| graphics     | hud        | AlreadyNearMessage                         | Rich Text | `"#ff0000Already Near#000000"`                     |
| graphics     | hud        | radar_search_extra_radius                  | float     | 1000.0F                                            |
| graphics     | hud        | drawAllTargetBoxes                         | bool      | false                                              |
| graphics     | hud        | drawLineToTarget                           | bool      | false                                              |
| graphics     | hud        | drawLineToTargetsTarget                    | bool      | false                                              |
| graphics     | hud        | drawLineToITTS                             | bool      | false                                              |
| graphics     | hud        | drawAlwaysITTS                             | bool      | false                                              |
| graphics     | hud        | radarType                                  | string    | `"WC"`                                             |
| graphics     | hud        | invert_friendly_shields                    | bool      | false                                              |
| graphics     | hud        | invert_view_shields                        | bool      | false                                              |
| graphics     | hud        | gun_list_columns                           | int32_t   | 1                                                  |
| graphics     | hud        | print_request_docking                      | bool      | true                                               |
| graphics     | hud        | scale_relationship_color                   | float     | 10.0F                                              |
| graphics     | hud        | radarRange                                 | float     |                                                    |
| graphics     | hud        | display_warp_energy_if_no_jump_drive       | bool      | true                                               |
| graphics     | hud        | display_relative_velocity                  | bool      | true                                               |
| graphics     | hud        | draw_star_direction                        | bool      | true                                               |
| graphics     | hud        | DrawTargettingBoxes                        | bool      | true                                               |
| graphics     | hud        | DrawTargettingBoxesInside                  | bool      | true                                               |
| graphics     | hud        | crosshairs_on_chasecam                     | bool      | false                                              |
| graphics     | hud        | crosshairs_on_padlock                      | bool      | false                                              |
| graphics     | hud        | debug_position                             | bool      | false                                              |
| graphics     | hud        | draw_arrow_to_target                       | bool      | true                                               |
| graphics     | hud        | draw_arrow_on_pancam                       | bool      | false                                              |
| graphics     | hud        | draw_arrow_on_pantgt                       | bool      | false                                              |
| graphics     | hud        | draw_arrow_on_chasecam                     | bool      | true                                               |
| graphics     | hud        | PadlockViewLag                             | float     | 1.5F                                               |
| graphics     | hud        | PadlockViewLagFixZone                      | float     | 0.0872F                                            |
| graphics     | hud        | draw_unit_on_chasecam                      | bool      | true                                               |
| graphics     | hud        | min_target_box_size                        | float     | 0.01F                                              |
| graphics     | hud        | DiamondLineThickness                       | float     | 1.0F                                               |
| graphics     | hud        | LockCenterCrosshair                        | bool      | false                                              |
| graphics     | hud        | text_background_alpha                      | float     | 0.0625F                                            |
| graphics     | hud        | DrawTacticalTarget                         | bool      | false                                              |
| graphics     | hud        | TacTargetThickness                         | float     | 1.0F                                               |
| graphics     | hud        | TacTargetLength                            | float     | 0.1F                                               |
| graphics     | hud        | TacTargetFoci                              | float     | 0.5F                                               |
| graphics     | hud        | drawNavSymbol                              | bool      | false                                              |
| graphics     | hud        | ITTSUseAverageGunSpeed                     | bool      | true                                               |
| graphics     | hud        | ITTSForLockable                            | bool      | false                                              |
| graphics     | hud        | ITTSForBeams                               | bool      | false                                              |
| graphics     | hud        | ITTSLineToMarkAlpha                        | float     | 0.1F                                               |
| graphics     | hud        | drawNavSymbol                              | bool      | false                                              |
| graphics     | hud        | BoxLineThickness                           | float     | 1.0F                                               |
| graphics     | hud        | DiamondLineThickness                       | float     | 1.0F                                               |
| graphics     | hud        | NavCrossLineThickness                      | float     | 1.0F                                               |
| graphics     | hud        | print_fg_sub_id                            | bool      | false                                              |
| graphics     | hud        | print_fg_name                              | bool      | true                                               |
| graphics     | hud        | print_ship_type                            | bool      | true                                               |
| graphics     | hud        | basename:basename                          | bool      | true                                               |
| graphics     | hud        | armor_hull_size                            | float     | 0.55F                                              |
| graphics     | hud        | top_view                                   | bool      | false                                              |
| graphics     | hud        | shield_vdu_fade                            | bool      | true                                               |
| graphics     | hud        | shield_vdu_thresh0                         | float     | (varies)                                           |
| graphics     | hud        | shield_vdu_thresh1                         | float     | (varies)                                           |
| graphics     | hud        | shield_vdu_thresh2                         | float     | (varies)                                           |
| graphics     | hud        | invert_friendly_sprite                     | bool      | false                                              |
| graphics     | hud        | invert_target_sprite                       | bool      | false                                              |
| graphics     | hud        | invert_target_shields                      | bool      | false                                              |
| graphics     | hud        | out_of_cone_distance                       | bool      | false                                              |
| graphics     | hud        | print_faction                              | bool      | true                                               |
| graphics     | hud        | message_prefix                             | Rich Text | `""`                                               |
| graphics     | hud        | switch_back_from_comms                     | bool      | true                                               |
| graphics     | hud        | manifest_heading                           | Rich Text | `"Manifest\n"`                                     |
| graphics     | hud        | simple_manifest                            | bool      | false                                              |
| graphics     | hud        | draw_damage_sprite                         | bool      | true                                               |
| graphics     | hud        | damage_report_heading                      | Rich Text | `"#00ff00DAMAGE REPORT\n\n"`                       |
| graphics     | hud        | not_included_in_damage_report              | string    | `"plasteel_hull tungsten_hull isometal_hull"`      |
| graphics     | hud        | print_damage_percent                       | bool      | true                                               |
| graphics     | hud        | draw_vdu_view_shields                      | bool      | true                                               |
| graphics     | hud        | draw_weapon_sprite                         | bool      | false                                              |
| graphics     | hud        | mounts_list_empty                          | string    | `""`                                               |
| graphics     | hud        | completed_objectives_last                  | bool      | true                                               |
| graphics     | hud        | draw_nav_grid                              | bool      | true                                               |
| graphics     | hud        | draw_significant_blips                     | bool      | true                                               |
| graphics     | hud        | untarget_beyond_cone                       | bool      | false                                              |
| graphics     | hud        | min_radarblip_size                         | float     | 0.0F                                               |
| graphics     | hud        | draw_gravitational_objects                 | bool      | true                                               |
| graphics     | hud        | draw_blips_on_both_radar                   | bool      | false                                              |
| graphics     | hud        | show_negative_blips_as_positive            | bool      | true                                               |
| physics      |            | nebula_shield_recharge                     | float     | 0.5F                                               |
| physics      |            | no_damage_to_docked_ships                  | bool      | true                                               |
| physics      |            | difficulty_based_enemy_damage              | bool      | true                                               |
| physics      |            | eject_cargo_percent                        | float     | 1.0F                                               |
| physics      |            | max_dumped_cargo                           | uint32_t  | 15U                                                |
| physics      |            | autoeject_percent                          | float     | 0.5F                                               |
| physics      |            | player_autoeject                           | bool      | true                                               |
| physics      |            | system_damage_on_armor                     | bool      | false                                              |
| physics      |            | indiscriminate_system_destruction          | float     | 0.25F                                              |
| audio        |            | threadtime                                 | int32_t   | 1                                                  |
| audio        |            | missionvictorysong                         | string    | `"../music/victory.ogg"`                           |
| audio        |            | Music                                      | bool      | true                                               |
| audio        |            | sound_gain                                 | float     | 0.5F                                               |
| audio        |            | audio_ref_distance                         | float     | 4000.0F                                            |
| audio        |            | audio_max_distance                         | float     | 1000000.0F                                         |
| audio        |            | Doppler                                    | bool      | false                                              |
| audio        |            | Positional                                 | bool      | true                                               |
| audio        |            | Volume                                     | float     | 100.0F                                             |
| audio        |            | DopplerScale                               | float     | 1.0F                                               |
| audio        |            | frequency                                  | int32_t   | 48000                                              |
| audio        |            | MaxSingleSounds                            | int32_t   | 8                                                  |
| audio        |            | MaxTotalSounds                             | int32_t   | 20                                                 |
| audio        |            | Sound                                      | bool      | true                                               |
| audio        |            | ai_sound                                   | bool      | true                                               |
| audio        |            | explosion_closeness                        | float     | 0.8F                                               |
| audio        |            | loss_relationship                          | float     | -0.1F                                              |
| audio        |            | victory_relationship                       | float     | 0.5F                                               |
| audio        |            | time_between_music                         | float     | 180.0F                                             |
| physics      |            | debris_time                                | float     | 500.0F                                             |
| audio        |            | newssong                                   | string    | `"../music/news1.ogg"`                             |
| audio        |            | high_quality_weapon                        | bool      | true                                               |
| audio        |            | ai_high_quality_weapon                     | bool      | false                                              |
| audio        |            | max_range_to_hear_weapon_fire              | double    | 100000.0                                           |
| audio        |            | weapon_gain                                | float     | 0.25F                                              |
| audio        |            | exterior_weapon_gain                       | float     | 0.35F                                              |
| audio        |            | min_weapon_sound_refire                    | float     | 0.2F                                               |
| audio        |            | battleplaylist                             | string    | `"battle.m3u"`                                     |
| audio        |            | peaceplaylist                              | string    | `"peace.m3u"`                                      |
| audio        |            | panicplaylist                              | string    | `"panic.m3u"`                                      |
| audio        |            | victoryplaylist                            | string    | `"victory.m3u"`                                    |
| audio        |            | lossplaylist                               | string    | `"loss.m3u"`                                       |
| audio        |            | music_volume_up_latency                    | float     | 15.0F                                              |
| audio        |            | music_volume_down_latency                  | float     | 2.0F                                               |
| audio        |            | music_volume                               | float     | 0.5F                                               |
| audio        |            | shuffle_songs                              | bool      | true                                               |
| audio        |            | shuffle_songs.history_depth                | size_t    | 5U                                                 |
| sound        |            | dj_script                                  | string    | `"modules/dj.py"`                                  |
| audio        |            | loading_sound                              | string    | `"../music/loading.ogg"`                           |
| audio        |            | cache_songs                                | string    | `"../music/land.ogg"`                              |
| audio        |            | cross_fade_music                           | bool      | true                                               |
| audio        |            | shuffle_songs.clear_history_on_list_change | bool      | true                                               |
| audio        |            | music_layers                               | int32_t   | 1                                                  |
| audio        |            | music_muting_fadeout                       | float     | 0.2F                                               |
| audio        |            | music_muting_fadein                        | float     | 0.5F                                               |
| audio        |            | every_other_mount                          | bool      | false                                              |
| audio        |            | buzzing_needs_afterburner                  | bool      | false                                              |
| audio        |            | afterburner_gain                           | float     | 0.5F                                               |
| audio        |            | buzzing_time                               | float     | 5.0F                                               |
| audio        |            | buzzing_distance                           | float     | 5.0F                                               |
| audio        |            | automatic_docking_zone                     | string    | `"automatic_landing_zone.wav"`                     |
| cockpitaudio |            | vdu_static                                 | string    | `"vdu_static"`                                     |
| cockpitaudio |            | comm                                       | string    | `"vdu_c"`                                          |
| cockpitaudio |            | scanning                                   | string    | `"vdu_c"`                                          |
| cockpitaudio |            | objective                                  | string    | `"vdu_c"`                                          |
| cockpitaudio |            | examine                                    | string    | `"vdu_b"`                                          |
| cockpitaudio |            | view                                       | string    | `"vdu_b"`                                          |
| cockpitaudio |            | repair                                     | string    | `"vdu_a"`                                          |
| cockpitaudio |            | manifest                                   | string    | `"vdu_a"`                                          |
| cockpitaudio |            | compress_max                               | int32_t   | 3                                                  |
| cockpitaudio |            | compress_loop                              | string    | `"compress_loop"`                                  |
| cockpitaudio |            | compress_change                            | string    | `"compress_burst"`                                 |
| cockpitaudio |            | compress_stop                              | string    | `"compress_end"`                                   |
| cockpitaudio |            | compress_interval                          | int32_t   | 3                                                  |
| cockpitaudio |            | comm_preload                               | bool      | false                                              |
| cockpitaudio |            | shield                                     | string    | `"vdu_d"`                                          |
| cockpitaudio |            | target                                     | string    | `"vdu_b"`                                          |
| cockpitaudio |            | target_reverse                             | string    | `"vdu_a"`                                          |
| cockpitaudio |            | undocking_complete                         | string    | `"undocking_complete"`                             |
| cockpitaudio |            | undocking_failed                           | string    | `"undocking_failed"`                               |
| cockpitaudio |            | docking_complete                           | string    | `"docking_complete"`                               |
| cockpitaudio |            | docking_failed                             | string    | `"docking_failed"`                                 |
| cockpitaudio |            | docking_granted                            | string    | `"request_granted"`                                |
| cockpitaudio |            | docking_denied                             | string    | `"request_denied"`                                 |
| cockpitaudio |            | weapon_switch                              | string    | `"vdu_d"`                                          |
| cockpitaudio |            | missile_switch                             | string    | `"vdu_d"`                                          |
| cockpitaudio |            | jump_engaged                               | string    | `"jump"`                                           |
| cockpitaudio |            | automatic_landing_zone                     | string    | `"als"`                                            |
| cockpitaudio |            | automatic_landing_zone1                    | string    | `"als"`                                            |
| cockpitaudio |            | automatic_landing_zone2                    | string    | `"als"`                                            |
| graphics     |            | automatic_landing_zone_warning             | string    | `"comm_docking.ani"`                               |
| graphics     |            | automatic_landing_zone_warning1            | string    | `"comm_docking.ani"`                               |
| graphics     |            | automatic_landing_zone_warning2            | string    | `"comm_docking.ani"`                               |
| graphics     |            | automatic_landing_zone_warning_text        | Rich Text | `"Now Entering an \"Automatic Landing Zone\"."`    |
| cockpitaudio |            | overload_stopped                           | string    | `"overload_stopped"`                               |
| cockpitaudio |            | overload                                   | string    | `"overload"`                                       |
| cockpitaudio |            | autopilot_available                        | string    | `"autopilot_available"`                            |
| cockpitaudio |            | autopilot_unavailable                      | string    | `"autopilot_unavailable"`                          |
| cockpitaudio |            | autopilot_enabled                          | string    | `"autopilot"`                                      |
| cockpitaudio |            | autopilot_disabled                         | string    | `"autopilot_disabled"`                             |
| cockpitaudio |            | sounds_extension_1                         | string    | `"\n"`                                             | 
| cockpitaudio |            | sounds_extension_2                         | string    | `"\n"`                                             | 
| cockpitaudio |            | sounds_extension_3                         | string    | `"\n"`                                             | 
| cockpitaudio |            | sounds_extension_4                         | string    | `"\n"`                                             | 
| cockpitaudio |            | sounds_extension_5                         | string    | `"\n"`                                             | 
| cockpitaudio |            | sounds_extension_6                         | string    | `"\n"`                                             | 
| cockpitaudio |            | sounds_extension_7                         | string    | `"\n"`                                             | 
| cockpitaudio |            | sounds_extension_8                         | string    | `"\n"`                                             | 
| cockpitaudio |            | sounds_extension_9                         | string    | `"\n"`                                             | 
