## Anchoring frame
frame: #1
file:line: netwerk/wifi/nsWifiMonitor.cpp:384
source line:   for (auto& listener : mListeners) {

## Violated condition
proposition: nsWifiMonitor::mListeners is not modified (no elements added/removed) while nsWifiMonitor::CallWifiListeners is iterating it with `for (auto& listener : mListeners)`.
reported failure: EXCEPTION_BREAKPOINT (InvalidArrayIndex_CRASH)
what the report's values imply: no index/length values were included in the report text; the signature shows nsTArray_Impl<WifiListenerHolder>::ElementAt crashed, which only happens when the iterator index is >= mListeners.Length().
what was invalid but not visible at the crash line: the ArrayIterator's internal index no longer matched the current length of mListeners because mListeners was mutated during iteration.

## Where it should have been established
file: netwerk/wifi/nsWifiMonitor.cpp
function: nsWifiMonitor::CallWifiListeners
line: 379
why it fails: CallWifiListeners calls out to listener.mListener->OnChange(...) while iterating mListeners. That callback can synchronously re-enter nsWifiMonitor::StopWatching()/StartWatching() on the main thread and mutate mListeners, invalidating the range-for iterator and causing an out-of-bounds ElementAt on the next loop step.

## Explanation
CallWifiListeners runs on the main thread and iterates mListeners using a range-for loop, which relies on mListeners' length remaining stable. During the loop it invokes nsIWifiListener::OnChange, an external callback. If that callback removes a listener (via StopWatching), mListeners shrinks while the iterator's index continues to advance, and the next dereference hits ElementAt with an index >= the new Length(), triggering InvalidArrayIndex_CRASH.

## Patch summary
Iterate over a snapshot of listener objects instead of the live mListeners array, and for each snapshot entry look up its current holder in mListeners before updating mHasSentData and calling OnChange.

## Where the patch executes
The snapshot is taken at the start of nsWifiMonitor::CallWifiListeners, before the first OnChange callback can run. This ensures iteration is over a stable list even if callbacks mutate mListeners.

## Why a fix at the crash site would not work
a fix at the crash site would require suppressing the bounds check in nsTArray/ArrayIterator, which would turn a safe crash into memory-unsafe behavior. The correct fix is to avoid iterator invalidation by preventing mutation-sensitive iteration in CallWifiListeners.

## Plan history
Hypothesis did not change.
