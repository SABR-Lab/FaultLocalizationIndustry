## Anchoring frame
frame: #0
file:line: dom/base/nsFrameLoader.cpp:760
source line:   rv = CheckURILoad(mURIToLoad, mTriggeringPrincipal);

## Violated condition
proposition: nsFrameLoader::CheckURILoad is entered with mOwnerContent != nullptr (so mOwnerContent->NodePrincipal() and mOwnerContent->OwnerDoc() are valid to call)
reported failure: not stated
what the report's values imply: none given
what was invalid but not visible at the crash line: nsFrameLoader::mOwnerContent was null (or otherwise invalid) when CheckURILoad dereferenced it.

## Where it should have been established
file: dom/base/Document.cpp
function: Document::MaybeInitializeFinalizeFrameLoaders
line: 10034-10037
why it fails: the document defers starting loads by queueing nsFrameLoader objects in mInitializableFrameLoaders, but when the script runner fires it calls loader->ReallyStartLoading() without checking whether the loader has since been destroyed/detached (which clears mOwnerContent via StartDestroy/SetOwnerContent(nullptr)).

## Explanation
Document::InitializeFrameLoader queues a strong RefPtr to the nsFrameLoader for later initialization. If the owning element is removed and the loader begins destruction before the queued runner executes, StartDestroy clears mOwnerContent but the loader can still be present in mInitializableFrameLoaders. When the runner later calls ReallyStartLoadingInternal(), it re-enters CheckURILoad(), which unconditionally dereferences mOwnerContent and crashes.

## Patch summary
Skip queued frame loaders that are already dead or no longer have an owner content element before calling ReallyStartLoading().

## Where the patch executes
The new guard runs in Document::MaybeInitializeFinalizeFrameLoaders immediately before calling loader->ReallyStartLoading(), i.e. before CheckURILoad is reached and while we can still avoid dereferencing a null mOwnerContent.

## Why a fix at the crash site would not work
a fix at the crash site is correct because adding null checks inside CheckURILoad would avoid the immediate null dereference, but it would silently turn a broken lifecycle state into a security-check bypass/error path; the correct fix is to not start loads for already-destroyed/detached loaders.

## Plan history
Initial hypothesis unchanged.
