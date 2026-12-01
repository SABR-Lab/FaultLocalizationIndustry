## Anchoring frame
frame: #1
file:line: netwerk/wifi/nsWifiMonitor.cpp:384
source line:   for (auto& listener : mListeners) {

## Violated condition
proposition: In `nsWifiMonitor::CallWifiListeners`, the range-for iterator index `mIndex` was < `mListeners.Length()` on every iteration. It was not. `mListeners` shrank during the loop, so `ElementAt(mIndex)` ran with `mIndex >= Length()`.
reported failure: InvalidArrayIndex_CRASH in nsTArray_Impl<WifiListenerHolder>::ElementAt, reached from CallWifiListeners (nsWifiMonitor.cpp:384)
what the report's values imply: none given. The crash is the bounds check in `ElementAt`, which means the index was out of range when the iterator was dereferenced.
what was invalid but not visible at the crash line: The loop iterates the live member array `mListeners`. The body calls `listener.mListener->OnChange(...)`, which runs arbitrary listener code. That code can re-enter `nsWifiMonitor::StopWatching`, which calls `mListeners.RemoveElementAt(idx)`. The `ArrayIterator` still holds the old index and the old end position, so it is invalidated. The `listener` reference may also dangle.

## Where it should have been established
file: netwerk/wifi/nsWifiMonitor.cpp
function: nsWifiMonitor::CallWifiListeners
line: 384
also touched: none
why it fails: Nothing protects the iteration from mutation of `mListeners` by the `OnChange` callback. `StopWatching` (around line 235) removes an element while `CallWifiListeners` is still iterating. A geolocation listener that unregisters itself from inside `OnChange` is the likely trigger.

## Explanation
`CallWifiListeners` iterates `mListeners` directly and invokes `OnChange` on each listener. `OnChange` can reach `StopWatching`, which removes entries from `mListeners`. The array iterator then advances with a stale end and index, and its next dereference calls `ElementAt` with an index at or past the new length. That trips the bounds check and crashes.

## Patch summary
First collect the listeners that need notifying into a local array, marking `mHasSentData` on the real entries. Then call `OnChange` on the local, strong-ref'd copies, so callbacks can mutate `mListeners` safely.

## Where the patch executes
The snapshot loop runs before any `OnChange` call. That is the point where `mListeners` is still unmodified and the iteration is valid. The callbacks then run over the local array, which they cannot change, so the fix takes effect before the condition can become false.

## Why a fix at the crash site would not work
The bounds check in `ElementAt` is the crash site, and it cannot recover. The real defect is iterating a container that the loop body can mutate. A fix inside `ElementAt` would not help, because the iterator is already stale by then.

## Confidence
medium-high. I did not read `StopWatching` in full or any listener implementation. I did not confirm which listener re-enters `StopWatching`. A different producer of the shrinkage, such as `Close` or a shutdown path, would be handled by the same fix.

## Edit
FILE: netwerk/wifi/nsWifiMonitor.cpp
<<<<<<< SEARCH
  for (auto& listener : mListeners) {
    if (!listener.mHasSentData || aAccessPointsChanged) {
      listener.mHasSentData = true;
      listener.mListener->OnChange(aAccessPoints);
    }
  }
  return NS_OK;
}

nsresult nsWifiMonitor::PassErrorToWifiListeners(nsresult rv) {
=======
  // OnChange may call back into StopWatching and modify mListeners, so
  // snapshot the listeners to notify before calling out.
  nsTArray<RefPtr<nsIWifiListener>> listenersToNotify;
  for (auto& listener : mListeners) {
    if (!listener.mHasSentData || aAccessPointsChanged) {
      listener.mHasSentData = true;
      listenersToNotify.AppendElement(listener.mListener);
    }
  }
  for (auto& listener : listenersToNotify) {
    listener->OnChange(aAccessPoints);
  }
  return NS_OK;
}

nsresult nsWifiMonitor::PassErrorToWifiListeners(nsresult rv) {
>>>>>>> REPLACE
