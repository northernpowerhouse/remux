# Dispatcharr DVR validation

Use a disposable Remux instance with the Dispatcharr addon. This exercise uses
Remux's Jellyfin-compatible HTTP API and the actual Dispatcharr recorder.

## Before booking

1. Confirm the match, station and time with the event provider and the
   Dispatcharr guide. Find two Remux guide entries for the same event on the
   same Dispatcharr backend. Keep the two `ProgramId` values and the
   `ChannelId` of the preferred airing.
2. Read Dispatcharr's `GET /api/channels/recordings/`. Check for an existing
   recording or an overlapping reservation before the test. Confirm its
   scheduler and DVR worker are running. A successful API booking or healthy
   worker alone does not prove the scheduler can dispatch a job.
3. If the test goes through a relay, scope it to the selected channels and
   exact recording windows. Keep the recorder credential on the recorder
   side. Count every attempted recording write, including rejected attempts.
   Allow one write for the game and one for the separate ordinary TV sample.

## Book the same fixture twice

Send this request to Remux with a session that can manage Live TV. Use your
own programme and provider IDs:

```http
POST /LiveTv/Timers
Content-Type: application/json

{
  "ProgramId": "<preferred-guide-item-id>",
  "Remux": { "FixtureId": "provider:event-id" }
}
```

After the first booking, repeat it concurrently, use the alternate
`ProgramId` with the same fixture ID, and retry after restarting the disposable
Remux instance. The standard Jellyfin response is HTTP 204. Read
`GET /LiveTv/Timers` to verify the fixture ID and original programme and channel.
Read Dispatcharr's recording list independently to verify one matching row,
the original airing, and the saved `custom_properties.remux_fixture_id`.

If a relay or client disconnects during a write, read back the recorder state
before retrying. A read-only verification run can reconnect to the existing
recording by its native ID without creating another timer.

## Verify the recordings

- **Live game.** Watch that same Dispatcharr row progress to `recording` and
  then `completed`. Check the file's duration and audio/video streams. In
  Remux, read `GET /LiveTv/Recordings?Status=Completed` and compare
  `Remux.FixtureId`, `TimerId`, `ProgramId`, and `ChannelId` with the booking.
  Stream the item from the beginning and from a seek offset. Retry the fixture
  after completion and confirm that the recording count is still one.
- **Ordinary TV.** Book a short, separate `ChannelId` / `StartDate` / `EndDate`
  window without `Remux.FixtureId`. Confirm the recording completes, omits
  fixture metadata and plays from both the start and a seek point. Existing
  guide-based TV bookings should also work without the extension.

## December 11, 2026 acceptance

On Dispatcharr 0.34.1, six requests for Cornell–Marshall across two guide
entries and a Remux restart issued one native DVR write. The timer kept the
fixture ID and the original airing. An expired ordinary test exposed an
inactive recorder scheduler. After scheduler recovery, a fresh 90-second
ordinary timer completed without a fixture ID. The resulting file decoded
with H.264 video and AAC audio. Remux returned HTTP 206 at the start and
after a seek.

Cornell–Marshall completed as one Dispatcharr recording on December 12.
The 2-hour, 42-minute file decoded with H.264 video and AAC audio. Both Remux
builds returned the original guide airing and fixture ID, and served byte ranges
at the start and after seeking. Retrying the booking after completion created
no additional recording.
