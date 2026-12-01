## Anchoring frame
frame: #36
file:line: layout/style/ServoStyleSet.cpp:897
source line:       Servo_TraverseSubtree(aRoot, mRawData.get(), &snapshots, flags);

## Violated condition
proposition: In `style::values::computed::box_::Zoom::inverted`, the receiver `self` must not be the `document` keyword (i.e. its inner `ZoomFixedPoint.value` must be non-zero) when computing `Self::ONE.0 / self.0`.
reported failure: Hit MOZ_CRASH(attempt to divide by zero) at servo/components/style/values/computed/font.rs:105
what the report's values imply: The panic is Rust's division-by-zero in `FixedPoint<u16>::div` at `... / (rhs.value as u32)` (font.rs:105), which implies `rhs.value == 0`. From the caller (`Zoom::inverted` at box.rs:369), `rhs` is the `ZoomFixedPoint` inside `self`, so `self` was `Zoom::DOCUMENT`.
what was invalid but not visible at the crash line: The invalid state was the computed/inherited zoom value being the `document` keyword (stored as fixed-point 0) at the moment `resolved_specified_zoom()` tried to invert it.

## Where it should have been established
file: servo/components/style/properties/properties.mako.rs
function: resolved_specified_zoom
line: 2726
why it fails: When `specified_zoom()` is `document`, the function unconditionally returns `self.inherited_effective_zoom().inverted()`. That assumes inherited effective zoom is a numeric zoom. However, for initial / style-root inherited styles `inherited_style.effective_zoom` can also be `Zoom::DOCUMENT` (0), and inverting that triggers division-by-zero.

## Explanation
During cascading we recompute font sizes using `builder.resolved_specified_zoom()`. If the element specifies `zoom: document`, `resolved_specified_zoom()` tries to derive a numeric zoom by inverting the inherited effective zoom. In the crashing case the inherited effective zoom was also `document` (represented as 0), so `Zoom::inverted()` divided `1 / 0` via `FixedPoint<u16>::div`, panicking.

## Patch summary
Teach `resolved_specified_zoom()` to treat an inherited `document` effective zoom as `Zoom::ONE` instead of inverting it, avoiding the divide-by-zero and producing a sensible default.

## Where the patch executes
The new guard runs inside `resolved_specified_zoom()` before calling `inherited.inverted()`, i.e. before the fixed-point division occurs. This is early enough because it prevents constructing the invalid divisor (`rhs.value == 0`) that would otherwise reach `FixedPoint<u16>::div`.

## Why a fix at the crash site would not work
A guard inside `FixedPoint<u16>::div` could avoid the panic, but it would be papering over an invalid semantic state (treating `zoom: document` as a numeric zoom). The correct place to handle `document` is where we decide what `resolved_specified_zoom()` means.

## Plan history
Initial hypothesis (inherited effective zoom can be `document` and gets inverted) stayed unchanged.
