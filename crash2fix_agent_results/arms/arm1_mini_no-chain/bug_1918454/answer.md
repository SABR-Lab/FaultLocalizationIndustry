## Anchoring frame
frame: #11
file:line: servo/components/style/values/computed/font.rs:105
source line:             value: (((self.value as u32) << (FRACTION_BITS as u32)) / (rhs.value as u32)) as u16,

## Violated condition
proposition: `rhs.value as u32 != 0` at the point `FixedPoint<u16, FRACTION_BITS>::div(self, rhs)` executes the division on `servo/components/style/values/computed/font.rs:105`.
reported failure: MOZ_CRASH(attempt to divide by zero)
what the report's values imply: none given
what was invalid but not visible at the crash line: `rhs` (the divisor) originated from a `ZoomFixedPoint` with `value == 0`, i.e. `Zoom::DOCUMENT`.

## Where it should have been established
file: servo/components/style/values/computed/box.rs
function: Zoom::inverted
line: 368-370
why it fails: `Zoom::inverted()` unconditionally computes `Self::ONE.0 / self.0`. But the `document` keyword is represented as `ZoomFixedPoint { value: 0 }` (see `Zoom::DOCUMENT`), and the call chain (`StyleBuilder::resolved_specified_zoom()` for `zoom: document`) can call `inverted()` on an inherited effective zoom that is still `document`, producing a zero divisor in `FixedPoint::div`.

## Explanation
`Zoom::DOCUMENT` uses a fixed-point value of 0. When style resolves `zoom: document`, `resolved_specified_zoom()` returns `inherited_effective_zoom().inverted()`. If the inherited effective zoom is still `document`, `Zoom::inverted()` attempts `1 / 0`, which reaches the fixed-point division implementation in `font.rs:105` and panics with divide-by-zero.

## Patch summary
Guard `Zoom::inverted()` against being called on `Zoom::DOCUMENT` by treating it as identity (`Zoom::ONE`) and adding a debug assertion to catch unexpected callers in debug builds.

## Where the patch executes
The new check runs inside `Zoom::inverted()` before the `FixedPoint` division is evaluated, so it executes before the divisor becomes observable as zero at `font.rs:105` and prevents the panic.

## Why a fix at the crash site would not work
Adding a guard in `FixedPoint::div` would either have to silently handle all zero divisors (hiding other bugs) or would still be too generic: the semantic invariant being violated is specific to `Zoom` (`document` must not reach arithmetic), not to all fixed-point divisions.

## Plan history
Hypothesis did not change.
