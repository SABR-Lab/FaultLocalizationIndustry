## Anchoring frame
frame: #11
file:line: servo/components/style/values/computed/font.rs:105
source line:             value: (((self.value as u32) << (FRACTION_BITS as u32)) / (rhs.value as u32)) as u16,

## Violated condition
proposition: In `Zoom::inverted`, `self.0.value` (the inherited effective zoom, `inherited_style.effective_zoom`) was nonzero. It was 0, which is the same bit pattern as `Zoom::DOCUMENT`.
reported failure: MOZ_CRASH(attempt to divide by zero)
what the report's values imply: The divisor `rhs.value` is the raw fixed-point value of `self`, the inherited effective zoom, so that zoom is 0.
what was invalid but not visible at the crash line: `effective_zoom` is documented as never being `document` (box.rs:350-351), and it was 0. It is computed in `Cascade::compute_zoom` via `Zoom::compute_effective`. The fall-through `Zoom(self.0 * specified.0)` multiplies two u16 fixed-point values with a right shift, so two small non-one zooms (for example 0.01 * 0.01) round down to 0. A descendant with `zoom: document` then calls `resolved_specified_zoom()`, which calls `inherited_effective_zoom().inverted()`, and that divides by 0.

## Where it should have been established
file: servo/components/style/values/computed/box.rs
function: Zoom::compute_effective
line: 389
also touched: none
why it fails: The product of two nonzero fixed-point zooms is not clamped. It can truncate to 0, which makes the stored effective zoom indistinguishable from `DOCUMENT` and breaks the invariant that an effective zoom is never 0. Nothing downstream re-checks it before `inverted()`.

## Explanation
An ancestor's effective zoom is computed as the product of the inherited effective zoom and the specified zoom. With small zooms the fixed-point multiply truncates to 0. That 0 is stored in `effective_zoom` and inherited by children. When a child (here the anonymous-content subtree styled in `StyleNewSubtree`) has `zoom: document`, `resolved_specified_zoom` calls `inverted()` on the inherited zoom of 0. `inverted()` divides `ONE / 0` in `FixedPoint::div`, which panics.

## Patch summary
Clamp the product in `compute_effective` to at least one fixed-point unit, so an effective zoom is never 0.

## Where the patch executes
The patch runs in `compute_zoom`, during the cascade of the ancestor element, when `effective_zoom` is first assigned. That is before the 0 is stored and long before any descendant calls `inverted()`, so it runs in time.

## Why a fix at the crash site would not work
Guarding `div` or `inverted` would only hide the symptom and still leave an invalid effective zoom of 0 that is conflated with `DOCUMENT`. The effective zoom itself must never be 0.

## Confidence
medium. I did not check how `ZoomFixedPoint` is defined (width and fraction bits), so I could not confirm that u16 truncation is the only way to reach 0. Other routes may exist, such as `to_computed_value` mapping a tiny nonzero zoom to 0, which then reads as `document`.

## Edit
FILE: servo/components/style/values/computed/box.rs
<<<<<<< SEARCH
        Zoom(self.0 * specified.0)
    }
=======
        let mut result = self.0 * specified.0;
        // The fixed-point product can underflow to 0, which is the `document` value and can't
        // be inverted. Effective zooms must never be 0.
        if result.value == 0 {
            result.value = 1;
        }
        Zoom(result)
    }
>>>>>>> REPLACE
