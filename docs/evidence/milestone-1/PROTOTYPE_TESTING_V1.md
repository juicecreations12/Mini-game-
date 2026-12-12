# CLUTCH SHOT — Prototype Testing V1

**Test date:** December 12, 2026
**Test environment:** Touchscreen device, prototype opened in a separate browser tab. Device model, operating system, browser/version, viewport, and display scale were not recorded.
**Testing method:** Manual human interaction by the project owner. The observations below are owner-reported; Junie did not independently repeat the session.

## Reported observations

- Touching the screen produced a firing-like visual response. The owner reported a blue emission from the blaster and the hand shaking and tilting slightly upward, giving an impression of firing/recoil.
- Touching a point on screen caused a crosshair to appear at that location. The owner reported that it disappeared when the finger was lifted.
- Touching a target produced `MISS // NO TARGET ACQUIRED` or related miss feedback.
- The owner noticed additional visual responses, but their exact appearance, timing, and circumstances were not recorded.

These are reports of what the owner saw, not independent measurements or a claim that the prototype passed its acceptance criteria.

## Positive results reported

- The owner was able to interact with the prototype by touch in the reported browser session.
- The reported firing-like visual feedback and touch-position crosshair made an interaction response visible.
- The target interaction produced explicit miss feedback rather than a silent response.

These results are limited to the reported session. A successful target hit, exact coordinate alignment, and repeatability were not established in the report.

## Implementation inspection

The following are confirmed by inspection of `src/main.mjs`, `src/geometry.mjs`, `src/render.mjs`, `index.html`, and `styles.css`; they are not a replay of the touchscreen session.

### Confirmed from source

- The canvas listens for Pointer Events (`pointerenter`, `pointermove`, `pointerleave`, and `pointerdown`), does not filter by pointer type, and has `touch-action: none` in CSS. A primary `pointerdown` (`event.button === 0`) updates the reticle, records the firing time, and runs target hit detection. Touch input is therefore intended to use this pointer path, but the actual device/browser event sequence was not independently verified.
- Pointer coordinates are converted from `clientX`/`clientY` using the canvas bounding rectangle. Layout dimensions and target positions/radii use that rectangle's CSS-pixel width and height; the reticle is placed at the same point and CSS-centered there. The code therefore uses the same coordinate system for the pointer, reticle, and target test, without applying the canvas device-pixel ratio to pointer coordinates. Runtime alignment on the tested device remains unverified.
- `hitTest` performs a real distance check against each target's circular radius. The miss message is selected when that test returns no target; it is not an unconditional placeholder response. A hit only sets a temporary target highlight and `HIT` status; this prototype does not remove a target, award points, or maintain a gameplay shot result.
- The reticle is hidden by a `pointerleave` handler. There is no `pointerup` handler that explicitly hides it. The reported disappearance on finger lift may depend on the browser's touch/pointer event sequence; whether that behavior is intentional is not established by the code.
- Accepted pointer-down events trigger a brief cyan muzzle flash and a cosmetic vertical translation of the hand/blaster rendering. The source does not rotate the illustration. The shot feedback and hit test run on the same event, but the visual flash/recoil does not affect target positions, pointer coordinates, or hit detection.
- The rendered target includes rings outside the circular hit radius. Consequently, touching a visible outer ring could produce a miss under the current geometry, but the report does not say where within the visible target the finger landed.

### Unconfirmed explanations and hypotheses

- The reported target miss could reflect a touch outside the hit circle (including on decorative outer rings), a runtime coordinate/alignment issue, or another browser/device-specific condition. The available report does not distinguish these explanations.
- The reported upward tilt may be a perceived effect of the brief translation or another visual response; source inspection found no rotation. This does not invalidate the owner's observation, but the cause needs a recorded follow-up.
- The reported crosshair disappearance on finger lift is consistent with the observed session, but source inspection alone cannot establish which event hid it or whether that is the intended interaction.

## Issues and uncertainties

- Touching a visible target reportedly generated miss feedback. The exact target, tap point, reticle position, and whether a successful `HIT` was ever shown were not recorded; this is an unresolved behavior, not a confirmed hit-detection defect.
- Device/browser details, viewport size, zoom/display scale, and event sequence are unknown.
- The crosshair's release behavior and the additional visual responses need a more specific observation.
- No controlled repeat, center-versus-edge comparison, resize check, accessibility check, or representative booth-hardware test is recorded.

## Questions requiring further investigation

- Does a tap at the visible center of each target produce `HIT`, and how do taps near the visible outer ring compare?
- At touch-down, does the crosshair center match the actual touch point and the feedback location on the tested viewport?
- Which browser, operating system, device, viewport, zoom, and display scale were used?
- Does the reticle hide on `pointerleave`, on implicit touch pointer-capture release, or through another browser behavior? Is hiding on finger lift the intended product behavior?
- What were the additional visual responses, and what action/timing triggered each one?
- Does the owner want the source's translation-only recoil retained, or should the perceived upward tilt be reviewed before any change is proposed?

## Visual evidence

No screenshot was accessible in the project workspace: the repository contained no image file in the searched common formats, and no evidence directory existed before this record. No image was created or represented as a preserved original. The project owner should add the original screenshot manually as `docs/evidence/milestone-1/clutch-shot-prototype-v1.png` when it is available; keep that file as an immutable historical record and use a different filename for future captures.

**Archive naming clarification (2026-12-12):** The evidence archive now requests the original screenshot at `docs/evidence/milestone-1/prototype-v1.png`. The earlier filename above was only a suggested destination; neither filename currently exists in the repository. The planned recording `docs/evidence/milestone-1/prototype-v1-demo.mp4` is also not present and should be added only after an actual screen recording is produced. Preserve the original screenshot and recording without overwriting them.

## Current milestone status

Milestone 1 is implemented and has its first limited, owner-reported manual touchscreen interaction test. This record does not claim that all acceptance criteria passed, that touch alignment or target hits are correct, or that the prototype is accepted. The reported target miss and incomplete interaction details should be investigated and reviewed with the owner before deciding on any implementation change or proceeding to a later milestone. No game code was changed for this record.