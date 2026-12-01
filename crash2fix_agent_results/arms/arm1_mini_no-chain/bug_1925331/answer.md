## Anchoring frame
frame: #4
file:line: editor/libeditor/HTMLEditor.cpp:4388
source line:       *aNextOrAfterModifiedPoint.ContainerAs<nsIContent>());

## Violated condition
proposition: aNextOrAfterModifiedPoint.ContainerAs<nsIContent>() returns a non-null nsIContent* at the point it is dereferenced in HTMLEditor::EnsureNoFollowingUnnecessaryLineBreak()
reported failure: not stated
what the report's values imply: no explicit address/size is given; the stack shows a near-null access through nsINode::GetBoolFlag called by nsINode::IsContent() while ContainerAs<nsIContent>() is trying to treat the container as content, which is consistent with the EditorDOMPoint having a null container.
what was invalid but not visible at the crash line: aNextOrAfterModifiedPoint's container (mParent) was null (or otherwise not a valid nsINode), so the in-function MOZ_ASSERT(aNextOrAfterModifiedPoint.IsInContentNode()) was not true in the crashing build.

## Where it should have been established
file: editor/libeditor/HTMLEditorDeleteHandler.cpp
function: mozilla::HTMLEditor::AutoDeleteRangesHandler::HandleDeleteCollapsedSelectionAtWhiteSpaces
line: 2303 (call to EnsureNoFollowingUnnecessaryLineBreak)
why it fails: pointToPutCaret is updated across DOM mutations by AutoTrackDOMPoint; when the tracked container becomes invalid (removed/adopted), AutoTrackDOMPoint clears the EditorDOMPoint on scope exit. The code calls EnsureNoFollowingUnnecessaryLineBreak() without revalidating that pointToPutCaret is still in a content node, so the callee can dereference a null container via ContainerAs<nsIContent>().

## Explanation
HandleDeleteCollapsedSelectionAtWhiteSpaces computes a caret point and then performs deletion transactions that can remove or relocate the node containing that caret point. AutoTrackDOMPoint tracks pointToPutCaret across those mutations and may clear it if the container becomes disconnected or otherwise invalid. EnsureNoFollowingUnnecessaryLineBreak assumes the passed point is in a content node and immediately dereferences ContainerAs<nsIContent>(), so passing an invalid/cleared point can crash near null.

## Patch summary
Add a precondition check in HandleDeleteCollapsedSelectionAtWhiteSpaces to ensure pointToPutCaret is still in a content node before calling EnsureNoFollowingUnnecessaryLineBreak; if not, return NS_ERROR_EDITOR_UNEXPECTED_DOM_TREE.

## Where the patch executes
The new check runs immediately before the call into EnsureNoFollowingUnnecessaryLineBreak, i.e. before the container is dereferenced inside the callee. This is early enough to prevent entering the crashing code path with an invalid DOM point.

## Why a fix at the crash site would not work
A guard inside EnsureNoFollowingUnnecessaryLineBreak could avoid the crash, but the real contract violation is that the caller is passing an EditorDOMPoint that is no longer in a content node after DOM mutations. Validating at the call site keeps the editor's delete logic from proceeding with an invalid caret point.

## Plan history
Initial hypothesis did not change.
