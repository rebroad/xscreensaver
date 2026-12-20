# Observed Bugs

These findings were identified during the history review. They are documentation only; the source files must remain unchanged during this rearrangement exercise.

## 1. Matrix debug browser positioning uses undefined geometry variables

File: `matrix_debug.sh`, browser positioning block around lines 117–175.

The script assigns `indow_height` instead of `window_height`, but both `xdotool windowsize` and `wmctrl` subsequently use `window_height`. It also uses `left_x` in both positioning commands without defining it in the inspected function. Consequently, browser positioning can receive empty or invalid geometry values. The issue belongs to the matrix-debug window-positioning work, not to the later browser-title detection fixups.

## 2. Newly started web server is terminated after opening the browser

File: `build_web.sh`, `start_web_server`, around lines 163–180.

After successfully starting the Python HTTP server and opening the browser, the script sleeps for two seconds and kills `SERVER_PID`. This defeats the original background-server behavior: the browser can lose access to the page shortly after launch. The behavior belongs to the original web-server lifecycle implementation (`c66e1072518f58db67a8713d05144bee639e2d2d`), and the later change should be attached to that owner rather than to the unrelated HexTrail commit named in its subject.

## 3. Web-server port detection assumes `lsof` is installed

File: `build_web.sh`, port scan around lines 115–121.

The port scan uses `lsof -nP -iTCP:... -sTCP:LISTEN` without first checking whether `lsof` exists. If it is unavailable, the command failure is interpreted as an unused port, even when another process is listening. The later startup can then fail to bind. This was introduced by the listener-detection change in `e8658852fa40dfbcb912d8410d396aa89194baee`.

## 4. Unconditional `sys/file.h` include reduces portability

File: `driver/blurb.c`, include block near the beginning of the file.

The include of `<sys/file.h>` is unconditional, although the surrounding comment explicitly discusses systems where the header may not exist and the codebase has feature checks for optional system headers. On platforms without this header, compilation can fail before the `LOCK_EX` conditional can help. This was observed in the logging fixup `b8b63280f9bbc44a1b38041724b7a11938bb6fed`.

## 5. Fade diagnostics append output values without bounds checks

File: `driver/fade.c`, `log_fade_progress`, around lines 404–473.

The per-output gamma and brightness strings use `strcat` into fixed-size buffers (`gamma_values[512]` and `brightness_values[256]`). The append length is not checked against the remaining capacity, so sufficiently many enabled outputs can overflow these buffers while fade diagnostics are assembled.

## 6. Interrupted-fade gamma scaling clamps after narrowing conversion

File: `driver/fade.c`, interrupted fade-in gamma reconstruction, around lines 1780–1788.

The current gamma-ramp channels are divided by `start_ratio`, cast to `unsigned short`, and only then compared with 65535 for clamping. For ratios below 1, the scaled value can exceed the channel range before the cast; narrowing first defeats the intended clamp and may produce an invalid or wrapped ramp value. This was introduced by the later interrupted-fade restoration correction and is recorded only; source changes are outside this goal.

## 7. Web memory monitor loses access to the Emscripten heap view

File: `build_web.sh`, `EXPORTED_RUNTIME_METHODS`; consumer: `web/template.html`, `startMemoryMonitoring`.

The build command exports `ccall` and `cwrap` but no longer exports `HEAPU8`, while the template reads `Module.HEAPU8` to report memory usage. Emscripten documents that `HEAPU8` is not present on `Module` by default and must be included in `EXPORTED_RUNTIME_METHODS` when accessed externally. The mismatch was introduced by the standalone `remove explicit HEAPU8 runtime export` commit. The source remains unchanged during this rearrangement.

## 8. Remote status output scans hack slots from the wrong offset

File: `driver/remote.c`, `send_xscreensaver_command`, hack-status loop around lines 218–231.

The status property stores three header values (`state`, then the two timestamp words), and the code sets `off = 3` before scanning hack slots. The loop used `data[i + 2]`, which starts in the timestamp and stops before the last hack slot, instead of using `data[off + i]`. This could report a timestamp word as a running hack or miss the final hack. The indexing correction is retained as a standalone downstream commit because the layout change originated at or before the locked upstream boundary.

## 9. HexTrail visibility culling underestimates subpixel bounds

File: `hacks/glx/hextrail.og.c` (also exposed through the `hacks/glx/hextrail.c` symlink), `hex_invis`, around lines 380–390.

When the squared projected radius is below `0.01`, the code substitutes `radius_sq * 0.5` for `sqrt(radius_sq)`. Since `gluProject` has already mapped the values to viewport coordinates, the true radius is below `0.1` screen pixels in this branch, but the substituted value can be much smaller. The cached bound can therefore classify a boundary-adjacent hexagon as fully offscreen even when a subpixel sliver intersects the viewport. This approximation was introduced by `hextrail optimizations` (`382cdf39`). It is recorded as a static correctness risk; the source remains unchanged during rearrangement.

## 10. HexTrail optimization fixes the random sequence across runs

File: `hacks/glx/hextrail.og.c` (also exposed through the `hacks/glx/hextrail.c` symlink), `fast_rand`, around lines 32–37.

The replacement PRNG initializes its process-global seed to the constant `1` and has no seeding path. In contrast, the application initializes `random()` through `ya_rand_init(0)`, which seeds from time and process ID. `make_plane`, arm generation, and border timing now therefore repeat the same `fast_rand` sequence on each process launch rather than using the per-process application stream. This changes run-to-run visual variation; the claim is limited to determinism and does not imply a change in multi-screen sharing, since the prior application generator was also process-global. The change was introduced by `hextrail optimizations` (`382cdf39`); the source remains unchanged during rearrangement.
