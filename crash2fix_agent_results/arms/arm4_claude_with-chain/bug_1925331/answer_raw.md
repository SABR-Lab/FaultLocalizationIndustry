## Anchoring frame
frame: #4
file:line: editor/libeditor/HTMLEditor.cpp:4388
source line:       *aNextOrAfterModifiedPoint.ContainerAs<nsIContent>());

## Violated condition
proposition: `aNextOrAfterModifiedPoint` (the caller's `pointToPutCaret`) is set and its container is a content node. In the crash it was an unset `EditorDOMPoint`, so `ContainerAs<nsIContent>()` returned null and `nsINode::IsContent()` read `mBoolFlags` through a null pointer.
reported failure: "crash near null in [@ mozilla::HTMLEditor::EnsureNoFollowingUnnecessaryLineBreak]", signature `mozilla::EditorDOMPointBase<T>::ContainerAs`
what the report's values imply: the faulting read is in `nsINode::GetBoolFlag` called from `FromNode`, so the container node pointer is null or near null. That means the point is unset.
what was invalid but not visible at the crash line: `pointToPutCaret` in `HandleDeleteCollapsedSelectionAtWhiteSpaces`. It is only filled when `MoveCaretPointTo(..., OnlyIfHasSuggestion, ...)` actually has a suggested caret point. Only a `MOZ_ASSERT` guards it in the callee, and that is compiled out in release builds.

## Where it should have been established
file: editor/libeditor/HTMLEditorDeleteHandler.cpp
function: HTMLEditor::AutoDeleteRangesHandler::HandleDeleteCollapsedSelectionAtWhiteSpaces
line: 2300
also touched: none
why it fails: `pointToPutCaret` starts out unset. It is assigned only if `DeleteInclusiveNextWhiteSpace` or `DeletePreviousWhiteSpace` returns a caret suggestion. When there is none, the point stays unset and is passed straight to `EnsureNoFollowingUnnecessaryLineBreak`. The `IsSet()` check that would catch this sits at line 2310, after that call.

## Explanation
`HandleDeleteCollapsedSelectionAtWhiteSpaces` deletes white space and moves the returned caret point into `pointToPutCaret` only if a suggestion exists. If it does not, the point is still unset. The function then calls `EnsureNoFollowingUnnecessaryLineBreak` with it, and in release builds the callee's `MOZ_ASSERT(IsInContentNode())` does nothing. `ContainerAs<nsIContent>()` returns null, and dereferencing it to call `IsContent()` crashes. The function already treats an unset point as `NS_ERROR_EDITOR_UNEXPECTED_DOM_TREE`, but only after the crashing call.

## Patch summary
Move the `pointToPutCaret.IsSet()` check so it runs before the `EnsureNoFollowingUnnecessaryLineBreak` call. The error result is the same as before, so behaviour is otherwise unchanged.

## Where the patch executes
The check runs right after the white-space deletion fills `pointToPutCaret`, where the point first becomes unset. It runs before the call into `EnsureNoFollowingUnnecessaryLineBreak`, so it is in time.

## Why a fix at the crash site would not work
Adding a null check in `EnsureNoFollowingUnnecessaryLineBreak` would not repair the caller's invalid state, because the crash is the call itself with an unset point. The caller already has the correct error handling; it only runs it too late.

## Confidence
medium. I did not read the other callers (lines 2462, 2586 and others in this file) to see whether they have the same ordering problem. I also did not check whether `AutoTrackDOMPoint` can unset the point inside the callee.

## Edit
FILE: editor/libeditor/HTMLEditorDeleteHandler.cpp
<<<<<<< SEARCH
  {
    AutoTrackDOMPoint trackPointToPutCaret(aHTMLEditor.RangeUpdaterRef(),
                                           &pointToPutCaret);
    nsresult rv = aHTMLEditor.EnsureNoFollowingUnnecessaryLineBreak(
        pointToPutCaret, aEditingHost);
    if (NS_FAILED(rv)) {
      NS_WARNING("HTMLEditor::EnsureNoFollowingUnnecessaryLineBreak() failed");
      return Err(rv);
    }
  }
  if (NS_WARN_IF(!pointToPutCaret.IsSet())) {
    return Err(NS_ERROR_EDITOR_UNEXPECTED_DOM_TREE);
  }

  const auto newCaretPosition =
      aHTMLEditor.GetFirstSelectionStartPoint<EditorDOMPoint>();
  if (MOZ_UNLIKELY(!newCaretPosition.IsSet())) {
    NS_WARNING("There was no selection range");
    return Err(NS_ERROR_EDITOR_UNEXPECTED_DOM_TREE);
  }
  Result<CaretPoint, nsresult> caretPointOrError =
      aHTMLEditor.InsertBRElementIfHardLineIsEmptyAndEndsWithBlockBoundary(
          newCaretPosition);
=======
  if (NS_WARN_IF(!pointToPutCaret.IsSet())) {
    return Err(NS_ERROR_EDITOR_UNEXPECTED_DOM_TREE);
  }
  {
    AutoTrackDOMPoint trackPointToPutCaret(aHTMLEditor.RangeUpdaterRef(),
                                           &pointToPutCaret);
    nsresult rv = aHTMLEditor.EnsureNoFollowingUnnecessaryLineBreak(
        pointToPutCaret, aEditingHost);
    if (NS_FAILED(rv)) {
      NS_WARNING("HTMLEditor::EnsureNoFollowingUnnecessaryLineBreak() failed");
      return Err(rv);
    }
  }
  if (NS_WARN_IF(!pointToPutCaret.IsSet())) {
    return Err(NS_ERROR_EDITOR_UNEXPECTED_DOM_TREE);
  }

  const auto newCaretPosition =
      aHTMLEditor.GetFirstSelectionStartPoint<EditorDOMPoint>();
  if (MOZ_UNLIKELY(!newCaretPosition.IsSet())) {
    NS_WARNING("There was no selection range");
    return Err(NS_ERROR_EDITOR_UNEXPECTED_DOM_TREE);
  }
  Result<CaretPoint, nsresult> caretPointOrError =
      aHTMLEditor.InsertBRElementIfHardLineIsEmptyAndEndsWithBlockBoundary(
          newCaretPosition);
>>>>>>> REPLACE
