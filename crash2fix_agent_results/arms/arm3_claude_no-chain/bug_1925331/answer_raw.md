## Anchoring frame
frame: #4
file:line: editor/libeditor/HTMLEditor.cpp:4388
source line:       *aNextOrAfterModifiedPoint.ContainerAs<nsIContent>());

## Violated condition
proposition: `aNextOrAfterModifiedPoint`, which is `pointToPutCaret` passed from HandleDeleteCollapsedSelectionAtWhiteSpaces, was set and in a content node when EnsureNoFollowingUnnecessaryLineBreak was called. It was an unset point, so `mContainer` was null.
reported failure: crash near null in EnsureNoFollowingUnnecessaryLineBreak; signature `EditorDOMPointBase<T>::ContainerAs`
what the report's values imply: `ContainerAs<nsIContent>()` called `FromNode` on a null `nsCOMPtr<nsINode>` container, which dereferences null at `nsINode.h:2016`.
what was invalid but not visible at the crash line: the receiver, the caller's `pointToPutCaret`. It is only filled by `MoveCaretPointTo` with `OnlyIfHasSuggestion`, so it stays unset when the white-space deletion returns no caret suggestion.

## Where it should have been established
file: editor/libeditor/HTMLEditorDeleteHandler.cpp
function: HTMLEditor::AutoDeleteRangesHandler::HandleDeleteCollapsedSelectionAtWhiteSpaces
line: 2300
also touched: none
why it fails: `pointToPutCaret` is only assigned if DeleteInclusiveNextWhiteSpace or DeletePreviousWhiteSpace suggests a caret. Otherwise it stays default-constructed and unset. The code then calls EnsureNoFollowingUnnecessaryLineBreak with it. The `IsSet()` check that would reject it sits after that call (line 2310).

## Explanation
The white-space deletion can return a CaretPoint with no suggestion, and `MoveCaretPointTo` with `OnlyIfHasSuggestion` then leaves `pointToPutCaret` unset. The handler passes that unset point straight to EnsureNoFollowingUnnecessaryLineBreak. That function calls `ContainerAs<nsIContent>()` on the null container and crashes. The handler already treats an unset point as an error, but it checks only after the call.

## Patch summary
Move the `IsSet()` check on `pointToPutCaret` ahead of the EnsureNoFollowingUnnecessaryLineBreak call. The unset case then returns the same error as before without reaching the null dereference.

## Where the patch executes
It runs in HandleDeleteCollapsedSelectionAtWhiteSpaces, right after the caret point is moved out and before the call into EnsureNoFollowingUnnecessaryLineBreak. The point is already unset at that moment, but the check only reads `IsSet()` and returns early, so it runs in time.

## Why a fix at the crash site would not work
A fix at the crash site could work as a guard, but it would hide the fact that the caller passed an unset point. Other callers are not shown to have this problem. The caller already treats an unset point as an error, so the check belongs there.

## Confidence
medium. I did not check whether other callers can pass an unset point. I also did not check whether falling back to the selection start would be better than returning an error. The patch keeps the existing error result.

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
>>>>>>> REPLACE
