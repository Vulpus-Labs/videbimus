---
id: "0018"
title: "Segment keys cover only the scene config their frames show"
priority: medium
created: 2026-12-07
epic: E001
depends: []
---

## Summary

A segment's key holds the whole scene's canonical config (`video` and
the root; ADR 0008 §7), so any edit to the scene re-renders every
segment. A 100 s video with 25 four-second segments re-rendered all of
them (about 5 minutes) after a change to two camera keys in one 8-bar
shot, whose frames fall in four segments. ADR 0008 §7 already notes
"narrowing to the subtree a segment shows is open".

Narrow a segment's config to what can affect its frames:

- every component whose interval overlaps the segment's frames;
- a stateful component's interval extended back by its horizon
  (an unbounded horizon reaches frame 0), since catch-up renders its
  earlier frames;
- the containers above those, with the props that place or blend their
  children (intervals, envelopes, `blend`, `z`, crossfade overlap) and
  the children's order. A sibling outside the segment doesn't count;
- `video`, and the encoding and frames as now.

The state key (ADR 0008 §7, state across segments) stays the whole
scene's, so a saved state is used only by a scene it came from.

## Acceptance criteria

- [ ] Editing a component (a prop, a child, a keyframe) re-renders only
      the segments its interval overlaps, and those its horizon reaches;
      `status` and the build log say "config changed" for them alone.
- [ ] Moving a component in time re-renders the segments of its old and
      new intervals.
- [ ] Inserting or removing a sibling re-renders only the segments it
      shows in, even where layer order or `z` places it.
- [ ] Editing a template or `let` re-renders the segments of the
      components that resolve it, and no others.
- [ ] Frames are identical whether a segment hit or rebuilt (test: edit
      one shot of a two-shot scene, build, compare to a clean build).
- [ ] ADR 0008 §7 updated: what a segment's key covers.
