## Anchoring frame
frame: #1
file:line: layout/style/StyleSheet.cpp:1177
source line:         AppendStyleSheetSilently(*sheet);

## Violated condition
proposition: In `StyleSheet::FixUpAfterInnerClone`, for an `@import` rule at index i, `sheet` (the result of `Servo_ImportRule_GetSheet(import)`) is non-null when it is passed to `AppendStyleSheetSilently(*sheet)`. It is null, so `aSheet.mParentSheet = this` at line 1021 writes through a null reference.
reported failure: `) /gecko/js/src/vm/Interpreter.cpp:589:12` (crash reason). This is the JS call frame and carries no information about the fault.
what the report's values imply: none given. The crash is in `AppendStyleSheetSilently` at StyleSheet.cpp:1021, called from `FixUpAfterInnerClone` while `cssRules` is being read.
what was invalid but not visible at the crash line: The argument `aSheet` is a reference built from a null pointer. `Servo_ImportRule_GetSheet` returns null when the import's `ImportSheet` is `Pending` or `Refused`, or is a null `Sheet`. `ImportSheet::deep_clone_with_lock` (import_rule.rs:102-103) preserves those states in the cloned rule. Only `MOZ_ASSERT(sheet)` guards this, and it is compiled out in the opt build.

## Where it should have been established
file: layout/style/StyleSheet.cpp
function: StyleSheet::FixUpAfterInnerClone
line: 1176
also touched: none
why it fails: The loop assumes every `@import` rule in the cloned contents has a real child sheet, and asserts this only in debug builds. A cloned `@import` whose sheet is `Pending` or `Refused` has none, because `Servo_ImportRule_GetSheet` returns null. The null is dereferenced and written to unchecked.

## Explanation
`cssRules` is read on a sheet that shares its inner, so `EnsureUniqueInner` clones the inner. The clone deep-copies the Servo contents. For each `@import`, a loaded sheet is cloned, but a `Pending` or `Refused` import stays without a sheet. `FixUpAfterInnerClone` then walks the cloned rules and calls `Servo_ImportRule_GetSheet`, which returns null for those imports. It passes `*sheet` to `AppendStyleSheetSilently`, which writes `aSheet.mParentSheet` through the null reference and crashes. This happens during DOMContentLoaded, when imports can still be pending.

## Patch summary
Skip `@import` rules that have no child sheet when rebuilding the child list. A rule with no sheet has no child to link, so there is nothing to append.

## Where the patch executes
It runs inside the `Import` case of the loop in `FixUpAfterInnerClone`, after `Servo_ImportRule_GetSheet` returns and before `AppendStyleSheetSilently` is called. That is before the null reference is used, so it runs in time.

## Why a fix at the crash site would not work
A guard inside `AppendStyleSheetSilently` is too late, because the caller has already dereferenced the null pointer to form `*sheet`. The caller is where a missing sheet is a legitimate state, so the check belongs there.

## Confidence
medium. I confirmed that the null return paths exist. I could not confirm from the report which of `Pending` or `Refused` it was. The fix handles both, since both give a null sheet.

## Edit
FILE: layout/style/StyleSheet.cpp
<<<<<<< SEARCH
        MOZ_ASSERT(sheet);
        AppendStyleSheetSilently(*sheet);
=======
        if (!sheet) {
          // Pending or refused imports have no child sheet to link up.
          break;
        }
        AppendStyleSheetSilently(*sheet);
>>>>>>> REPLACE
