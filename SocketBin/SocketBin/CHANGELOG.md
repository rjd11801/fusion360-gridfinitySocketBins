# SocketBin changelog

## 1.4.1 - 2026-12-11
- Centered labels: new tight-fit fallback for 2-row bins. When the fixed middle band does not fit the depth (the bin or grid is too shallow), the front row's holes are pushed against the front wall, the back row's holes against the back wall, and each label sits right next to its own hole on the inner side. The fit is decided by exact clearances: label to any hole at least the label gap, label to label at least 1.5 mm, hole to hole at least the thinnest web, outer walls at least the thinnest outer wall. The labels then step up and down instead of sitting on one straight line. The plan and build report say when the tight fit is used. If it does not fit either, the usual "will not fit" message appears. Default placement and bins whose middle band fits are unchanged. With automatic grid, a smaller grid can now be chosen in centered mode.

## 1.4.0 - 2026-12-11
- New "Label placement" drop-down in the dialog: Default (each label in front of its hole, unchanged) or Centered. Centered gathers all labels in the middle band of the bin: the front row's labels go ABOVE (behind) their holes and the back row's labels go BELOW (in front of) theirs (with 3 rows: rows 1-2 above, row 3 below). All labels in a row share one line, so they read as a straight strip in the middle.
- Centered mode reserves the label band between the rows instead of in front of each row, so the front and back holes sit next to the outer walls (still at least the "thinnest outer wall", 1.5 mm by default). The depth/fit check is the same as before: if the rows do not fit, you get the usual plain-language "will not fit" message. A safety check also stops the build if a label would touch a hole or an outer wall would be too thin.
- Labels that may run into their neighbours are compared with the real distance to the next label in centered mode (warning only, as before).
- The choice is remembered in socketbin_settings.json with the other last-used values. The plan, build report and options text (labels=centered) show it. Default behaviour is unchanged when the option is off.

## 1.3.0
- Command dialog with separate inputs (sockets file, bin name, total height, height units override, max hole depth, grid, walls, floor, adaptive walls, export, Advanced group). Inputs are validated with plain-language messages. Last values are remembered in socketbin_settings.json.
- Plan confirmation unchanged; "No" or a "will not fit" message reopens the dialog with your values.

## 1.2.1
- Export is one 3MF (bin = extruder 1; label solids + pocket floors = Labels part, extruder 2) plus a build report. No STL or STEP files.
- Label solids are extruded one text at a time and cut with a single combine-cut. Dialogs and the report show "Labels: N expected; N created"; failed steps include the script line.

## 1.2.0
- Default total height 40 mm (height_mm); Gridfinity units still available as an override. total_height Fusion parameter drives the bin (top_z = total_height - 5 mm).
- Max hole depth option (default 32 mm); clamped sockets are listed in the plan and report.

## 1.1.0
- Adaptive walls (target 2.85 mm, down to 1.2 mm between holes and 1.5 mm at the outer edge), plain-language "will not fit" message, single version source.

## 1.0
- First release.
