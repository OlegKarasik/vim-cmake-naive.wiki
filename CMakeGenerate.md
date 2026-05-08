# CMakeGenerate

`CMakeGenerate` runs CMake configure/generate and updates target metadata used by the plugin.

## Behavior

1. Resolves CMake project root and local config (creates default config if missing).
2. Resolves output directory from config key `output`.
3. Starts async generate in plugin terminal.
4. On success, updates `.vim-cmake-naive-cache.json` (`targets`) and splits `compile_commands.json` into per-target files.
5. If config has `target`, reapplies that target selection after generate.

## Preset handling

- If `CMakePresets.json` exists and configure presets are detected, `CMakeGenerate` runs generate for **all detected presets**:
  - `cmake -S <root> -B <output>/<preset> --fresh --preset <preset>`
- If no detected presets are available but config `preset` is set, it runs:
  - `cmake -S <root> -B <output>/<preset> --fresh --preset <preset>`
- If no preset is set, it runs:
  - `cmake -S <root> -B <output> --fresh -DCMAKE_BUILD_TYPE=<build>`

## Notes

- Generation runs in hidden terminal by default.
- If a plugin preview window is open, output is streamed there.
- Statusline shows running command with elapsed time and restores on completion.
