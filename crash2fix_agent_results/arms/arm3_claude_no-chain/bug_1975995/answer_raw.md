## Anchoring frame
frame: #0
file:line: dom/media/webrtc/jsapi/RemoteTrackSource.cpp:54
source line:   if (mStream->mType == MediaSegment::VIDEO) {

## Violated condition
proposition: `mStream` (the RefPtr<SourceMediaTrack> member of this RemoteTrackSource) was non-null when `GetSettings` ran. It was null, because `Destroy()` had already run. `mReceiver` can also be null, because the cycle-collection unlink clears it.
reported failure: not stated (crash reason is the interpreter frame `/js/src/vm/Interpreter.cpp:597:12`)
what the report's values imply: none given. The stack shows a JS async continuation calling `track.getSettings()` during `nsThreadPool::ShutdownWithTimeout`, which is a shutdown or teardown context.
what was invalid but not visible at the crash line: the receiver `this` is a live RemoteTrackSource that has already been through `Destroy()` or the CC unlink. `Destroy()` sets `mStream = nullptr`, and the unlink also clears `mReceiver`. The null pointer is the member, not the track.

## Where it should have been established
file: dom/media/webrtc/jsapi/RemoteTrackSource.cpp
function: RemoteTrackSource::GetSettings
line: 54
also touched: none
why it fails: `Destroy()` (line 41) and the CC unlink (line 22) deliberately null `mStream`, and unlink also nulls `mReceiver`. The RemoteTrackSource stays reachable from a JS-visible MediaStreamTrack after that. `GetSettings` assumes both members are always set, and no path re-establishes them. The "destroyed" state is a legitimate, permanent state of this object, so `GetSettings` itself has to handle it.

## Explanation
`Destroy()` is called from the destructor, from the CC unlink, or from teardown. It ends and destroys the stream and sets `mStream` to null. `mReceiver` is cleared by the unlink. A pending JS promise job then calls `MediaStreamTrack.getSettings()`, which calls `mSource->GetSettings()`. That dereferences the null `mStream` at line 54, and would dereference a null `mReceiver` at line 55.

## Patch summary
`GetSettings` now returns without filling in the video dimensions when `mStream` or `mReceiver` is null. This matches how `GetTimestampMaker` already guards `mReceiver`.

## Where the patch executes
It runs at the start of `GetSettings`, before either member is dereferenced. The members are already null at that point, and the check reads only the pointers, not any state behind them. It therefore runs in time.

## Why a fix at the crash site would not work
A fix at the crash site is correct here. A destroyed source is a valid state, `Destroy()` has other callers, and the caller `MediaStreamTrack::GetSettings` cannot tell that the source's stream is gone. The source is the only place that knows its own members were released.

## Confidence
medium. I did not read `MediaStreamTrack::GetSettings` or the other users of `Stream()` to see why the track outlives its stream. I also did not check whether the JS-visible track should already be ended at that point.

## Edit
FILE: dom/media/webrtc/jsapi/RemoteTrackSource.cpp
<<<<<<< SEARCH
void RemoteTrackSource::GetSettings(dom::MediaTrackSettings& aSettings) {
  if (mStream->mType == MediaSegment::VIDEO) {
=======
void RemoteTrackSource::GetSettings(dom::MediaTrackSettings& aSettings) {
  if (!mStream || !mReceiver) {
    // Destroyed, or unlinked by the cycle collector.
    return;
  }
  if (mStream->mType == MediaSegment::VIDEO) {
>>>>>>> REPLACE
