# Guitar Hero 5 UWP Port: Content Resources Update

## Notes
- User requests to update all content resource entries in com.glu.game.csproj.
- Specifically, replace all <None Include="..."> for content files with <Content Include="..."> and add <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>.
- The project file has been located and its contents reviewed up to line 800.
- User clarified that there are still multiple <None Include="Content\..."> entries present that need to be updated, not just glu.xnb.
- Additional review has found numerous <None Include="Content\..."> entries (e.g., sprites/crowd/*.xnb and others) further in the file, confirming the need for batch replacement.
- Batch conversion of <None Include="Content\..."> entries is in progress; more entries found beyond line 1600. The process is ongoing until all are converted.
- Multiple segments of <None Include="Content\..."> entries have been processed and converted to <Content> entries, marking further progress in the batch conversion.
- Batch conversion is progressing through the double\HUD segment; reviewing file contents before each batch to ensure accuracy.
- User requested to process about 100 items at once for efficiency, and to continue through all relevant segments (double\\HUD, double\\notes, double\\track, HUD, instruments, etc.) until all <None> entries are converted.
- Batch conversion has now progressed through the menu and notes sections; user confirmed to continue with all remaining entries.
- Batch conversion is now progressing through palettes and all remaining <None Include="Content..."> entries; user continues to confirm proceeding until all are converted.
- Batch conversion is now progressing through palette_applied sections; user continues to confirm proceeding until all are converted.
- Batch conversion has progressed through palette_applied\man3_3.xnb to palette_applied\women1_2.xnb; user confirmed to continue in batches until all remaining entries are converted.
- Batch conversion has now progressed through picks section up to picks\small_8.xnb; user confirmed to continue in batches until all remaining entries are converted.
- Batch conversion has now progressed through the picks, track, and venues sections; user confirmed to continue in batches until all remaining entries are converted.
- Batch conversion has now progressed through the venues, sustain_notes, UI achievement_images/arrows/highway_bg, instrument_select, popups, rocker_select, slide_bar, and songs\cmf sections. User confirmed to proceed in batches until all <None> entries are converted.
- Batch conversion is now complete: all <None Include="Content..."> entries have been replaced with <Content> entries and <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory> as required.
- Task closed: .csproj resource conversion is complete and verified. User requests new task: analyze the entire solution to understand the game input system. It appears only touchscreen input is implemented. User wants to extend input to support mouse (left/right/up/down movement and left click) and keyboard (arrows and spacebar).
- Initial codebase analysis found TouchUtil (touchscreen) and MouseUtil (mouse utility) classes, but no evidence yet of integrated mouse or keyboard gameplay input. Further investigation in progress.

## Task List
- [x] Locate com.glu.game.csproj in the project directory
- [x] Review the .csproj file contents
- [x] Find all <None Include="Content\..."> entries
- [x] Replace each with <Content Include="...">\n  <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>\n</Content> (batch conversion complete for all segments)
- [x] Save and validate the modified .csproj file
- [x] Analyze the codebase for input-related classes/utilities (e.g., TouchUtil, MouseUtil)
- [ ] Investigate integration of MouseUtil and search for keyboard input handling
- [ ] Confirm if only touchscreen input is implemented in gameplay/UI logic
- [ ] Plan and implement mouse support (left/right/up/down movement, left click)
- [ ] Plan and implement keyboard support (arrows, spacebar)

## Current Goal
Analyze the solution's current input system