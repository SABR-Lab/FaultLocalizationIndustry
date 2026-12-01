## Anchoring frame
frame: #0
file:line: dom/base/nsINode.h:2016
source line:     return mBoolFlags & (1 << name);

## Violated condition
proposition: `aNextOrAfterModifiedPoint.ContainerAs<nsIContent>()` returns a non-null `nsIContent*` (i.e. `aNextOrAfterModifiedPoint` is set and its container `mParent` is a live content node) at the point `HTMLEditor::EnsureNoFollowingUnnecessaryLineBreak` dereferences it.
reported failure: not stated
what the report's values imply: none given
what was invalid but not visible at the crash line: `aNextOrAfterModifiedPoint.mParent` was null (unset `EditorDOMPoint`) or otherwise invalid, causing `nsINode::IsContent()` to read boolean flags from a bad `this` pointer.

## Where it should have been established
file: editor/libeditor/HTMLEditorDeleteHandler.cpp
function: mozilla::HTMLEditor::AutoDeleteRangesHandler::HandleDeleteCollapsedSelectionAtWhiteSpaces
line: 2303 (call site), missing validation immediately before it
why it fails: `pointToPutCaret` is filled by `CaretPoint::MoveCaretPointTo(..., {OnlyIfHasSuggestion, OnlyIfTransactionsAllowedToDoIt})` but the boolean return value is ignored. When there is no caret suggestion (or selection changes are not allowed), `pointToPutCaret` remains unset, yet is still passed to `EnsureNoFollowingUnnecessaryLineBreak`, which assumes an in-content container.

## Explanation
`HandleDeleteCollapsedSelectionAtWhiteSpaces` deletes whitespace and tries to obtain a new caret point via `MoveCaretPointTo`, but that call is allowed to fail without writing to the output `EditorDOMPoint`. The code then unconditionally calls `EnsureNoFollowingUnnecessaryLineBreak(pointToPutCaret, ...)`, which immediately dereferences `*pointToPutCaret.ContainerAs<nsIContent>()`. If `pointToPutCaret` is unset, `ContainerAs` asserts only in debug; in opt builds the null/invalid container flows into `nsINode::IsContent()` and crashes while reading `mBoolFlags`.

## Patch summary
Add an early check for `pointToPutCaret.IsSet()` before calling `EnsureNoFollowingUnnecessaryLineBreak`, returning `NS_ERROR_EDITOR_UNEXPECTED_DOM_TREE` when the caret point was not provided.

## Where the patch executes
It runs in `HandleDeleteCollapsedSelectionAtWhiteSpaces` immediately after attempting to populate `pointToPutCaret` and before the call that dereferences it in `EnsureNoFollowingUnnecessaryLineBreak`, i.e. while the bad state (unset point) is still avoidable.

## Why a fix at the crash site would not work
A guard inside `EnsureNoFollowingUnnecessaryLineBreak` would be a last-ditch safety check, but the real contract violation is passing an unset `EditorDOMPoint` from the delete handler. Fixing the caller keeps the precondition (`IsInContentNode()`) true for all consumers and avoids repeating guards elsewhere.

## Plan history
Initial hypothesis remained unchanged: the delete handler ignored failure of `MoveCaretPointTo`, allowing an unset DOM point to reach `ContainerAs<nsIContent>()`.
