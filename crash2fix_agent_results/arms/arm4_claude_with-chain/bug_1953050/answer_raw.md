## Anchoring frame
frame: #0
file:line: layout/style/StyleSheet.cpp:1021
source line:   aSheet.mParentSheet = this;

## Violated condition
proposition: In `FixUpAfterInnerClone`, the pointer `sheet` returned by `Servo_ImportRule_GetSheet(import)` is non-null for every `@import` rule. It is null for a Pending or Refused import. `AppendStyleSheetSilently(*sheet)` then writes `aSheet.mParentSheet` through a null reference.
reported failure: Crash [@ AppendStyleSheetSilently]; the crash reason shown (`Interpreter.cpp:589:12`) is not informative.
what the report's values imply: none given. The write is at the first dereference of `aSheet`, which fits a null or invalid `aSheet`.
what was invalid but not visible at the crash line: the argument `aSheet` is `*sheet`, where `sheet` is a null `StyleSheet*`. The only guard is `MOZ_ASSERT(sheet)` at StyleSheet.cpp:1176, which is compiled out in release and fuzzing-opt builds. `Servo_ImportRule_GetSheet` returns null through `ImportSheet::as_sheet()` for `Pending` and `Refused` (glue.rs:2860-2865, import_rule.rs:59-70). `ImportSheet::deep_clone_with_lock` preserves those variants (import_rule.rs:102-103), so a cloned inner contains import rules with no sheet.

## Where it should have been established
file: layout/style/StyleSheet.cpp
function: StyleSheet::FixUpAfterInnerClone
line: 1174
also touched: none
why it fails: `FixUpAfterInnerClone` treats every `@import` rule as having a child sheet and relies on a debug-only assert. `CSSImportRule.cpp` already treats a null child sheet as valid (`if (mChildSheet)`). The `Pending` and `Refused` variants can reach this function with a null sheet, so the non-null assumption is never enforced.

## Explanation
`GetCssRulesInternal` calls `EnsureUniqueInner` when `mRuleList` is null, which clones the inner with `Servo_StyleSheet_Clone`. The clone keeps import rules whose `ImportSheet` is `Pending` or `Refused`. `FixUpAfterInnerClone` then iterates the cloned rules and gets a null sheet from `Servo_ImportRule_GetSheet`. It passes `*sheet` to `AppendStyleSheetSilently`, which writes `aSheet.mParentSheet = this` through the null reference and crashes.

## Patch summary
In `FixUpAfterInnerClone`, skip import rules that have no child sheet instead of asserting. The loop still reaches the next rule.

## Where the patch executes
It runs in `FixUpAfterInnerClone`, right after `Servo_ImportRule_GetSheet` returns and before the call into `AppendStyleSheetSilently`. That is before the null reference is created and dereferenced, so it runs in time.

## Why a fix at the crash site would not work
`AppendStyleSheetSilently` receives a reference, and the null dereference happens when the caller forms `*sheet`. A check inside the callee would also fail to say whether skipping the rule is correct. The caller knows that a sheetless import has nothing to append.

## Confidence
medium. I did not trace how the fuzzer produced a `Pending` or `Refused` import in a sheet whose inner is later cloned. A different invalid but non-null sheet pointer would not be fixed by this change, but the null case is confirmed from the source.

## Edit
FILE: layout/style/StyleSheet.cpp
<<<<<<< SEARCH
        auto* sheet =
            const_cast<StyleSheet*>(Servo_ImportRule_GetSheet(import));
        MOZ_ASSERT(sheet);
        AppendStyleSheetSilently(*sheet);
        break;
=======
        auto* sheet =
            const_cast<StyleSheet*>(Servo_ImportRule_GetSheet(import));
        if (!sheet) {
          // Pending or refused @import rules have no child sheet.
          break;
        }
        AppendStyleSheetSilently(*sheet);
        break;
>>>>>>> REPLACE
