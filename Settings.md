Open `ron_camera.ini` in the game folder with Notepad. `1` turns a feature on, `0` off. Most changes apply the next time you start the game; the assistant settings apply while you play.

| Setting | Section | What it does |
| --- | --- | --- |
| `postfx`, `compare_keys` | graphics | The sharper, richer picture and the Ctrl+F9 / Ctrl+F10 keys (`postfx=0` = the game's own picture) |
| `sharpen`, `vibrance`, `contrast`, `warmth`, `black_level`, `vignette` | graphics | How strong each part of the new picture is (0 turns that part off) |
| `fix_fxaa` | graphics | The game's anti-aliasing works with bloom off |
| `water`, `water_reflections`, `water_glints`, `water_sky`, `water_waves` | graphics | The better water, its reflections, sparkles, sky light and wave height (`water=0` = the game's own water) |
| `smooth_scroll` | camera | Smooth scrolling with even diagonals |
| `scroll_accel_ms`, `scroll_decel_ms` | camera | Time to reach full speed and to stop, in milliseconds (0 = instant) |
| `scroll_speed`, `vertical_speed` | camera | Scroll speed on top of the game's setting; vertical speed relative to horizontal |
| `smooth_zoom`, `zoom_smooth_ms` | camera | Smooth zoom and how long one zoom step takes |
| `zoom_to_cursor` | camera | 1 = towards the cursor, 0 = the game's way, 2 = screen centre |
| `pan_smooth_ms` | camera | Length of smooth camera jumps |
| `zoom_tilt`, `zoom_linear_filter`, `subpixel_sprites` | camera | Gradual tilt, smooth sprite filtering and steady buildings while zooming |
| `fix_stuck_keys` | camera | Stuck camera fix after Alt+Tab |
| `instant_keys` | camera | The arrow keys move the camera the moment they are pressed (0 = the game's delay) |
| `ui_scale` | ui | `auto` follows Windows; `1` = off; `1.25`, `1.5`, `2` = fixed size |
| `smooth_fog`, `fog_blur`, `soft_edge`, `fog_edge` | fog | Smooth fog of war, its roundness and the width of the fade |
| `build_grid`, `grid_radius`, `grid_alpha`, `grid_line` | grid | Build grid, its reach in tiles, opacity and line width |
| `buttons` | qol | The row of new buttons |
| `auto_trade`, `auto_trade_delay` | qol | Auto-trade and how many seconds a merchant waits |
| `command_panel` | qol | Mixed building selection, padlocks and the raised / sunk buttons |
| `button_depth`, `poor_button_percent` | qol | The raised / sunk button edges, and how dark an unaffordable button is (40 %) |
| `show_hp`, `show_kills`, `show_hotkeys` | qol | Hit point numbers, kill counter, hotkeys on the buttons |
| `hotkey_font_size`, `hotkey_bold` | qol | Size and weight of the hotkey letters |
| `hud_scale`, `green_rates` | qol | Size of the numbers on the resource panel, and green income rates |
| `resource_bars`, `minimap_top_right`, `folded_selection_panel` | ui | The worker bars in the resource panel, the minimap in the top right corner and the full selection panel with the interface folded |
| `setup_centre`, `setup_font_percent` | qol | Centred text and text size on the larger game setup screen |
| `notices_top`, `notices_leave_top` | ui | Where the big announcements appear (pixels from the top; 0 = the middle, as in the game) and whether they leave along the top |
| `range_circles` | qol | Attack range circles for selected buildings |
| `ai_leader_names` | qol | Leader names for computer players |
| `reveal_ai_players` | qol | Show computer players' leaders and nations from the start (single player; 0 = "Computer" until met) |
| `nation_flags`, `nation_grid` | qol | Nation flags on the game setup screen, and the nation picker as flag cards |
| `no_armageddon`, `no_nukes_option`, `attrition_percent`, `fishing_retry`, `ranks` | gameplay | The game rules above (`attrition_percent=100` is the game's attrition) |
| `city_repair`, `city_repair_wait` | gameplay | Cities repairing their buildings, and how many seconds a building waits after its last hit |
| `defense_ramp_whole_line` | gameplay | Towers and forts priced by all the levels you own together (0 = the game's count) |
| `corpse_time_percent`, `corpse_limit` | gameplay | How long the dead stay (667 = about a minute, 100 = the game's time) and how many the map keeps |
| `check` | update | The launcher looks for a new version |
| `tray` | extras | The Extras tray in the launcher |
| `crash_reports` | debug | The crash report panel |
| `senator_bribe_hotkey` | qol | The Senator's Bribe on the Spy's Bribe key |
| `quicksave_key` | qol | The quicksave key (Ctrl+S); empty turns it off |
| `big_selection` | qol | Selections and control groups beyond the game's 128 |
| `farm_snap` | qol | Shift + Farm: the ghost jumps to the next plot of the block |
| `tank_trap_lines`, `tank_trap_solid_lines` | qol | Shift + drag lays a line of Tank Traps; solid diagonals |
| `attack_percent_per_level`, `hits_percent_per_level`, `heal_percent_per_second`, `heal_after_seconds` | ranks | The veteran ranks' bonuses |
| `economy`, `military`, `research`, `expansion`, `wonders`, `reserve` | assistant | The AI assistant settings (also changed from its panel) |

`data_center.ini` holds the city districts' bonus values and their rules (`gap`, `need_last_age`). `[launcher]` in `ron_camera.ini` holds the launcher's button sounds (`hover_sound`, `click_sound`, `sound_volume`), `[heal]` the General's Heal (`percent`, `seconds`, `hotkey`).
