# Sublime Text Settings

A compact [preferences file](settings.txt) for a Monokai editor with four-space indentation, fast completion and a clean session on launch.

## Apply selected preferences

1. Save any open work. Open **Preferences → Settings** in Sublime Text and copy your current user preferences somewhere safe.
2. Open [settings.txt](settings.txt). Copy the desired entries into the **User** pane, keeping one outer pair of braces and one value per key. Leave the default settings pane alone.
3. Save and open a new file. Check that the current line is highlighted and Tab inserts four spaces. Existing files may use detected indentation or project overrides.

## What changes

| Area | Defaults in this file |
| --- | --- |
| Editing | Four spaces per tab, automatic matching and completion after 50 ms, text dragging disabled |
| Appearance | Adaptive theme, Monokai, size 12, bold folders, full paths and a wider caret |
| Navigation | Automatic wrapping, scrolling past the end and visible fold controls |
| Saving | Trailing whitespace removed and a final newline added |
| Sessions | `hot_exit` and `remember_open_files` disabled, Vintage ignored |

**Before using the full file**, consider omitting the two session settings if you rely on reopening work. Trailing-space trimming can also remove Markdown line breaks. The file uses Sublime’s settings syntax with comments and trailing commas.

If the theme is unavailable, remove `theme` and `color_scheme` and choose installed alternatives. For display glitches, try removing `gpu_window_buffer`. To undo the changes, restore the saved user preferences.
