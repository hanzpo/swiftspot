---
title: How It Connects
description: Independent Spotify grants, what is stored, and how API traffic is routed.
nav_order: 1
---

## Independent grants, once each

SwiftSpot uses separate credentials for Web API access, a personal app, and
local playback:

1. **Your own Web API app** answers the Web API. Every listener registers a
   free app of their own and signs in with its Client ID.
2. **The shared Web API app** is only for listeners who signed in before
   SwiftSpot stopped offering it. Their grant keeps working until Spotify
   refuses it, and no new one is ever made. While it lasts, complete
   playlist-library views and the playlist half of a search stay on it so
   Spotify-owned results are not filtered out. Both Web API grants must
   verify as the same Spotify account.
3. **Local playback** uses
   [librespot](https://github.com/librespot-org/librespot). It needs one more
   browser approval and keeps an independent reusable credential. Spotify Premium
   is required. While it is signed in, its session also reads the playlists
   the shared app would otherwise be asked for: other people's, and the
   account's own when there is no personal app. Radio pages come only from
   this session: the Web API has no stations. Opening one resolves the
   station and reads its songs' details in one batched request.

Local playback authorization stays separate from both Web API grants. Its
browser approval requests only the streaming permission and always shows the
consent dialog. The playback session uses the account ID verified by either
Web API grant. A verified personal app can complete sign-in while the shared
app's verification is still waiting.

Playing something while no device is active and local playback was never set
up starts that approval and plays on this computer once it connects. A free
account is still asked to choose a device.

Web API sign-in opens the browser only after its local callback port is available. If
port 8989 is occupied, the sign-in screen keeps the error visible. Close the
app using that port, then choose **Try again**. Since 0.13.2, playback setup
does the same with its port, 8898: if another app holds it, Settings shows the
error, the browser stays closed, and a saved playback approval is kept.

Since 0.8.0, local playback retains the artist IDs
already supplied by librespot. Artist links in the player bar work before the
Web API's track metadata arrives, without an extra request.

Since 0.8.0, local seeks discard audio queued from the previous
position once librespot confirms the seek. This also applies when another
Spotify client controls playback on this computer. Natural track transitions
retain their queue for gapless playback. The seek still waits for librespot to
find and fetch the requested audio, and sound already handed to the device
cannot be recalled. Seeking adds no Web API request or full-track download.

Explicit track replacements and confirmed seeks also clear the equalizer's
filter history and the limiter's eight milliseconds of held audio. This keeps
a fragment of the previous song out of a replacement's silent intro. Natural
track transitions and pause/resume retain that history.

Since 0.8.0, requests that need a grant still being
verified wait for it instead of showing "not signed in". Sign-out cancels
pending requests, and their late results cannot undo a new sign-in. If Spotify
rejects a saved refresh grant, SwiftSpot removes that grant and asks for a new
browser approval. Upgrading to protected storage does not itself require
signing in again.

Signing in takes the Client ID of the listener's own app. SwiftSpot first
asks Spotify's token endpoint whether it knows the ID, with a code that
cannot be valid: an unknown client is refused as `invalid_client` and a
real one as `invalid_grant`, so an unknown ID is reported before the browser
opens. A sign-in the app's verification answers with 403 means the account
is not the app's owner or lacks Premium. The sign-in page in the app walks
through creating your own Spotify app.

Since 0.8.0, a search runs as two requests when a
personal app is ready and a shared grant is still signed in: songs, artists, albums, podcasts, and episodes on the
personal app, and playlists on the shared app. This moves catalogue search off the quota Spotify divides among every user
of the shared app. Each half is shown the moment it
arrives, so a shared app waiting out a rate limit no longer holds up the songs,
and playlists appear underneath when that wait ends. A half belonging to an
earlier search is discarded rather than shown beside a newer one. A newer or cleared search cancels the previous requests, including waits
for shared access. If either half fails, the successful results remain usable
with an error for the failed part. A new query starts a fresh result set; old
songs never appear under its name. The loading indicator remains until both
parts finish. A personal app answers
with ten results for each type where the shared app answers with twenty, because
Development Mode rejects the larger page. Without a personal app, one request
still asks for all six types and nothing about a search changes.

Since 0.8.0, explicitly sorting a Library section loads its remaining
pages through the existing Web API grant, one at a time, while loaded entries
stay visible. A failed page stops automatic loading. Spotify custom playlist
order uses the existing account-scoped rootlist from local playback; sorting
and dragging never write that order back to Spotify.

Since 0.9.0, a playlist-folder and invitation-permission read requested
before local playback connects waits for that connection instead of being lost.
Sign-out discards the waiting read and any result from the previous session.

Since 0.9.0, a dropped active playback session retains its resolved
contexts and queue in memory. The replacement session restores them after
Connect registration instead of loading only the interrupted song. Unresolved
context pages continue through the new session. The snapshot contains no login
credentials, is never written to disk, and cannot be restored by another
account. Reconnecting can still briefly interrupt audio, and the replacement
engine starts at the volume being heard. This recovery applies to unexpected
disconnects; changing audio settings still restarts the engine with its
current-track pickup.

## What the client stores

- Since 0.8.0, shared and personal Web API grants
  and the reusable playback credential use the Keychain. Librespot retains
  its reusable credential in memory; SwiftSpot owns persistence.
  Version 0.7.1 still uses the older unencrypted files.
  See [migration, sign-out, and storage protection](settings-and-files.md).
- Downloaded audio and artwork, in the cache directory, within the budget
  you set.
- Now Playing loads the cover itself and is given a file, so the full-size
  artwork is downloaded into that cache when a song starts, even when no view
  on screen is showing it.
- Lyrics, in the cache directory, for a month.
- Liked Songs metadata, scoped to the verified account, in the cache directory.
  This behavior is available since 0.8.0.
  Cached pages less than 15 minutes old need no repeat request. Older cached
  prefixes refresh through the existing Web API grant, one page at a time,
  while the saved rows remain visible. Manual refresh starts immediately.
  Like and Unlike are kept over lagging reads until Spotify confirms them.
- SwiftSpot has no telemetry, analytics, or hosted service. When the lyrics
  panel is open and Spotify has no lyrics, it sends the track's artist, title,
  album, and length to [lrclib.net](https://lrclib.net). The first time
  karaoke is turned on, on a Mac, it downloads the vocal model (33 MB) from a
  fixed revision of
  [gyoom/UVR-MDX-CoreML](https://huggingface.co/gyoom/UVR-MDX-CoreML) on
  Hugging Face and checks it against digests built into the app; nothing
  about you or what you play is sent. The first time synced lyrics are shown,
  on a Mac, it downloads the letter model for word-by-word lyrics (189 MB)
  from a fixed revision of
  [FinDIT-Studio/alignkit-coreml](https://huggingface.co/FinDIT-Studio/alignkit-coreml)
  the same way, once the playing song has finished downloading so the two
  do not compete. Word timing reads songs only from the player's own copy
  in the audio cache and never downloads one itself. It does not check for
  or download updates.

## Karaoke

Karaoke takes the voice out of what plays on this Mac. UVR's MDX-Net
"Voc FT" model runs through Core ML on the Neural Engine, on a thread of
its own, over windows of about six seconds of the decoded song, before the
equalizer. Each run hears a quarter of a second past the stretch it
separates, so the stage holds about a second of sound: librespot decodes
that far ahead of what is heard. Positions are reported less what karaoke
holds, and a gapless change of track is shown once the new track is heard.
A seek or skip discards what it holds; a pause keeps it, and the end of the
music plays it out. A model that falls behind or fails leaves the music as
it is rather than hold it up.

## Word-by-word lyrics

Spotify's lyrics time each line. While lyrics are shown on a Mac, the engine
also places each word, and each letter, in the song: it reads the song's
file as the player does (from the audio cache when it is there), decodes it
whole, takes the voice out with karaoke's model when that is on disk, and
runs wav2vec2-base-960h through Core ML on the CPU, which hears the voice as
letters fifty times a second. A forced alignment then finds the best path
through those letters that spells the lyrics in order, each line's letters
kept within a second of the line's own time (`src/words/align.rs`). A song
of four minutes takes about ten seconds; the result is kept in the lyrics
cache, and the song after the playing one is prepared ahead. Lines the model
cannot spell, such as another script, keep the line timing.

## Collection loading and artwork

Since 0.9.0, opening a playlist, album, artist, or podcast keeps any
title, summary, and cover SwiftSpot already knows while the complete page is
requested. Controls that need unfinished details stay disabled, and a loading
indicator marks the unfinished content. If the request fails, the known header
stays above **Retry**. A direct link with no known details shows only the normal
loading or error state.

Visible library grid cards use the closest 300-pixel artwork URL already
present in Spotify metadata. Larger collection cards and page headers use the
closest 640-pixel URL. Compact rows, page tint extraction, and softened loading
previews use 64-pixel thumbnails. These URLs remain unchanged and follow the
configured proxy and normal artwork cache. Choosing an artwork size and reusing
known details add no Web API request.

A ready sharp cover stays visible until its replacement is ready. A 300-pixel
grid cover already loaded for the same item can preview a larger page cover
without another download. When only a small known thumbnail is available, a
softened preview may appear while the larger image loads. If the completed
response has no cover, the page shows its placeholder instead of an old image.

Since 0.8.0, album and playlist scrollbars can request a distant track
page through the existing session or Web API read path, without fetching all
preceding tracks. These reads run one at a time per list and retain the existing
rate-limit handling. Unloaded
rows are placeholders until their page arrives; scrolling never starts playback.

## When Spotify pushes back

Each Web API session has separate concurrency and rate limits. A `Retry-After`
response pauses only that session. SwiftSpot routes each request once and
does not retry it through the other app. A playlist read the librespot session
refuses outright, because the playlist is gone or private, is shown as such. A
dropped connection, a read that takes longer than 30 seconds, or a page whose
song details Spotify did not supply in full, hands the read to the Web API
instead of caching rows without songs. A song Spotify no longer has, or
withholds for legal reasons, is an empty row, as the Web API shows it.

Spotify can also explicitly refuse the key needed to decrypt a track. When
that happens, SwiftSpot stops local playback and leaves the rest of the queue
alone instead of treating every following track as unavailable. This refusal
comes from Spotify; trying again later may work.

Before adding songs to an existing playlist, SwiftSpot checks the rows it
already holds. A known duplicate produces an immediate confirmation naming the
song. Only a playlist that has not been fully loaded needs a background scan to
rule out duplicates. Once confirmed, the new rows appear locally at once.
Since 0.8.0,
a drop into an open editable playlist sends its chosen insertion position
through the same Web API grant. Duplicate checks and confirmation retain that
position; partial loaded pages keep the correct continuation offset. A
successful write advances the cached playlist to Spotify's returned snapshot
instead of downloading the playlist again. If Spotify cannot answer the scan,
SwiftSpot preserves the requested edit and lets the write report its result.

Since 0.8.0, manually reloading an edited playlist waits for all
pending writes and confirmation of the returned Spotify revision before
requesting replacement rows. Current rows, filtering, sorting, and selection
stay visible while it loads. Automatic paging also waits for those edits.
If metadata still reports an older revision after three immediate rechecks,
or the request fails, the page keeps the edits and offers a retry. Refreshing
again retries confirmation without losing the local changes. This uses the
existing playlist requests and adds no periodic polling.

## Podcasts on Home

Since 0.10.0, Home's **Your podcasts** shelf reads the first page of
saved shows, the same request the library's Podcasts shelf makes, if it has
not been read yet. It then asks for the five newest episodes of each of the
eight most recently saved shows, one show at a time, through the normal
personal/shared app routing. Spotify includes each episode's resume point in
those answers. Play uses that position so an in-progress episode continues
rather than starting over. Shows known to be audiobooks are not asked for. These requests
run when Home refreshes: on opening Home, at most once every ten minutes, and
on a manual refresh. A rate limit, exhausted quota or expired sign-in stops the
remaining shows for that refresh; the shelf keeps what it showed before.

## Album queueing

Since 0.9.0, adding an album, single, or EP to the queue resolves
its songs before sending playback commands. A complete album already loaded
in the app needs no catalogue request. Otherwise, the existing album-track
endpoint is read in pages of 50, with the normal personal/shared app routing
and rate limits. The album URI itself is never sent to Spotify's song queue.
Local playback queues the resolved songs through librespot. On another device,
Web API queue writes run one at a time in album order. A later song waits for
the album's writes, and partial queue reads cannot remove the shown album
while those writes are pending. A rate-limited queue write waits for the full
`Retry-After` delay and retries automatically, keeping its place ahead of later
additions. This applies to individual songs too. Sign-out cancels the wait.
A permanent rejection stops the remaining album writes, reports the error, and
removes only the unaccepted additions. Songs already accepted stay queued.
Network failures and server errors are not retried automatically because an
append might already have succeeded.

## Playlist cover uploads

Since 0.9.0, **Edit details → Change cover** opens the native file
picker. SwiftSpot reads only the selected JPEG or PNG, preserves its aspect ratio, flattens transparent
pixels onto white, and encodes a JPEG preview. Files must be smaller than 20 MB
and no larger than 8192 pixels per side, within a 128 MB decoding budget.
Encoding reduces the image to fit
Spotify's 256 KB Base64 request limit. **Upload cover** sends that preview to
Spotify; **Save** separately saves the name, description, and visibility.

Uploads use the same shared or personal app routing as playlist edits. Requests
are not retried through another app. The uploaded image stays visible while
Spotify propagates its artwork. A changed URL can still contain an earlier
upload, so SwiftSpot checks the largest returned image through its normal
artwork cache, off the UI thread. Only matching image bytes or decoded pixels
replace the temporary preview. It makes at most three immediate metadata
rechecks; if Spotify is still catching up or the check fails, the preview stays
and a later page refresh can check again. Once confirmed, later cover changes
from other clients can appear. The selected source file is not copied to the
cache or settings.

Image uploads require renewed Web API consent. If SwiftSpot asks you to sign
in again after updating, approve the image upload permission. Reconnect your
personal app in Settings too, if you use one. Local playback authorization is
unchanged. Spotify can refuse changes to playlists you do not own.

## Receivers on the local network

Spotify's device list only shows signed-in receivers. A new librespot or
spotifyd receiver is therefore invisible to the Web API.

Receivers announce themselves over mDNS as `_spotify-connect._tcp` and answer
a small HTTP interface. Opening or refreshing the picker first reads
`getInfo` to find each receiver's name and device ID. These probes run off
the UI thread, four at a time, with a two-second limit per receiver and six
seconds overall after discovery. Only responding receivers with a name and
ID are offered. Matching IDs are combined; separate devices can have the
same name. These reads send no account credential.

When a receiver is selected, SwiftSpot encrypts the stored librespot credential
with a receiver-specific key and a key from a Diffie-Hellman exchange. The
encrypted value only works for that receiver and exchange. SwiftSpot does not
save another copy of the credential.

The receiver then signs in and appears in Spotify's device list. SwiftSpot
uses the Web API for subsequent control requests.

## The engine

Playback runs on a separate runtime. Librespot maintains the Spotify Connect
session, exposes this computer as a device, receives transfers, and reports
playback state. If the session drops, it reconnects with the stored credential.
A connect that cannot reach Spotify (no network, or a timeout) is tried again
after 2 s, then at doubling waits up to one minute, until the network comes
back; the song that was playing is picked up then. Other failures, such as a
rejected sign-in, stop and say why. A song that was loading when the session
dropped is not reported as unavailable: the new session loads it.

A connection can also die without the session noticing, for example when a
VPN comes up or the computer moves to another network: the song's audio
stops arriving, and so does a song chosen next. When the player has said
nothing for 7 seconds while a song plays or loads, SwiftSpot takes the
connection for stalled; librespot itself gives up after 8 seconds without
audio and skips the song. Waiting for the audio output (a Bluetooth device
opening, say) or for an audio key Spotify is holding back does not count.
The song holds where its audio got to, shown loading, the session is ended
as if it had dropped, and the replacement session loads the same song again
from that point, with the same queue. Pausing while it holds keeps it
paused. Three such reconnects in ten minutes after which no sound played,
or six in half an hour in all, stop the recovery; after that, a song whose
audio does not arrive is skipped as before.

Since 0.9.0, selecting this computer in the device picker asks
librespot to transfer playback from the active Connect device. Spotify supplies
the current song, position, playing or paused state, context, and queue together.
This uses the existing playback session's Connect transfer request and needs
no additional authorization. An old or unavailable Web API playback snapshot
does not cause the previous local song to restart or replace the remote queue.

The same session checks releases that the Web API calls `single`, so confirmed
EPs can carry their precise label. SwiftSpot deduplicates these checks while
the app session is active. If the engine reconnects, an interrupted check may
be tried again; if metadata is unavailable, its label stays `Single`.

The engine discovers access points through `apresolve.spotify.com` and
connects over TCP in the resolver's preference order: port 4070 first,
falling back to 443 and 80. Only outbound connections are needed; no
inbound ports have to be open.

Each socket setup and handshake shares a five-second deadline. The pinned
librespot version can try up to six access points and retry each connection
once. SwiftSpot allows 75 seconds for the whole engine connection, giving
stalled endpoints more time to fall back. Resolving access points,
authentication, and other setup also use that outer deadline, so reaching
every fallback endpoint is not guaranteed.

Since 0.8.0, the access-point and Dealer TCP connectors resolve
names off the playback runtime thread and try all returned addresses. If
the preferred IPv4 or IPv6 route stalls, the other family starts after
300 ms. DNS, TCP setup and any HTTP proxy tunnel share a five-second limit.
The access-point handshake still shares its existing five-second budget;
the Dealer's WebSocket TLS verification is unchanged.

When a proxy is configured, only its name is resolved locally. The target
name is sent through CONNECT, and a proxy failure never falls back to a
direct connection. Proxy URLs and credentials are not logged by this
connector. The change adds no destination or background polling.

## Spotify's own GraphQL service

Home, search, artist, album and podcast pages, an artist's similar
artists, and Liked Songs come from pathfinder, the
GraphQL service Spotify's desktop and web apps read their pages from
(`api-partner.spotify.com/pathfinder/v2/query`). The engine sends the same
persisted queries those apps do, with the streaming session's own token and
client token, so they draw on no Web API app's quota. The query hashes live
in `src/pathfinder.rs`, read from the desktop app's `xpui.spa` and the web
player's script. Spotify replaces them as its apps change. When a query
fails, the engine reads the current hashes again, at most every six hours,
from the desktop app installed on this Mac
(`/Applications/Spotify.app/.../xpui.spa`) and from the web player's page
and main script at `open.spotify.com` (fetched with the app's own HTTP
client and proxy settings), and asks once more if the query's hash changed.
A query that still fails falls back: Home to the shelves the app makes up
itself, everything else to the Web API. Spotify keeps video podcasts'
episodes from this client, so those come from the Web API too.

Liked Songs is read whole, a thousand songs a request, as Spotify's own
apps keep the collection, so Find searches every liked song rather than the
pages scrolled into view.

Pathfinder answers for the session's account. It is asked before the shared
app has confirmed the Web API's account, and never when the Web API is
signed in as another account.

The streaming session does not wait for the shared app either. With a saved
sign-in and playback approval, the session connects at start-up while the
shared app is still verifying the sign-in, which its rate limit can hold
back for minutes, and the app signs in with the session's account, its
profile name and picture, and its plan. The account list, playlist pages
and an artist's top songs are read over the session from then on. Renaming
a playlist or changing its description goes to Spotify's playlist service
over the session too, as removing its rows does; making it public or
private stays with the Web API. When the shared app's answer arrives and
names a different account, playback on this computer stops and asks to be
enabled again. The socket's `pathfinder.query` method sends
any of the known queries and returns Spotify's answer as it is.

## Jam

A Jam goes through `social-connect`, the service Spotify's own apps use for
it, on the streaming session's client endpoint with the session's own
token, so it draws on no Web API app's quota. The requests are the desktop
app's:

- `GET /social-connect/v2/sessions/current` reads the account's Jam when the
  engine connects.
- `GET /social-connect/v2/sessions/current_or_new?activate=true&local_device_id=…`
  starts one on the device playing now.
- `DELETE /social-connect/v3/sessions/{id}` ends it, and
  `POST /social-connect/v3/sessions/{id}/leave` leaves someone else's.
- `POST /social-connect/v3/sessions/{id}/member/{member}/kick` removes
  someone.
- `GET /social-connect/v2/sessions/info/{token}` names the host of an opened
  invitation, and `POST /social-connect/v3/sessions/join` joins it to listen
  on this computer, as the desktop app joins from a link.
- When Spotify marks a guest's session `redirect_commands`, Next, Previous,
  Play, Pause and Add to queue go to
  `POST /social-connect/v2/sessions/{id}/commands/from/{device}`, which hands
  them to the host's device.

After that the engine follows the Jam through the
`social-connect/v2/session_update` messages Spotify pushes over the
session's dealer connection; there is no polling. A Jam belongs to the
account, so one started on a phone with this computer as its speaker shows
too. Songs guests add reach the player through Spotify Connect like any
other queue command.

A short invite link (`spotify.link/…`) is followed once, with the app's HTTP
client and proxy settings, to find the invitation it leads to. A short link
to anything else opens like any other Spotify link.

## Proxy

Since 0.9.0, Settings → Proxy has four modes:

- **Off**: a direct connection. Environment proxy variables are ignored.
- **System**: `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY`, and the macOS
  proxy. This is the default.
- **HTTP**: a configured HTTP proxy: host, port, and optional login.
- **SOCKS5**: a configured SOCKS5 proxy: host, port, and optional login.
  Spotify hostnames are resolved by that proxy.

The mode selects the protocol. Host and port are separate fields.
These settings apply to SwiftSpot's requests. The external browser used
for Spotify approval keeps its own network and proxy settings.

The Web API, artwork, and lyrics follow that mode.
Local receivers on the LAN are never sent through a proxy.

Local playback can only use an unauthenticated, plaintext HTTP proxy: that is
what librespot's CONNECT client supports. Proxy login still covers catalogue
and control, but the engine then connects to Spotify directly. SOCKS5 behaves
the same way for local playback. System uses the same proxy reqwest would
(environment variables, and the macOS proxy) only when it
is an unauthenticated `http://` endpoint; authenticated, `https://`, and SOCKS
system proxies are ignored by the engine. Applying a proxy choice restarts
local playback when it changes the endpoint used by the current connection,
including when the system proxy has changed since that connection started.

Off and System apply immediately. HTTP and SOCKS5 apply when you press
**Apply settings**. The same choice is on the sign-in screen, so it can be
set before the first grant. The expanded sign-in form scrolls in short windows.
Manual edits remain drafts until the backend
accepts Apply or Sign in. Saving another preference does not save those drafts.
A configuration that cannot be built produces an error without silently
switching to a direct connection. Applying a valid configuration repairs it.

On startup, network work waits for the protected proxy password to be restored.
That lookup runs on the credential worker and does not block the interface or
shutdown. The password belongs to its host, port, and username; editing any of
these fields clears it. See [password storage and migration](settings-and-files.md).
