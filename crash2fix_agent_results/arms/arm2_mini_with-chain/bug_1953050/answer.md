## Anchoring frame
frame: #0
file:line: layout/style/StyleSheet.cpp:1021
source line:   aSheet.mParentSheet = this;

## Violated condition
proposition: In StyleSheet::AppendStyleSheetSilently, the reference parameter `aSheet` must refer to a live `StyleSheet` object at the moment we execute `aSheet.mParentSheet = this`.
reported failure: not stated (the crash report only shows an odd "Crash reason" pointing at js::InternalCallOrConstruct).
what the report's values imply: none given.
what was invalid but not visible at the crash line: the `StyleSheet` object pointed to by `sheet` (from `Servo_ImportRule_GetSheet(import)`) was likely already freed / otherwise invalid, so writing `mParentSheet` faulted.

## Where it should have been established
file: layout/style/StyleSheet.cpp
function: StyleSheet::FixUpAfterInnerClone
line: 1175
why it fails: FixUpAfterInnerClone retrieves the imported child sheet as a raw pointer via `Servo_ImportRule_GetSheet(import)` and immediately passes it by reference to AppendStyleSheetSilently, without first taking a strong reference to keep it alive across the mutation.

## Explanation
While cloning a sheet inner, FixUpAfterInnerClone walks the Servo rule list and re-creates the outer-side child list for @import rules. The child sheet pointer comes out of Servo as a raw `StyleSheet*`, but there is no local strong reference in this function to ensure the object remains alive. If the child sheet is concurrently/unexpectedly released (e.g. during clone / rule-list fixups / CC interactions), `AppendStyleSheetSilently(*sheet)` ends up dereferencing a dangling pointer and crashes when writing `aSheet.mParentSheet`.

## Patch summary
Hold the imported child sheet in a `RefPtr<StyleSheet>` in FixUpAfterInnerClone before calling AppendStyleSheetSilently, ensuring the sheet stays alive for the duration of the parent-link update.

## Where the patch executes
The new `RefPtr<StyleSheet> sheet = ...` executes in StyleSheet::FixUpAfterInnerClone, before the call to `AppendStyleSheetSilently(*sheet)`, i.e. before the point where the dangling pointer would be dereferenced.

## Why a fix at the crash site would not work
AppendStyleSheetSilently receives `StyleSheet&`; if the reference already refers to freed memory, any attempt to “check” state inside AppendStyleSheetSilently would still touch invalid memory (and may crash before the check). The lifetime needs to be secured at the call site when the raw pointer is produced.

## Plan history
Initial hypothesis (dangling imported sheet pointer not kept alive) remained unchanged.
