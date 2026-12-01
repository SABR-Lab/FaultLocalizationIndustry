## Anchoring frame
frame: #0
file:line: dom/media/webrtc/jsapi/RemoteTrackSource.cpp:54
source line: `  if (mStream->mType == MediaSegment::VIDEO) {`

## Violated condition
proposition: In `RemoteTrackSource::GetSettings`, `mStream` was non-null (and `mReceiver` was non-null), but both had been cleared before the call.
reported failure: crash in `mozilla::RemoteTrackSource::GetSettings` at RemoteTrackSource.cpp:54. The "crash reason" shown, `Interpreter.cpp:597`, is only a JS frame.
what the report's values imply: none given. A null-pointer dereference of `mStream` at line 54 is the most likely cause.
what was invalid but not visible at the crash line: the receiver `RemoteTrackSource` has already been through `Destroy()`, which sets `mStream = nullptr`. `Destroy()` is also called from the cycle-collection unlink, which also nulls `mReceiver`. The track object is still reachable from script, so JS can call `getSettings()` on it. This is inferred from the source and not confirmed by a debugger.

## Where it should have been established
file: dom/media/webrtc/jsapi/RemoteTrackSource.cpp
function: RemoteTrackSource::GetSettings
line: 53
also touched: none
why it fails: `Destroy()` (line 41, from the destructor or the CC unlink at line 22) sets `mStream = nullptr`, and the unlink nulls `mReceiver`. `GetSettings` is reachable from `MediaStreamTrack.getSettings()` in JS afterwards and dereferences both pointers without checking. By contrast, `GetTimestampMaker` already null-checks `mReceiver`.

## Explanation
After the cycle collector unlinks the `RemoteTrackSource`, `Destroy()` has nulled `mStream` and unlinking has nulled `mReceiver`. A pending promise reaction (an async function resuming in the microtask checkpoint) then calls `track.getSettings()`. That goes through `MediaStreamTrack::GetSettings` into `RemoteTrackSource::GetSettings`, which reads `mStream->mType` on a null pointer.

## Patch summary
`GetSettings` now returns early when `mStream` or `mReceiver` is null. Once the source is destroyed there are no video settings to report.

## Where the patch executes
It runs at the top of `GetSettings`, before the first dereference of `mStream`. Destruction is the point where the condition becomes false, and it always happens before this call. The check reads only the two member pointers, which stay valid to read, so it runs in time.

## Why a fix at the crash site would not work
A fix at the crash site is correct because the destroyed state is intentional and permanent (`Destroy()` nulls `mStream` on purpose). Callers such as JS `getSettings()` cannot be prevented from calling afterwards, so the method itself must tolerate it.

## Confidence
medium. I did not check the header, other callers, or whether `MediaStreamTrack` should instead keep its source alive. I did not confirm which of `mStream` and `mReceiver` was null in the crash.

## Edit
FILE: dom/media/webrtc/jsapi/RemoteTrackSource.cpp
<<<<<<< SEARCH
void RemoteTrackSource::GetSettings(dom::MediaTrackSettings& aSettings) {
  if (mStream->mType == MediaSegment::VIDEO) {
=======
void RemoteTrackSource::GetSettings(dom::MediaTrackSettings& aSettings) {
  // Destroy() (also run from cycle collection unlink) clears mStream and
  // unlinking clears mReceiver, but script can still call getSettings().
  if (!mStream || !mReceiver) {
    return;
  }
  if (mStream->mType == MediaSegment::VIDEO) {
>>>>>>> REPLACE
