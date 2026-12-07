# Blender EEVEE decal plane 4 mm above water z-fights and vanishes mid-shot

**日期：** 2026-12-07

## 問題

A wide shot fakes a lantern's reflection on a lake with a thin emissive "streak" plane 4 mm above the water plane (EEVEE, Blender 5.2). The streak renders fine in frames 1–54 and 78–144 but disappears completely in frames 55–77, then pops back. In playback it reads as a glitch.

Things that did **not** fix it:

- switching the material from `BLENDED` to `DITHERED` (so not a transparency sorting problem)
- forcing `CONSTANT` interpolation on the plane's `hide_render` keyframes (so not a visibility key problem)

## 原因

Depth-buffer precision. The camera used `clip_start = 0.02`, `clip_end = 4000`. Depth precision falls off with roughly `z² / near`, so at ~25 m the usable resolution is about the same size as the 4 mm gap. As the camera cranes down, the grazing angle changes, and for a range of frames the water wins the depth test and hides the plane.

## 解法

- Raise the decal plane: 4 mm → 3 cm. From 25 m it still looks like it lies on the water, and the streak is stable on every frame.
- Or raise `clip_start` (e.g. 0.5 m on a wide shot that has nothing close to the lens).

Re-render only the affected frame range afterwards.

## 關鍵洞察

- Find the broken range with numbers, not by scrubbing. Measure mean `(R − B)` of a crop around the streak for every frame: warm streak > 0, cold water < 0. Here it fell from +14.9 to −13.8 at f57 and jumped back to +21.8 at f81. After the fix it rose smoothly, with a largest frame-to-frame step of 0.71.
- Test each hypothesis with a single 30%-res frame (6–20 s per test) rather than re-rendering the shot.
- A tiny `clip_start` is the usual reason coplanar-ish geometry flickers far from the camera.
