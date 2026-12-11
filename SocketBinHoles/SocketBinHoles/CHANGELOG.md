# SocketBinHoles changelog

## 1.2.1 - 2026-12-11
- Centered labels: new tight-fit fallback for 2-row layouts. When the fixed middle band does not fit the blank's depth, the front row's holes are pushed against the front wall (never closer than the 1.5 mm outer-wall minimum), the back row's holes against the back wall, and each label sits right next to its own hole on the inner side, keeping the 5 mm labels and the 2 mm gap. The fit is decided by exact clearances: label to any hole at least 2 mm, label to label at least 1.5 mm, hole to hole at least the thinnest web. The labels then step up and down instead of sitting on one straight line. The plan says when the tight fit is used. If it does not fit either, the usual "will not fit" message appears. Default placement and layouts whose middle band fits are unchanged.

## 1.2.0 - 2026-12-11
- New label placement choice (third input box, "default" or "centered"; your last choice is remembered in socketbinholes_settings.json): "centered" gathers all labels in the middle band of the bin, the front row's labels ABOVE (behind) their holes and the back row's labels BELOW (in front of) theirs. Holes move toward the outer walls (never closer than the 1.5 mm outer-wall minimum). The plan and the fit check use the same row bands, so a layout that does not fit still shows the plain-language message. A safety check stops the run if a label would touch a hole.
- "default" is the previous behaviour (each label in front of its hole) and is unchanged.

## 1.1.0 — 2026-11-09
- Adaptive walls are ON by default: each row keeps the target web (2.85 mm) when space allows, and only shrinks as needed.
- Interior webs between sockets may shrink down to 1.2 mm (~3 perimeters at a 0.4 mm nozzle).
- Outer walls (pocket edge to usable rail edge) have a hard minimum of 1.5 mm, independent of interior webs.
- When a row still cannot fit at those floors, Fusion shows a plain human-readable message (rail length needed, per-row overflow, next Gridfinity size) instead of a Python traceback. Technical detail stays in the exception text/log.
- Single version source: `socketbin_core.VERSION` (also written into the `.manifest` and shown in run dialogs).

## 1.0.0
- Initial SocketBinHoles release: holes + flush labels on an existing solid Gridfinity blank; optional pocket-floor inlays.
