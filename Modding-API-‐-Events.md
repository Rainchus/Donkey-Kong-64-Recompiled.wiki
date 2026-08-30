# Timing Events
## Initialization
Event Function: `recomp_on_init()`
Versions: 1.0.0+
Description: Runs right after the red Nintendo logo has shown, and only once per session. If you're wanting to modify overlays, do not stick the overlay modification code in here

## Every Frame
Event Function: `dk64recomp_every_frame()`
Versions: 1.0.0+
Description: Runs every frame before the game's logic has taken place for that frame.

# Asset Events
## Music Load
Event Function: `recomp_on_music_bin_load(s32 song, s32 bank, u8 *bin)`
Versions: 1.0.0+
Description: Runs upon the vanilla binary file being loaded into the storage slot in RDRAM. To modify the binary file in storage, your hook into this event will need to modify D_global_asm_8076BF38[], where the index is the value of `bank`. DK64 has 4 banks for songs/musical jingles, with decreasing sizes as the indexes go up.

# Load File Events
## File Start
Event Function: `recomp_on_file_start()`
Versions: 1.0.0+
Description: Runs whenever a file is booted up, regardless of the state of the file

## New File Start
Event Function: `recomp_on_new_file_start()`
Versions: 1.0.0+
Description: Similar to the above, but only runs when a new file is created

## Dirty File Start
Event Function: `recomp_on_dirty_file_start()`
Versions: 1.0.0+
Description: Similar to the above, but only runs when a file with existing data is loaded

# Flag events
## Flag check
Event Function: `recomp_on_flag_check(s16 *flag, u8 *flag_type)`
Versions: 1.0.0+
Description: Runs whenever the game checks a certain file's flag before it does the reading of the file data. As such, you can mutate the flag index from here. Flag type 0 is permanent flags, 1 is temporary, 2 is global flags

## Flag Set/Clear
Event Function: `recomp_on_flag_change(s16 *flag, u8 *target_state, u8 *flag_type)`
Versions: 1.0.0+
Description: Runs whenever a flag's state is changed (most of the time, this will be setting a flag, but can be used to clear a flag too). Target state is either 1 or 0. Flag type 0 is permanent flags, 1 is temporary, 2 is global flags