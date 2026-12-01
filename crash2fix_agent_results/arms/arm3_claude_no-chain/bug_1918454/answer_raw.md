## Anchoring frame
frame: #11
file:line: servo/components/style/values/computed/font.rs:105
source line:             value: (((self.value as u32) << (FRACTION_BITS as u32)) / (rhs.value as u32)) as u16,

## Violated condition
proposition: In `Zoom::inverted`, `self.0.value` (the divisor `rhs.value`) was 0. This happens when `inherited_effective_zoom()` is 0 because a `zoom: document` element inherits an effective zoom of 0.
reported failure: "MOZ_CRASH(attempt to divide by zero)"
what the report's values imply: The divisor is a `FixedPoint<u16, 6>` with raw value 0. It is the inherited effective zoom (`self.inherited_style.effective_zoom`), reached through `resolved_specified_zoom` at the `zoom.is_document()` branch.
what was invalid but not visible at the crash line: The `effective_zoom` field of the parent style is 0. The doc comment on `Zoom::DOCUMENT` says the `document` value can never appear in `effective_zoom`. The crash line only shows the divide. The bad value was produced earlier, when the parent's effective zoom was computed.

## Where it should have been established
file: servo/components/style/values/computed/box.rs
function: Zoom::compute_effective
line: 389
also touched: none
why it fails: `compute_effective` returns `Zoom(self.0 * specified.0)`. The `Mul` impl computes `(a*b) >> 6` on u16 with 6 fraction bits, so small zooms round to raw 0. For example, nested `zoom: 0.1` gives 6*6>>6 = 0, and a single tiny zoom such as 0.001 also gives 0 in `to_computed_value`. That value is the `DOCUMENT` sentinel. Only the `specified == DOCUMENT` input is guarded, not a product that comes out as 0, so a 0 effective zoom is stored. A descendant with `zoom: document` then calls `inverted()` on it and divides by zero.

## Explanation
`compute_zoom` stores `inherited_effective_zoom.compute_effective(specified_zoom)` as the effective zoom. The fixed-point multiply can underflow to 0, which breaks the invariant that effective zoom is never `DOCUMENT`/0. A descendant with `zoom: document` runs `recompute_font_size_for_zoom_change`. That calls `resolved_specified_zoom`, which calls `inherited_effective_zoom().inverted()`, and that divides by the 0 raw value and panics.

## Patch summary
Clamp the product in `compute_effective` to a minimum raw value of 1, so an effective zoom can never be the 0/`DOCUMENT` sentinel.

## Where the patch executes
It runs in `compute_effective`, which `compute_zoom` calls when the element's effective zoom is computed. That is before the value is stored and before any descendant calls `inverted()`. The condition is restored at the point it first becomes false, so the patch runs in time.

## Why a fix at the crash site would not work
A guard inside `FixedPoint::div` would only hide the symptom, and it would return a meaningless inverse for a zoom that should never have been 0. The fix belongs where the invalid effective zoom is produced.

## Confidence
medium. I did not check the C++ side that reads `effective_zoom`, or the single-element case where `to_computed_value` returns a tiny nonzero zoom that rounds to the `DOCUMENT` sentinel. The nested-multiply underflow is the path I traced.

## Edit
FILE: servo/components/style/values/computed/box.rs
<<<<<<< SEARCH
        Zoom(self.0 * specified.0)
    }
=======
        let mut result = self.0 * specified.0;
        // The fixed-point product can underflow to 0, which is the `document` sentinel and must
        // never appear in an effective zoom (it can't be inverted).
        result.value = result.value.max(1);
        Zoom(result)
    }
>>>>>>> REPLACE
