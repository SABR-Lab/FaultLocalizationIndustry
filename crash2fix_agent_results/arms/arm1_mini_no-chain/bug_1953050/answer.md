## Anchoring frame
frame: #0
file:line: layout/style/StyleSheet.cpp:1021
source line:   aSheet.mParentSheet = this;

## Violated condition
proposition: In StyleSheet::AppendStyleSheetSilently(StyleSheet& aSheet), the reference argument `aSheet` must refer to a valid, live StyleSheet object at the point we execute `aSheet.mParentSheet = this`.
reported failure: not stated
what the report's values imply: none given
what was invalid but not visible at the crash line: the `StyleSheet* sheet` obtained from `Servo_ImportRule_GetSheet(import)` in FixUpAfterInnerClone() could be null (or otherwise not a live object), but AppendStyleSheetSilently takes a reference and assumes a valid object.

## Where it should have been established
file: layout/style/StyleSheet.cpp
function: StyleSheet::FixUpAfterInnerClone
line: 1174-1177
why it fails: FixUpAfterInnerClone unconditionally calls AppendStyleSheetSilently(*sheet) after fetching `sheet` from Servo import rules. If Servo returns null for an unresolved/failed @import (or if the returned pointer is otherwise not safe to use at that point), we end up passing an invalid reference into AppendStyleSheetSilently and crashing when writing to `aSheet.mParentSheet`.

## Explanation
EnsureUniqueInner() clones the inner and then calls FixUpAfterInnerClone() to rebuild parent/child links for @import sheets. FixUpAfterInnerClone walks the servo rule list and queries each @import rule for its child sheet pointer. That pointer is assumed to be valid and immediately passed by reference into AppendStyleSheetSilently, which appends it and writes back the parent pointer; if the pointer is null/invalid, that write crashes.

## Patch summary
Add a non-debug runtime check in FixUpAfterInnerClone() to skip @import rules whose Servo child sheet pointer is null, avoiding calling AppendStyleSheetSilently with an invalid reference.

## Where the patch executes
The new `if (!sheet) break;` executes in StyleSheet::FixUpAfterInnerClone() immediately after obtaining `sheet` from Servo_ImportRule_GetSheet(import), i.e. before the call into AppendStyleSheetSilently where the crash occurs, so it runs in time.

## Why a fix at the crash site would not work
The crash site already has a `StyleSheet&` reference; if the caller passed an invalid pointer and it was dereferenced to form that reference, the callee cannot reliably detect or recover. The guard must be placed before forming the reference, at the point where the raw pointer is obtained.

## Plan history
Initial hypothesis did not change.
