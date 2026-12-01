## Anchoring frame
frame: #1
file:line: netwerk/wifi/nsWifiMonitor.cpp:384
source line: `  for (auto& listener : mListeners) {`

## Violated condition
proposition: In `nsWifiMonitor::CallWifiListeners`, the range-for iterator index into `mListeners` was less than `mListeners.Length()` at every iteration. It was not, because `listener.mListener->OnChange()` re-entered and removed elements from `mListeners`.
reported failure: InvalidArrayIndex_CRASH from `nsTArray_Impl<WifiListenerHolder>::ElementAt`, reached through `ArrayIterator` at nsWifiMonitor.cpp:384
what the report's values imply: none given. The iterator index was at or past the current length, so the array shrank during iteration.
what was invalid but not visible at the crash line: the array being iterated is mutated by `StopWatching` (`mListeners.RemoveElementAt(idx)`, line 235). A listener's `OnChange` can reach `StopWatching` on the main thread, for example a geolocation provider that stops watching once it gets a result. The `ArrayIterator` holds a fixed end index and the array's address, so it then reads out of bounds.

## Where it should have been established
file: netwerk/wifi/nsWifiMonitor.cpp
function: nsWifiMonitor::CallWifiListeners
line: 384
also touched: none
why it fails: the loop assumes `mListeners` is stable while it calls out to listener code. `OnChange` can synchronously call `StopWatching`, which shrinks `mListeners`, and the iterator's cached end index is then past the new length.

## Explanation
`DoScan` dispatches `CallWifiListeners` to the main thread. It iterates `mListeners` with a range-for loop and calls `OnChange` on each listener. A listener can respond by calling `StopWatching`, which removes its holder from `mListeners`. The array is now shorter than the iterator expects. On the next step the iterator calls `ElementAt` with an index that is out of range, and that hits `InvalidArrayIndex_CRASH`.

## Patch summary
Iterate by index, re-checking `mListeners.Length()` on every pass. Take a strong reference to the listener before calling out, since the call may remove the holder that owns it.

## Where the patch executes
The patch runs inside `CallWifiListeners` on the main thread, before each element access. The bounds check happens ahead of every `ElementAt`, so it runs while the index is still valid, before any out-of-range read. The strong reference keeps the listener alive across the call.

## Why a fix at the crash site would not work
Here the crash site and the fault site are the same loop. The check has to sit in the loop itself, and it does: it re-reads the length each iteration, so it does not depend on the stale iterator.

## Confidence
medium. I did not trace which listener calls `StopWatching` from `OnChange`. A removal during iteration can make the index loop skip a listener, but it cannot crash. `PassErrorToWifiListeners` has the same loop shape and I left it unchanged.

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
  // OnChange may call StopWatching and modify mListeners, so re-check the
  // length on every iteration and keep the listener alive across the call.
  for (size_t i = 0; i < mListeners.Length(); ++i) {
    WifiListenerHolder& listener = mListeners[i];
    if (!listener.mHasSentData || aAccessPointsChanged) {
      listener.mHasSentData = true;
      RefPtr<nsIWifiListener> l = listener.mListener;
      l->OnChange(aAccessPoints);
    }
  }
  return NS_OK;
}

nsresult nsWifiMonitor::PassErrorToWifiListeners(nsresult rv) {
>>>>>>> REPLACE
