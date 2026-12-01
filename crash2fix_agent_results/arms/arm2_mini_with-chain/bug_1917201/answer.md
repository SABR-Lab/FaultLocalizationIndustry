## Anchoring frame
frame: #1
file:line: xpcom/ds/nsTArray.h:1207
source line:       mozilla::detail::InvalidArrayIndex_CRASH(aIndex, Length());

## Violated condition
proposition: During `nsWifiMonitor::CallWifiListeners`, the range-for iterator over `mListeners` must only dereference indices `mIndex` such that `mIndex < mListeners.Length()`; this was false because `mListeners` was mutated (shrunk) re-entrantly during the loop.
reported failure: EXCEPTION_BREAKPOINT
what the report's values imply: none given (no concrete index/length values were included), but the signature shows `InvalidArrayIndex_CRASH(aIndex, Length())`, which only happens when `aIndex >= Length()`.
what was invalid but not visible at the crash line: the iterator state (`mozilla::ArrayIterator`'s `mIndex`) was stale relative to the current `mListeners.Length()` after a re-entrant removal from `mListeners`.

## Where it should have been established
file: netwerk/wifi/nsWifiMonitor.cpp
function: nsWifiMonitor::CallWifiListeners
line: 384
why it fails: The loop `for (auto& listener : mListeners)` calls `listener.mListener->OnChange(aAccessPoints)`. That callback can synchronously call back into `nsWifiMonitor` (notably `StopWatching`) and remove an element from `mListeners`, invalidating the `nsTArray` iterator so the next dereference triggers the out-of-bounds check in `ElementAt()`.

## Explanation
`CallWifiListeners` iterated `mListeners` directly with a range-for, which uses `nsTArray` iterators that assume the underlying array is not structurally modified during iteration. If a listener unregisters itself (or another listener) from within `OnChange`, `StopWatching` removes an element from `mListeners` and shrinks the array. The loop then continues with a now-out-of-range iterator index, and dereferencing it calls `ElementAt(mIndex)`, which crashes when `mIndex >= Length()`.

## Patch summary
Change `CallWifiListeners` to iterate over a snapshot list of `nsIWifiListener` pointers, and before notifying each one, confirm it is still present in `mListeners` and update `mHasSentData` on the current holder.

## Where the patch executes
The snapshot is taken at the start of `CallWifiListeners`, before any `OnChange` calls can re-enter and mutate `mListeners`, so it runs while the iteration precondition (stable container during iteration) is still true.

## Why a fix at the crash site would not work
The crash site is the generic bounds check inside `nsTArray::ElementAt`; changing it would only mask memory safety issues and would not prevent the iterator from becoming invalid. The right fix is to prevent re-entrant mutation from invalidating the iteration.

## Plan history
No hypothesis changes; the initial hypothesis (re-entrant mutation of `mListeners` during listener callbacks) remained consistent with the source.
