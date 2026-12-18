# Google Nest Cameras in Apple HomeKit — With Real Tile Images

You have Google Nest cameras. You want them in Apple HomeKit. And you want to actually *see* what the camera sees on the tile — a real, refreshing image — not a blank tile or a placeholder logo.

This is harder than it should be. Google does not offer Nest cameras through HomeKit natively, and when they migrated Nest devices to the Google Home app, they removed the API that provided still images. No integration — commercial or open-source — can request a snapshot from these cameras anymore. The only way to get a real picture is to grab a frame from a live video stream.

This guide walks through the full setup from scratch: getting API access to your Nest cameras, bridging them into HomeKit, and then solving the snapshot problem by keeping a warm stream and serving frames from it. By the end you'll have:

- **Real camera images on your HomeKit tiles** — refreshed every 10 seconds, and instantly on motion/person events (so the tile shows *who's there*, not a stale frame)
- **~2 second live stream startup** — down from ~8 seconds stock (on the plugin's direct dial; the optional RTSP routing in [Part 6](#part-6-route-live-view-and-recording-through-go2rtc) trades a little of that for consistency)
- **Motion and doorbell event notifications** in Apple Home
- **HomeKit Secure Video recording** — motion-triggered clips saved to iCloud also work through this setup (confirmed on a Pi 4; no hardware encoder is needed — and as of the copy change below, recording does not re-encode at all). Requires iCloud+ and a Home Hub, like any HKSV camera.
- **Automatic camera discovery** — new cameras appear without editing config files

**Everything here is open source and runs on a Raspberry Pi.**

### What's in this repo

- **This README** — the complete, from-scratch guide (start here and read top to bottom).
- **[`install.sh`](install.sh)** — one-shot installer for everything after your Google credentials. Re-running is safe but **not** a no-op: it recreates the go2rtc container (dropping every warm stream) and rewrites the warmer and wedge-detector units. If your go2rtc config does **not** live at the default `~/go2rtc-nest`, pass `--go2rtc-dir` — otherwise a re-run builds a fresh config at the default path and your existing one goes unused. see [Quick start](#quick-start-automated--if-parts-1--2-are-already-done).
- **[`docker-compose.yml`](docker-compose.yml)** — the go2rtc + warmer half of the stack as Compose services.
- **[`scripts/`](scripts/)** — `nest-go2rtc-sync.py` (auto-discovers cameras → writes `go2rtc.yaml`), `go2rtc-snapshot-warmer.sh` (keeps the JPEG cache warm), `apply-snapshot-patch.sh` (applies/re-applies the Homebridge plugin patches, and upgrades a plugin patched by an earlier version of this repo), `known-generations.py` (rebuilds the list of patched-file hashes that upgrade relies on), `setup-google-device-access.sh` (automates Part 1 — the Google Cloud half of the credentials setup), `test-prebuffer-e2e.js` (end-to-end proof the prebuffer ring actually recovers pre-trigger footage — see [Testing the prebuffer](#testing-the-prebuffer)), `check-drift.sh` (read-only; proves your deployment still matches this repo — see [Checking for drift](#checking-for-drift)), and `go2rtc-wedge-detector.py` (spots and optionally restarts a go2rtc stream that receives but stops forwarding — see [When go2rtc receives but forwards nothing](#when-go2rtc-receives-but-forwards-nothing--check-this-first)).
- **[`patches/`](patches/)** — `go2rtc-nest.patch` (the go2rtc source changes as one diff against a clean **v1.11.0** checkout), five plugin diffs against stock 1.1.25 (`Camera.js`, `Api.js`, `StreamingDelegate.js`, `HksvStreamer.js`, `config.schema.json`), `known-generations.txt` (the SHA-256 of each plugin file as every past and current version of those diffs leaves it), and two new files in `homebridge-plugin/new-files/`, copied in rather than patched: `PrebufferManager.js` (it gives HKSV a real pre-trigger buffer; see [The prebuffer](#the-prebuffer-why-clips-used-to-open-after-the-person-had-gone)) and `StreamKey.js` (unique names and stream keys for two or more cameras in one room; see [Key derivation](#discover-cameras-and-generate-the-config)).
- **[`test/`](test/)** — off-box tests that need no cameras, network or root: `stream-key.test.py` and `stream-key.test.js` (the sync script and the plugin derive the same stream keys), `install-dry-run.test.sh` (what `install.sh --dry-run` would do), `apply-patch-upgrade.test.sh` (patching, upgrading an older generation, and every refusal, against a synthetic plugin and a fake registry), and the two prebuffer tests described under [Patch the Homebridge plugin](#patch-the-homebridge-plugin).

The patched go2rtc **source and build** live in a separate fork so the git history and upstream attribution are preserved: **[github.com/ajplotkin/go2rtc](https://github.com/ajplotkin/go2rtc/tree/nestfix-1.11.0-1)** — build from the stable tag **`nestfix-1.11.0-1`** (upstream go2rtc v1.11.0 plus this fork's changes; the release exists only as this tag, and no branch in the fork carries it). Part 3 shows how to build it. This work also folds in several community go2rtc pull requests, credited at the end.

For anyone arriving because their recordings are unreliable, two things matter most:
**HKSV clips from the stock plugin are silent** (an `-an` overrides the whole audio block —
[#234](https://github.com/potmat/homebridge-google-nest-sdm/issues/234)), and they **begin
~3.6s after Google's event timestamp**, which is late enough that HomeKit's own
People/Animals/Vehicles analysis often finds nobody in the footage and **silently discards the
clip**. Both are fixed here — see [The prebuffer](#the-prebuffer-why-clips-used-to-open-after-the-person-had-gone)
and [Recording copies video](#recording-copies-video--the-transcode-was-never-necessary).

## What You'll Set Up

There are four layers. Each builds on the last:

1. **Google Device Access** — Google's [official API](https://developers.google.com/nest/device-access) for accessing Nest devices programmatically. One-time $5 registration. This gives you the credentials everything else needs.

2. **[Homebridge](https://homebridge.io/)** + **[homebridge-google-nest-sdm](https://github.com/potmat/homebridge-google-nest-sdm)** — [Homebridge](https://github.com/homebridge/homebridge) (by the [@homebridge](https://github.com/homebridge) team) is an open-source HomeKit bridge that runs on a Pi or any server. The Nest plugin (by [@potmat](https://github.com/potmat)) connects to Google's SDM API and presents your cameras as HomeKit accessories. After this step, your cameras appear in Apple Home and live streams work — but the tiles are still blank.

3. **[go2rtc](https://github.com/AlexxIT/go2rtc)** (patched) — go2rtc (by [@AlexxIT](https://github.com/AlexxIT)) keeps a stream warm per camera, which is what makes real tile images possible. Part 3 covers it, including the one-line patch many home networks need.

4. **Snapshot warmer + plugin patches** — A small script that pulls a JPEG from each warm stream every 10 seconds (and immediately on motion/person events), plus a patch to the Homebridge plugin that serves those images instead of the placeholder. This is the glue that connects go2rtc's capabilities to your HomeKit tiles.

## Start here — find your row

| What you have now | Start at | Skip |
|---|---|---|
| Nothing — no Google Device Access, no Homebridge | [Part 1](#part-1-google-device-access) | — |
| Homebridge running (other accessories), no Nest plugin, no Google credentials | [Part 1](#part-1-google-device-access), then the **plugin half** of [Part 2](#part-2-homebridge-and-the-nest-plugin) | Part 2's Homebridge install |
| Google credentials in hand, plugin not installed | [Part 2](#part-2-homebridge-and-the-nest-plugin) | Part 1 |
| Homebridge **and** the plugin working, tiles blank | [Quick start](#quick-start-automated--if-parts-1--2-are-already-done) (installer) or [Part 3](#part-3-go2rtc--warm-streams-and-snapshots) to do it by hand | Parts 1–2 |

**You will need on the host:** Docker, plus `git`, `curl`, `python3` and `patch`. `python3` and `patch` are used by the plugin patcher, which runs on the host even if Homebridge itself is in a container; `node` is not needed on the host. systemd for the warmer service. Building go2rtc wants roughly 1–1.5 GB of free RAM.

**The plugin must be exactly 1.1.25.** The patches are cut against it and the patcher refuses any other version — worth checking before you build anything.

Whichever row you're on, the `vEncoder: "copy"` note in [Part 2](#part-2-homebridge-and-the-nest-plugin) is a one-line config change worth having.

## Quick start (automated) — if Parts 1 & 2 are already done

Most of Google Device Access (Part 1) **can** be scripted. [`scripts/setup-google-device-access.sh`](scripts/setup-google-device-access.sh) automates the Cloud project, the SDM and Pub/Sub APIs, the topic, the `sdm-publisher` IAM binding, the pull subscription and the token exchange. Only four things need a browser and a human: the **$5 Device Access registration** (it takes a payment, and it is where you link the Pub/Sub topic), the **OAuth consent screen**, the **OAuth client**, and **approving the authorization URL**. The script walks you to each page and waits. The approach is [@WeekendSuperhero's](https://github.com/WeekendSuperhero), from [potmat/homebridge-google-nest-sdm#209](https://github.com/potmat/homebridge-google-nest-sdm/pull/209). Once you have those credentials in a working **Homebridge + homebridge-google-nest-sdm 1.1.25** install, the rest is one script.

**Option A — `install.sh`** (safe to re-run; builds the patched go2rtc image, sets up the tmpfs, generates the config, starts go2rtc, installs the warmer service and the [wedge detector](#when-go2rtc-receives-but-forwards-nothing--check-this-first) (detect-only), applies the plugin patches):

```bash
git clone https://github.com/ajplotkin/nest-homekit-cameras.git
cd nest-homekit-cameras

# see exactly what it will do first (changes nothing):
./install.sh --dry-run --hb-config /path/to/homebridge/config.json \
             --homebridge-dir /path/to/homebridge

# then run it for real:
./install.sh --hb-config /path/to/homebridge/config.json \
             --homebridge-dir /path/to/homebridge \
             --homebridge-container my-homebridge
```

Every path and container name is a flag with a sensible default (`./install.sh --help`). The one step it leaves to you is adding the snapshot volume to your own Homebridge container; the script detects whether that mount exists and prints the exact line if it's missing.

**Option B — Docker Compose** ([`docker-compose.yml`](docker-compose.yml)) brings up the go2rtc + warmer half of the stack. You still build the image and generate `go2rtc.yaml` first (the file's header comments walk through it), add the one volume line to your Homebridge service, and run `./scripts/apply-snapshot-patch.sh`. Compose can't patch the plugin's `node_modules` for you, so that stays a script call.


---

## Part 1: Google Device Access

Google provides the [Smart Device Management (SDM) API](https://developers.google.com/nest/device-access) for programmatic access to Nest devices. You need to register for it before any integration can talk to your cameras.

Follow Google's own [Get Started guide](https://developers.google.com/nest/device-access/get-started). The key steps are:

1. Create a Google Cloud Platform (GCP) project and enable the SDM API
2. Create OAuth 2.0 credentials (a client ID and client secret)
3. Register for Device Access at [console.nest.google.com/device-access](https://console.nest.google.com/device-access) — this costs a one-time $5 fee
4. Authorize your Google account and obtain a refresh token

Google's docs cover this well. Here are the gotchas they don't emphasize:

**The Device Access project ID is NOT the GCP project ID.** You'll end up with two IDs that look similar. The Device Access project ID is a UUID like `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. The GCP project ID is a name like `my-project-123456`. Mixing them up produces a `404: Requested project not found` that's hard to diagnose because the plugin only logs "Plugin initialization failed" without the underlying error. (See [issue #215](https://github.com/potmat/homebridge-google-nest-sdm/issues/215) for details.)

**You must use a personal Google account (@gmail.com).** Google Workspace accounts (@yourdomain.com) cannot register for Device Access. The console will show "Your account doesn't meet the requirements" and offer to switch accounts. Once a project is linked to an account, it cannot be moved.

**Projects created after January 2025 must self-host their Pub/Sub topic.** Google stopped offering hosted topics for new projects ([release notes, 2025-01-23](https://developers.google.com/nest/device-access/release-notes)). You'll need to create a topic in your GCP project, grant `group:sdm-publisher@googlegroups.com` the `roles/pubsub.publisher` role, create a pull subscription, and register the topic in the Device Access Console. This is only needed for motion/doorbell events — camera streaming works without it.

Enable the Pub/Sub API with gcloud, not the Cloud console. In November 2026 the console's *Enable* button for the Cloud Pub/Sub API did nothing, twice, and showed no error. `gcloud services enable pubsub.googleapis.com --project=YOUR_GCP_PROJECT_ID` enabled it at once, on a project with no billing account linked. [`scripts/setup-google-device-access.sh`](scripts/setup-google-device-access.sh) enables both APIs this way.

**Include the `pubsub` scope in your refresh token** if you want motion and doorbell notifications. The authorization URL should include both `https://www.googleapis.com/auth/sdm.service` and `https://www.googleapis.com/auth/pubsub`.


**Publish the app, or your cameras break every 7 days.** This is the single most
important thing on this page and Google does not warn you. While the OAuth consent
screen's publishing status is **Testing** with user type **External**, Google
[revokes refresh tokens after 7 days](https://developers.google.com/identity/protocols/oauth2#expiration).
Everything works, then silently stops a week later. Set publishing status to **In
production** (Google Auth Platform → Audience → *Publish app*).

Publishing needs the Branding page completed first. In November 2026 the console refused
*Publish app* until Google Auth Platform → Branding had an app name, a user support email,
an application home page link and an application privacy policy link, and listed the
domain of those two links under *Authorized domains* on the same page. The repository URL,
`https://github.com/ajplotkin/nest-homekit-cameras`, was accepted for both links, with
`github.com` as the authorized domain.

You will *not* pass Google verification and do not need to: SDM uses a **restricted**
scope, so a personal project stays permanently "unverified". The only consequence is
a **"Google hasn't verified this app"** interstitial when you authorize — click
**Advanced → Go to *your app name* (unsafe)**. You are the developer, the user, and
the only person who will ever see it.

**Before publishing, add yourself as a Test User** or authorization fails outright
with `Error 403: access_denied` — "can only be accessed by developer-approved
testers". Google Auth Platform → Audience → Test users → add the same @gmail.com
account that owns the cameras. Publishing removes this requirement, but the two
settings live on the same page and it costs nothing to set both.

**Create the Pub/Sub topic *before* the Device Access project.** The Device Access
Console demands a topic the moment you tick "Enable events", validates the format on
the spot (`projects/{project}/topics/{topic}`), and will not let you past the field.
Create the topic, grant `sdm-publisher`, then register the Device Access project.
Doing it the other way round leaves you at a mandatory field for something that does
not exist yet.

**You cannot re-read a client secret.** Google now shows only the last four
characters and offers no download after creation. If you lose it, *add a second
secret* on the OAuth client (this does not invalidate the first) and use that — the
JSON it offers at creation time is the only copy you will ever get.
## Part 2: Homebridge and the Nest Plugin

[Homebridge](https://homebridge.io/) bridges non-HomeKit devices into Apple Home. Install it following the [official guide](https://github.com/homebridge/homebridge/wiki) — Docker is the easiest path on a Pi.

Then install the Nest plugin by [@potmat](https://github.com/potmat):

```bash
# Homebridge in Docker (the official image): install inside the container
docker exec homebridge npm --prefix /homebridge install --save-exact homebridge-google-nest-sdm@1.1.25

# Homebridge installed natively: from the directory holding Homebridge's package.json
npm install --save-exact homebridge-google-nest-sdm@1.1.25
```

Or install it from the Homebridge UI (Plugins → search → choose version 1.1.25), then make the pin exact as described next.

**Pin the version, exactly.** The patches in this repo are cut against **1.1.25** and `apply-snapshot-patch.sh` refuses to run against anything else, so an install that picks up a newer release will stop you at the patch step. Open Homebridge's `package.json` (in `/path/to/homebridge`, the directory mounted at `/homebridge`) and check the line reads `"homebridge-google-nest-sdm": "1.1.25"` with no `^` in front. `npm install` without `--save-exact` writes `"^1.1.25"`, and so does the Homebridge UI, which installs plugins with `--save`; with a caret, the next container start after upstream publishes 1.1.26 upgrades the plugin and silently removes every patch (see [Part 5](#part-5-verify)). 1.1.25 is also the release that stops the plugin writing your OAuth token into `homebridge.log` when a Google API call fails ([PR #225](https://github.com/potmat/homebridge-google-nest-sdm/pull/225)), so don't stay on 1.1.24.

Configure it with your Device Access credentials in Homebridge's `config.json`. The block goes in the top-level `platforms` array:

```json
{
    "platforms": [
        {
            "platform": "homebridge-google-nest-sdm",
            "clientId": "YOUR_GCP_CLIENT_ID",
            "clientSecret": "YOUR_GCP_CLIENT_SECRET",
            "projectId": "YOUR_DEVICE_ACCESS_PROJECT_UUID",
            "refreshToken": "YOUR_REFRESH_TOKEN",
            "subscriptionId": "projects/YOUR_GCP_PROJECT/subscriptions/YOUR_SUB_NAME",
            "gcpProjectId": "YOUR_GCP_PROJECT_ID",
            "vEncoder": "copy"
        }
    ]
}
```

(If you already have other platforms, add this object to the existing array. `install.sh` and the sync script both look for it there.)

Two things to note:

**Set `vEncoder` to `"copy"`.** Your Nest cameras send H264 video. HomeKit wants H264 video. The default setting re-encodes it with x264, which wastes CPU and adds seconds of latency. `"copy"` passes the video through untouched. The plugin's README already mentions this option but understates how much it helps.

**Faster live stream startup is now in the plugin.** As of **plugin v1.1.24**, [@littlepope81](https://github.com/littlepope81)'s [PR #212](https://github.com/potmat/homebridge-google-nest-sdm/pull/212) is **merged** — no separate install needed. It cuts time-to-first-frame from ~8s to ~2s (first keyframe at **+2127ms** on a Pi 4) and exposes `-analyzeduration` / `-probesize` as config fields. It tunes the plugin's own direct WebRTC dial, so it applies unless you enable [Part 6](#part-6-route-live-view-and-recording-through-go2rtc). (The further ~4s before the tile actually appears is Apple's own HomeKit setup, not addressable from Homebridge.)

After restarting Homebridge, your cameras should appear in Apple Home. Live streams will work. But the tiles show a Google logo or a blank image — that's the problem this guide exists to solve.

### Known limitation: Google filters rapid successive events (this is NOT a bug in this setup)

If you have several motion/person events close together — e.g. someone leaves and comes back a couple of minutes later — you will often see **only the first one** reach HomeKit, so only the first gets a notification and an HKSV recording. This is **Google's own, documented behavior**: the SDM API does not publish rapid successive camera events (within a short debounce window) to your Pub/Sub topic, even when they are genuinely distinct events. See Google's [events documentation](https://developers.google.com/nest/device-access/api/events).

Key points:
- **It is upstream and intentional**, not something this plugin, this repo, or go2rtc can fix — the filtered events are simply never delivered to any third-party integration.
- **Google Home / Nest Aware still record them** on Google's own side (a separate pipeline), so you can confirm the "missing" events exist in the Google Home app even though HomeKit never saw them.
- Nothing here is broken when this happens; the event was filtered before it ever reached Homebridge.

If this matters to you, the only levers are on Google's side — you can file feedback via Device Access asking for a configurable/shorter filter window; the more reports, the better the odds it gets revisited.

## Part 3: go2rtc — Warm Streams and Snapshots

[go2rtc](https://github.com/AlexxIT/go2rtc) by [@AlexxIT](https://github.com/AlexxIT) is a streaming tool that supports dozens of camera protocols, including Google Nest via the SDM API. It can:

- Connect to your Nest cameras over WebRTC
- Automatically extend the stream before Google's 5-minute expiry
- Keep streams permanently warm via its `preload:` feature
- Serve JPEG snapshots from a warm stream via `/api/frame.jpeg`
- Re-serve the stream over RTSP for other consumers

This is the piece that makes real snapshots possible: keep one stream warm per camera, and grab a frame whenever HomeKit asks.

### IPv6 and the Nest source

> The fork adds Google's public STUN server (`stun:stun.l.google.com:19302`) to the PeerConnection
> config, where stock go2rtc passes none. That changes ICE candidate gathering and means the host will
> contact a Google STUN endpoint when negotiating a Nest stream.

Up to `nestfix-1.9.14-22`, this fork forced the Nest source to IPv4-only ICE with a hardcoded `udp4` network filter in `pkg/nest/client.go`. It went in under go2rtc v1.9.14 (plus 70 upstream commits) and pion/ice 4.2.0, after a host with private (ULA) IPv6 addresses made a TCP dial from a ULA address to Google's IPv6 candidate. On that host a Nest stream started, got no receivers and was torn down about 7 seconds later ([a comment on go2rtc #2311](https://github.com/AlexxIT/go2rtc/issues/2311#issuecomment-4999139572)). The `400 Bad Request` reported on the same host was a separate problem, a hand-written `nest:` URL. The STUN server was added at the same time, and the two changes were never tested separately.

`nestfix-1.11.0-1` drops the filter. Its Nest source calls `webrtc.NewAPI()` as upstream does, so pion again gathers candidates on every network type; go2rtc v1.10.0 ships pion/ice 4.4.9. On a host with private (ULA) IPv6 only and no IPv6 default route, with a Nest source only, stock v1.10.0 returned a frame 4 times out of 4 and this fork 20 out of 20, and in 5 further sessions with a consumer held open, this fork's stream ran over UDP to an IPv4 host candidate each time (per `/api/streams`). A second host with the same IPv6 setup returned a frame 10 of 10 times on stock v1.10.0. Those counts are from v1.10.0. go2rtc v1.11.0 moves pion/ice to 4.4.10, and on it `nestfix-1.11.0-1` has since run on one host with the same IPv6 setup, streaming four Nest cameras; stock v1.11.0 was not tested. Not tested at all: a host with a global IPv6 address whose IPv6 is broken.

If a Nest stream does fail that way on your network, there is still no config-only fix: the `webrtc: filters:` YAML config exists for restricting network types, but `pkg/nest/client.go` bypasses it by calling `webrtc.NewAPI()` with nil filters, in stock go2rtc and in this fork. The older tag `nestfix-1.9.14-22` still carries the `udp4` filter, without the fixes that came with v1.10.0 and v1.11.0. To build it: `FORK_BRANCH=nestfix-1.9.14-22 BASE_IMAGE=alexxit/go2rtc:1.9.14 GO2RTC_IMAGE=go2rtc-nestfix:1.9.14 ./install.sh --rebuild` (the image name matters: install.sh skips the build when an image of that name already exists). If you hit it, add your case to [the IPv6 comment on go2rtc #2311](https://github.com/AlexxIT/go2rtc/issues/2311#issuecomment-4999139572) or open a new issue.

The fork also removes an inner retry loop in `rtcConn` that burned ~130 SDM API calls/hour per offline camera (over Google's documented 100/hour quota).

Moving from v1.9.14 brings two upstream behaviour changes you can see. Since v1.10.0, `/api/frame.jpeg` and `/api/frame.mp4` give up after 15 seconds with no keyframe and return a 500 (the fork adds a `no keyframe before timeout` warning to the log); add `?timeout=` to a request to change that. And since v1.11.0, a consumer that arrives while a producer is reconnecting is refused by it (`producer reconnecting`) instead of waiting for the new dial; that one comes from reading v1.11.0's code and has not been observed here.

### Build from this fork

```bash
git clone https://github.com/ajplotkin/go2rtc.git
cd go2rtc
git checkout nestfix-1.11.0-1   # the release tag; no branch in the fork carries it
```

> To patch stock go2rtc yourself instead of cloning the fork, check out upstream go2rtc at the `v1.11.0` tag and apply [`patches/go2rtc-nest.patch`](patches/go2rtc-nest.patch) from this repo (`git clone https://github.com/AlexxIT/go2rtc && cd go2rtc && git checkout v1.11.0 && git apply /path/to/go2rtc-nest.patch`), then run the same build command below. The diff is the exact set of source changes described in this guide, plus the credited community PRs.
>
> The two routes build the same source but not the same binary. The fork is upstream `v1.11.0` plus one commit, which changes 26 files. The patch carries 25 of them (12 sources, 12 tests and `go.mod`), and within those 25 the two routes agree byte-for-byte (re-verified when the patch is re-cut from the tag). The 26th is `NEST-HOMEKIT-SNAPSHOTS.md`, a short page in the fork that points here. The binaries differ because the patched checkout has uncommitted changes, so its build reports `v1.11.0`'s commit plus `.dirty` (see below). Build from the fork if you want a binary `check-drift.sh` can match to the tag; patch `v1.11.0` if you want to audit the delta against a released version yourself.

```bash
# Build natively on a Pi (arm64, ~3 min). On a 2 GB Pi this can exhaust RAM and take
# running services down with it — stop other containers first, or cross-compile elsewhere:
grep -qx go2rtc_patched .git/info/exclude 2>/dev/null || echo go2rtc_patched >> .git/info/exclude   # a rebuild here must not stamp the binary "dirty"
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/src -w /src \
  -e HOME=/tmp -e GOCACHE=/tmp/gocache -e GOMODCACHE=/tmp/gomod \
  -e GIT_CONFIG_COUNT=1 -e GIT_CONFIG_KEY_0=safe.directory -e GIT_CONFIG_VALUE_0=/src \
  golang:1.27 sh -c \
  "CGO_ENABLED=0 go build -trimpath -ldflags '-s -w' -o go2rtc_patched ."
# golang:1.27: the Go version upstream's v1.11.0 Dockerfile builds with. go.mod requires at
# least 1.26, and the golang images will not fetch a newer toolchain. Not -alpine (1.31 GB
# on disk against 373 MB for golang:1.27-alpine, measured on arm64): this one has git, so
# the build records the commit and go2rtc's /api reports it (check-drift.sh
# compares it to the tag). On the patch-v1.11.0 route above the tree is modified, so the
# binary reports v1.11.0's commit plus ".dirty" and that check reads WRONG BUILD. --user keeps the
# output yours; safe.directory stops git refusing a tree owned by another uid, which
# would otherwise fail the build with "error obtaining VCS status".
```

Create a Docker image using [@AlexxIT](https://github.com/AlexxIT)'s base (which provides the ffmpeg needed for JPEG transcoding):

```bash
mkdir -p ~/go2rtc-nest
cp go2rtc_patched ~/go2rtc-nest/

cat > ~/go2rtc-nest/Dockerfile <<'EOF'
FROM alexxit/go2rtc:1.11.0
COPY go2rtc_patched /usr/local/bin/go2rtc
EOF

docker build -t go2rtc-nestfix:1.11.0 ~/go2rtc-nest/
```

### Discover cameras and generate the config

The script below reads your Nest credentials from Homebridge's own `config.json` (single source of truth — no duplicated secrets), discovers cameras via the SDM API, and writes a go2rtc config with a warm stream per camera.

**Important:** The `nest:` source URL must be properly URL-encoded. The refresh token contains `//` which must be encoded as `%2F%2F`, and `protocols=WEB_RTC` must be present. Hand-written URLs will fail with a 400. This script handles encoding automatically. If you skip it, use go2rtc's own `GET /api/nest` endpoint to generate correctly-encoded URLs.

The script is [`scripts/nest-go2rtc-sync.py`](scripts/nest-go2rtc-sync.py) in this repo — **copy it from there** rather than transcribing from this page. What it does:

- Reads your Nest credentials straight from Homebridge's `config.json`.
- Lists your cameras, doorbells and Nest Hub Max displays via the SDM API. A display gets a stream like a camera, as long as it advertises the `CameraLiveStream` trait: the plugin shows every display as a camera, so without a stream its live view, its recordings and (if you enable it) its HKSV prebuffer all dial `rtsp://127.0.0.1:8554/<key>` and fail, and its tile never gets a warm snapshot.
- Derives a **stream key** for each camera from its display name — lowercased, non-alphanumeric → `_` — which is the single join key the warmer and the patched plugin also use. With one camera per room (a Nest Hub Max display counts as a camera) the display name is the SDM **room name**, so the key is the room (`living_room`). Two or more cameras in one room each get the room plus the camera's own name; see below.
- Writes a URL-encoded `go2rtc.yaml` (with a `preload:` per camera) and restarts the go2rtc container.

Grab it and make it executable:

```bash
mkdir -p ~/scripts
curl -fsSL https://raw.githubusercontent.com/ajplotkin/nest-homekit-cameras/main/scripts/nest-go2rtc-sync.py -o ~/scripts/nest-go2rtc-sync.py
chmod +x ~/scripts/nest-go2rtc-sync.py
```

<details>
<summary>Key-derivation detail (how a camera's stream key is chosen)</summary>

Every layer must agree on the stream key, or the plugin dials a stream go2rtc does not serve and reads a snapshot file nobody writes. The sync script writes the keys into `go2rtc.yaml`, the warmer names each snapshot after its go2rtc stream, and the patched plugin derives the same key from the camera's display name:

```python
key = re.sub(r"[^a-z0-9]+", "_", display_name.lower()).strip("_")
```

The display name is the SDM room `displayName` when the device is the only camera, doorbell or display in its room. Rooms are compared by key, so `Living Room` and `living-room` count as one room. With two or more in a room, each one's display name is:

1. `<room> <customName>`, where customName is the name you gave the camera in the Google Home app, if that name is set and no other camera in the room has it;
2. otherwise `<room> <last 6 characters of the device id>`;
3. and if one of those names still gives the same key as another camera's, anywhere in the home (room "Hall" with a camera named "Cam", next to a room called "Hall Cam"), it gets `<room> <whole device id>` instead. A camera alone in its room is never renamed by this step.

So a camera named Petcam and an unnamed camera, both in Living Room, become `living_room_petcam` and something like `living_room_qx_7rb`, and HomeKit sees "Living Room Petcam Camera" and "Living Room Qx-7Rb Camera". To replace the id characters with a readable name, name the camera in the Google Home app and re-run the sync.

A camera alone in its room keeps the room as its key, whatever is in other rooms, so an install with one camera per room keeps every key it already had. There is one exception on upgrade: the sync script used to skip Nest Hub Max displays, so a camera sharing its room with one was alone as far as the old rule went, and is not now. Its key changes, from `kitchen` to `kitchen_<name>` say, so re-run the sync and apply the plugin patches together (see [Upgrading an install](#upgrading-an-install-made-from-an-earlier-version-of-this-repo)). Keys also change whenever the set of cameras sharing a room changes; see [After a room change](#after-a-room-change-homebridge-keeps-the-old-name).

The rule is implemented in both places: `display_names()` in the sync script and [`StreamKey.js`](patches/homebridge-plugin/new-files/StreamKey.js) in the plugin. `test/stream-key.test.py` and `test/stream-key.test.js` run both against one fixture, [`test/fixtures/sdm-devices.json`](test/fixtures/sdm-devices.json), and the Python test also checks that a one-camera-per-room config comes out byte-identical to what the script wrote before this rule existed. `node test/stream-key.test.js --plugin /path/to/homebridge/node_modules/homebridge-google-nest-sdm` (inside the Homebridge container, where the plugin's dependencies are) also runs the patched plugin's own device listing against the fixture.

</details>

Run it:

```bash
python3 ~/scripts/nest-go2rtc-sync.py --no-restart \
  --hb-config /path/to/homebridge/config.json \
  --out ~/go2rtc-nest/go2rtc.yaml

# the generated file embeds your OAuth refresh token — lock it down:
chmod 600 ~/go2rtc-nest/go2rtc.yaml
```

`--no-restart` is for this first run only: the go2rtc container doesn't exist yet (you start it two steps from now), and without the flag the script tries to restart it, prints a warning and exits 1. Leave it off on later runs so a changed config is picked up.

### Re-running it later (adding or removing a camera)

When you add, remove, or rename a camera in the Google Home app, re-run the same command to pick it up:

```bash
python3 scripts/nest-go2rtc-sync.py \
  --hb-config /path/to/homebridge/config.json \
  --out /path/to/go2rtc/go2rtc.yaml \
  --container go2rtc --dry-run     # drop --dry-run to apply
```

It is **idempotent and change-detecting**: it regenerates the config, compares it to the file on disk, and if they match it prints `config unchanged` and exits without touching go2rtc. It refuses to write an empty config if discovery returns nothing.

It preserves the `log.level` already in your config, so a rebuild to pick up a new camera won't silently undo a level you set by hand. Pass `--log-level debug` (or `info`, `warn`, …) to set it explicitly.

A newly added camera appears in HomeKit the next time Homebridge starts, whether or not you have re-run the sync: the plugin lists devices from the SDM API itself, but only at startup. Until you re-run the sync it has no warm stream, so its tile shows the placeholder.

The generated config is static, and the OAuth *refresh* token it embeds is long-lived (go2rtc mints short-lived access tokens itself at runtime), so a once-written config keeps working indefinitely. You only need to re-run this when your set of cameras or rooms changes.

> **A go2rtc restart drops every warm stream.** When the config *has* changed, the script rewrites `go2rtc.yaml` and restarts the container to load it, and any restart tears down all active WebRTC sessions — tiles briefly fall back to the placeholder and live views drop until the streams re-warm (~30s) and re-extend. Running the script costs nothing when nothing changed, so a periodic timer is fine; it is the restart that is disruptive, and that only fires on a real change.

#### After a room change, Homebridge keeps the old name

These change a camera's stream key: moving it to another room; renaming its room; putting a second camera or a Nest Hub Max in its room; taking one of two cameras out of a room, which returns the other to the bare room key; and renaming a camera in the Google Home app while it shares a room. After any of them, re-run the sync script, then reload Homebridge (`docker exec homebridge pkill -x homebridge`) so the plugin derives the new key as well.

The accessory name does not follow. Homebridge stores each accessory with the name it had when it was first added, in `accessories/cachedAccessories` under the Homebridge directory, and restores it from there on every start. The stream key and snapshot path come from the fresh device list, so streaming works after the reload. What stays old is the name in the Homebridge UI and log, and the name the Home app is offered when you pair the bridge.

If the bridge is already paired, rename the tile in the Home app instead. Otherwise remove the stale accessory from Homebridge's cache and let the plugin add it again under its current name: in the Homebridge UI, Settings → *Remove Individual Accessories*, then pick the camera. The UI shuts Homebridge down before it edits the cache, and it does not restart the container.

Deleting `cachedAccessories` while Homebridge runs does nothing. On shutdown, including the SIGTERM that `pkill` sends, Homebridge writes its in-memory cache back to that file, so the old name returns. To do it by hand, Homebridge has to be stopped with nothing respawning it, which with the official Docker image means stopping the container: `docker stop homebridge`, delete or edit the file, `docker start homebridge`. That is the one place this guide stops and starts the container instead of using `pkill`. The start runs `npm install` exactly as `docker restart` does (see [Patch the Homebridge plugin](#patch-the-homebridge-plugin)), so check first that the plugin pin is exact, and afterwards that `dist/PrebufferManager.js` and `dist/StreamKey.js` are still in the plugin directory; if either is missing, re-run `apply-snapshot-patch.sh`.

Removing the cached accessory, from the UI or by hand, makes the Home app see it removed and added again. This was only done on a bridge that had not been paired yet, so whether a paired Home app keeps the tile's room, automations and recording settings through it is untested.

### Start go2rtc

```bash
docker run -d --name go2rtc \
  --restart unless-stopped \
  --network host \
  -v ~/go2rtc-nest/go2rtc.yaml:/config/go2rtc.yaml \
  go2rtc-nestfix:1.11.0
```

> **This uses host networking.** The generated config binds the API to `127.0.0.1` (localhost only), but the RTSP (`:8554`) and WebRTC (`:8555`) listeners are on **all interfaces** and unauthenticated. That is fine on a trusted home LAN — but do not forward those ports, and don't run this on a machine with a public interface.

Wait ~30 seconds for the streams to warm up, then verify:

```bash
# Check warm streams
curl -s http://127.0.0.1:1985/api/streams | python3 -c "
import sys, json
for name, s in json.load(sys.stdin).items():
    warm = any(any((r.get('bytes') or 0) > 0
        for r in (p.get('receivers') or []))
        for p in (s.get('producers') or []))
    print(f'  {name}: {\"WARM\" if warm else \"cold\"}')"

# Grab a test snapshot
curl -o /tmp/test.jpg "http://127.0.0.1:1985/api/frame.jpeg?src=front_door&cache=30s"
od -An -tx1 -N3 /tmp/test.jpg   # a JPEG starts with: ff d8 ff
```

If streams show "cold", check the go2rtc logs (`docker logs go2rtc`). Common causes: camera switched off in the Google Home app (`FAILED_PRECONDITION`), URL encoding problems, or possibly ICE over a broken IPv6 path, which shows as a stream torn down after a few seconds (see [IPv6 and the Nest source](#ipv6-and-the-nest-source)).

## Part 4: The Snapshot Warmer

You now have go2rtc serving JPEG snapshots via HTTP. The obvious approach is to have the Homebridge plugin call that endpoint directly whenever HomeKit asks for a snapshot. **Don't do this.** It fails under real-world conditions:

- HomeKit polls tiles roughly every 10 seconds (measured: median 10s while the Home app is open, with long gaps when nobody is looking). A poll that misses go2rtc's JPEG cache spins up ffmpeg and takes ~1.5–2 seconds — triggering Homebridge's "snapshot handler is slow to respond" warning.
- Worse: **`/api/frame.jpeg` intermittently returns HTTP 500** — measured at roughly 4–20% of transcodes on a live system, in bursts. It is *not* limited to concurrent requests; a single request in an idle system hits it too. If the plugin called the endpoint directly, that error would land straight on your tile as the placeholder logo.

The solution is a warmer script that pre-fetches a JPEG every 10 seconds and writes it to a file, **retrying transient failures** so they never reach HomeKit. The plugin then reads a local file (~1ms — no ffmpeg, no races, no 500s on the HomeKit-facing path). On motion or doorbell events, the plugin signals the warmer to grab a fresh frame immediately — so the tile shows *who's there*, not a 10-second-old empty porch.

### SD card wear

**If your system runs on an SD card** (most Raspberry Pis), put the snapshots in tmpfs (RAM). Writing ~150KB JPEGs every 10 seconds is ~1.3 GB/day of flash writes **per warm camera** (~2.6 GB/day for the two here) for data that's pure cache — the warmer rebuilds it in seconds after a reboot. tmpfs costs about 150KB of RAM per camera (312KB measured for two).

```bash
echo "d /run/nest-snaps 0755 $(id -u) $(id -g) -" | sudo tee /etc/tmpfiles.d/nest-snaps.conf
sudo systemd-tmpfiles --create /etc/tmpfiles.d/nest-snaps.conf
```

### The warmer script

The script is [`scripts/go2rtc-snapshot-warmer.sh`](scripts/go2rtc-snapshot-warmer.sh) — **copy it from there**. It auto-discovers streams from go2rtc, so there is no hardcoded camera list. Each cycle it:

- Asks go2rtc which streams are actually flowing bytes, and only polls those (off cameras are skipped — no wasted SDM quota).
- Pulls a JPEG per warm stream and writes it atomically to `/run/nest-snaps/<key>.jpg`.
- **Retries a failed fetch** (`ATTEMPTS`, default 3, one second apart) instead of losing the whole cycle to one transient HTTP 500.
- **Rejects undersized frames** (`MIN_BYTES`, default 15000) and keeps the last good file instead. ffmpeg emits a *solid grey* JPEG when it decodes H264 without a usable keyframe — around 5–6 KB at 720p, versus 60–100 KB for a real frame. Without this guard that grey image is published as a perfectly valid snapshot.
- **Logs every failure** via `logger -t go2rtc-warmer` (`journalctl -t go2rtc-warmer`) — `curl -sf` would swallow server errors silently.
- Prunes files older than `STALE_MAX_MIN` (30 min), so a camera that is genuinely gone shows the honest placeholder, while one only briefly mid-reconnect keeps its last good frame.

Freshness: the **baseline** cycle uses a cache window *shorter* than the poll interval, so each cycle re-transcodes and the tile stays ~10s fresh. On a motion/doorbell event the plugin touches `/run/nest-snaps/.refresh` and the warmer immediately grabs a frame with a **1-second** cache — so the tile shows who's actually there, not a stale porch. (An earlier version used a 30s cache on both paths, which made "instant on motion" a lie; the shipped script fixes that.)

Grab it:

```bash
curl -fsSL https://raw.githubusercontent.com/ajplotkin/nest-homekit-cameras/main/scripts/go2rtc-snapshot-warmer.sh -o ~/scripts/go2rtc-snapshot-warmer.sh
```

Install as a systemd service — write this to `/etc/systemd/system/go2rtc-snapshot-warmer.service` (e.g. `sudo nano`), replacing `YOUR_USER`:

```ini
[Unit]
Description=Keep go2rtc snapshot cache warm for Homebridge
After=docker.service
Wants=docker.service
[Service]
ExecStart=/home/YOUR_USER/scripts/go2rtc-snapshot-warmer.sh
Restart=always
RestartSec=10
[Install]
WantedBy=multi-user.target
```

```bash
chmod +x ~/scripts/go2rtc-snapshot-warmer.sh
sudo systemctl daemon-reload
sudo systemctl enable --now go2rtc-snapshot-warmer.service
```

Confirm it's actually working before moving on — within ~20 seconds you should see a JPEG per warm camera, and they should keep changing:

```bash
ls -la /run/nest-snaps/           # one <key>.jpg per warm camera, ~150 KB at 1600x1200
journalctl -t go2rtc-warmer -n 20 # quiet is good; failures are logged here
```

### Patch the Homebridge plugin

Mount the snapshot directory into the Homebridge container. **Without this mount, the plugin can't see the files and tiles will show the placeholder:**

```bash
-v /run/nest-snaps:/homebridge/nest-snaps
```

> **A running container cannot gain a bind mount.** `docker restart` will not do it — you have to recreate the container with the extra `-v`, or add the volume to your Compose file and `docker compose up -d`. If you already run Homebridge, note the flags it was created with (`docker inspect homebridge`) before you remove it. If you enable [Part 6](#part-6-route-live-view-and-recording-through-go2rtc), Homebridge also needs `--network host`, so add both in the same recreation.

A from-scratch container looks like this:

```bash
docker run -d --name homebridge \
  --restart unless-stopped \
  --network host \
  -v /path/to/homebridge:/homebridge \
  -v /run/nest-snaps:/homebridge/nest-snaps \
  homebridge/homebridge:latest
```

The plugin needs a few small changes. They're shipped as unified diffs in **[`patches/homebridge-plugin/`](patches/homebridge-plugin/)** and applied for you by **[`scripts/apply-snapshot-patch.sh`](scripts/apply-snapshot-patch.sh)** — you don't hand-edit anything.

What the patches do:

- **`Camera.js`** — `getSnapshot()` returns the warm JPEG from `/homebridge/nest-snaps/<key>.jpg` instead of the Google logo, falling back to the logo if the file is missing or older than 90 seconds (so an off camera shows the honest placeholder). On a motion/person event it creates `/homebridge/nest-snaps/.refresh` (via the plugin's `fs`, no subshell) to trigger an immediate warm-frame grab. The `<key>` is derived exactly as the sync script derives it, which is how the plugin finds the file the warmer wrote.
- **`Api.js`** — **auto-reconnects the Pub/Sub subscription**. Upstream sets it up once and, on error, just stops — so a silently dropped streaming-pull connection permanently kills all camera events (no motion alerts, no HKSV recording) until you restart Homebridge. This re-subscribes on `error`/`close` with exponential backoff, plus a 12-hour proactive recycle to catch half-open stalls. Still open upstream as [PR #216](https://github.com/potmat/homebridge-google-nest-sdm/pull/216). It also calls `StreamKey.js` after listing devices, which gives two or more cameras in one room distinct names and stream keys (see [Key derivation](#discover-cameras-and-generate-the-config)), so keep `Api.js.patch` even if #216 is merged.
- **`StreamingDelegate.js`** — optional; see [Part 6](#part-6-route-live-view-and-recording-through-go2rtc).

Earlier versions of this repo carried several more patches; those fixes were merged upstream and ship in plugin 1.1.24. The [Related Issues and PRs](#related-issues-and-prs) index records which.

Clone this repo (you'll want it for the scripts too) and run the patcher:

```bash
git clone https://github.com/ajplotkin/nest-homekit-cameras.git
cd nest-homekit-cameras
HOMEBRIDGE_DIR=/path/to/homebridge ./scripts/apply-snapshot-patch.sh
```

With Homebridge in Docker, npm runs as root inside the container, so the plugin's files are usually root-owned on the host and the script can't write them. If it reports a permissions failure, run it with `sudo`: `sudo env HOMEBRIDGE_DIR=/path/to/homebridge bash ./scripts/apply-snapshot-patch.sh`. (`install.sh` checks for this and uses `sudo` for that step itself.)

The script pins the plugin version it was cut against (**1.1.25**) and **refuses to run on a different one** — the compiled `dist/` layout moves between releases, so a stale patch could silently break things. It's idempotent (safe to re-run) and **exits non-zero** if any patch is missing or won't apply. It checks every file before it changes any, so a refusal leaves the plugin as it was. `--dry-run` prints what it would do and changes nothing. Want to see exactly what changes? Read the diffs in `patches/homebridge-plugin/`.

**If you're on a different plugin version**, you have three options, in order of preference:

1. **Install 1.1.25** (`npm install --save-exact homebridge-google-nest-sdm@1.1.25`, run inside the container for Docker as shown in [Part 2](#part-2-homebridge-and-the-nest-plugin)) and patch that. Simplest, and what this guide is tested against.
2. **Open an issue** on this repo asking for the patches to be re-cut against your version.
3. **Re-cut them yourself.** Take a pristine copy of your plugin's `dist/`, apply each hunk from `patches/homebridge-plugin/*.patch` by hand (they are small and commented), then `diff -u` pristine against patched to produce new `.patch` files, and bump `EXPECT_VER` in `apply-snapshot-patch.sh`. Check the [Related Issues and PRs](#related-issues-and-prs) list first — if a patch has since been merged upstream, you may not need it at all.

> **`PrebufferManager.js` is the exception to all of the above** — it is a whole file, not a diff, so there is nothing to re-cut and `patch` will never warn you that it has gone stale. On a new plugin release, check two things by hand: that `StreamingDelegate.js` still calls it the same way, and that upstream has not shipped its own prebuffer (see [#240](https://github.com/potmat/homebridge-google-nest-sdm/pull/240)) — if it has, drop ours rather than layering them. Then run `node test/prebuffer-noise.test.js` (it needs `node`, so run it on a workstation or inside the Homebridge container), which asserts the retry logging stays throttled both for a camera that was already off at startup and for one switched off after it had been streaming. It fakes ffmpeg, the clock and the timers, so it needs nothing running and finishes in about a second; it exits non-zero on failure. Also run `node test/prebuffer-dts-clamp.test.js`, which checks the reader's stderr restart rules: a burst of ffmpeg's timestamp-clamp warnings restarts the reader in all three wordings ffmpeg has used (6.0, 6.1, and 7.0 onward), including when the whole burst arrives as one chunk, while a burst below the threshold, outside the 10 s window, or of an unrelated DTS warning does not; and an RTP `bad cseq` line restarts it whatever the payload type, which ffmpeg prints in hex. Pass it a path to test another copy of the file, such as a plugin build's `dist/PrebufferManager.js`. `StreamKey.js` is a whole file too: on a new plugin release, check that `Api.js` still builds its device list in `list_devices()` the way the patch expects, then run `node test/stream-key.test.js --plugin <plugin dir>` and `python3 test/stream-key.test.py`. (The other automated checks here are [`scripts/check-drift.sh`](scripts/check-drift.sh), which compares the Pi against this repo, and [`scripts/test-prebuffer-e2e.js`](scripts/test-prebuffer-e2e.js), which needs a live restreamer.)

> **These patches live in `node_modules` and are wiped by any `npm install` that names the plugin** (`npm install homebridge-google-nest-sdm@…`), even at the same version. Re-run `apply-snapshot-patch.sh` after any plugin install or upgrade — always in that order: `npm install` first, patch script second. (That is also how you *uninstall* them: reinstall the plugin and don't re-run the patcher.)
>
> **This applies all five patches plus two new files, including the Part 6 live-view routing** — the script has no per-patch switch. If you don't want Part 6, read it first and be aware Homebridge needs `--network host`.

#### Upgrading an install made from an earlier version of this repo

When a patch file in this repo changes, a plugin patched with the previous version no longer matches it. Re-running `install.sh`, or `apply-snapshot-patch.sh` on its own, upgrades such a file in place: it checks the file's SHA-256 against [`known-generations.txt`](patches/homebridge-plugin/known-generations.txt), which lists every version of each file these patches have produced from stock 1.1.25, and if it is listed it

1. downloads the stock 1.1.25 tarball from the npm registry with `curl` (no npm needed on the host),
2. refuses unless the registry's metadata reports version 1.1.25 and the integrity hash pinned in the script, and the tarball itself hashes to that value,
3. copies the old file to `<homebridge dir>/nest-patch-backups/<UTC time>/`,
4. restores that one file from the tarball and applies the current patch,

and prints `UPGRADED: <file>`. Run it with `--dry-run` first to see which files it would upgrade. The download happens only when a file needs it.

It refuses, and changes nothing, when a patched file matches no listed version (you edited it, or it came from a copy of these patches the list does not know), when a file it would change is not writable (run it with `sudo`), when the download or a hash check fails, or when the plugin is not 1.1.25. Every refusal prints its reason. For a file you edited, put it back to stock yourself if you don't need the edits; on a host without npm (the usual case for Homebridge in Docker), for example `Api.js`:

```bash
cd "$(mktemp -d)"
curl -fsSLO https://registry.npmjs.org/homebridge-google-nest-sdm/-/homebridge-google-nest-sdm-1.1.25.tgz
# must print sha512-ipMBmrep/Y+a7ESdHw5kdXBP/5gjvIb2d48nnmx0Z1sbLA8XLGPCI/n1XH1xnpRAY9saP69wSxgT9A0XQmsDbQ==
echo "sha512-$(openssl dgst -sha512 -binary homebridge-google-nest-sdm-1.1.25.tgz | base64 | tr -d '\n')"
tar xzf homebridge-google-nest-sdm-1.1.25.tgz
P=/path/to/homebridge/node_modules/homebridge-google-nest-sdm
sudo cp package/dist/sdm/Api.js "$P/dist/sdm/Api.js"
```

then run the script again.

`install.sh` runs the patch step before it regenerates `go2rtc.yaml`, and installs its own copy of the sync script before running it, so a refusal leaves go2rtc as it was. If you run the steps by hand instead, run `apply-snapshot-patch.sh` and then this repo's `scripts/nest-go2rtc-sync.py`, not an older copy you saved elsewhere (an older one skips Nest Hub Max displays and refuses rooms with two cameras). Then reload Homebridge with `pkill`, and check with `scripts/check-drift.sh --deep`. The plugin patches and `go2rtc.yaml` have to come from the same version of this repo: the two sides each derive the stream keys, and a camera whose key differs between them gets no video. A new sync script with an older plugin gives a different key to any camera sharing its room with another camera or with a Nest Hub Max.

After re-cutting a patch, rebuild the list and commit it with the patch: `python3 scripts/known-generations.py <unpacked stock tarball>/package`. `bash test/apply-patch-upgrade.test.sh <stock tarball>` checks that the list is current.

## Part 5: Verify

Reload Homebridge to pick up the patched plugin.

```bash
docker exec homebridge pkill -x homebridge
```

> **Prefer `pkill` to `docker restart` here.** Every container start runs `npm install` against Homebridge's `package.json`. If the pinned plugin version differs from the installed one, npm reinstalls the plugin and deletes every patch you just applied: `dist/PrebufferManager.js` disappears entirely and the cameras silently revert to stock behaviour, with no error anywhere. (On 2026-08-06 a restart did exactly that; the pin then pointed at a tarball, not an npm version.) With an exact pin that matches, a restart leaves the patches alone, but killing the `homebridge` process skips the install step altogether: s6 respawns it in place, the new code is loaded and the patches survive.
>
> If you just recreated the container for the snapshot mount, that start ran the same `npm install`: with an exact pin that matches, the patches are still there. Check with `ls /path/to/homebridge/node_modules/homebridge-google-nest-sdm/dist/PrebufferManager.js`; if it is missing, re-run `apply-snapshot-patch.sh`, then reload with the command above.

After about 30 seconds:

1. **Check warm streams:** `curl -s http://127.0.0.1:1985/api/streams` — each camera should show receiver bytes increasing
2. **Check snapshot files:** `ls -la /run/nest-snaps/` — a `.jpg` per camera, refreshing every ~10 seconds (and immediately on motion events)
3. **Open Apple Home** — tiles should show real camera images instead of the placeholder

### Troubleshooting

**Tiles show the placeholder for some cameras:** Check if those cameras are switched off in the Google Home app. Google returns `FAILED_PRECONDITION: "The camera is not available for streaming"` for off cameras. The system handles this gracefully (warmer skips them, stale files are pruned, plugin shows the placeholder), but the camera needs to actually be on.

**Google Home's "Home/Away Assist"** may automatically turn cameras off when you're home. This is the most common reason for cameras that work sometimes and not others. Check: Google Home app > Settings > Home & Away Routines.

**`nest: wrong status: 400 Bad Request`** in go2rtc logs: the SDM request itself was refused, before any ICE runs. go2rtc logs only the status line, so two causes seen here look the same: the camera is switched off in the Google Home app (Google answers `FAILED_PRECONDITION`), or a hand-written `nest:` URL, where the refresh token's `//` must be encoded as `%2F%2F` and `protocols=WEB_RTC` must be present. Always generate URLs via the sync script or go2rtc's `GET /api/nest` endpoint. A stream that starts but is torn down after a few seconds with no 400 is a different problem; see [IPv6 and the Nest source](#ipv6-and-the-nest-source).

**Node v24.17.0 breaks the plugin entirely** with `ERR_STREAM_PREMATURE_CLOSE` on every OAuth call. This is a Node.js regression ([nodejs/node#63989](https://github.com/nodejs/node/issues/63989)), not a plugin bug. Fixed in Node 24.18.0. If you're on the official Homebridge Docker image, pull the latest.

**A tile intermittently drops back to the placeholder, even though the camera is on and streaming.** The snapshot endpoint returns intermittent HTTP 500s (see [Part 4](#part-4-the-snapshot-warmer)), and the plugin discards any snapshot older than 90 seconds — so a run of silently-failed warmer cycles is enough to blank the tile. The shipped warmer retries and logs, which makes this a non-event; if you have modified it, keep the retry. Diagnose with:

```bash
journalctl -t go2rtc-warmer --since -30min   # fetch failures / grey-frame rejections
ls -la --time-style=+%H:%M:%S /run/nest-snaps/   # ages must stay well under 90s
```

A snapshot around 5–6 KB (versus a normal ~150 KB at 1600x1200, measured 2026-08-07; smaller at lower resolutions) is a **grey frame** — ffmpeg decoding H264 without a usable keyframe. The warmer rejects those and keeps the previous good image.

**Everything shows "No Response" after a power failure.** Homebridge came up before the network had settled and advertised itself into an mDNS environment that wasn't ready. Restarting *avahi* does not help — Homebridge runs its **own** mDNS responder by default (`ciao`), so avahi never sees it and restarting avahi changes nothing. (If you have switched Homebridge to the Avahi advertiser, this does not apply — restart avahi first in that case.) Restart **Homebridge** instead.

To make that automatic, run a one-shot unit on a `systemd` **timer** (`OnBootSec=120`) that restarts the container, rather than ordering it `After=network-online.target` — that target is unreliable on Raspberry Pi OS and has been observed reached while DHCP was still settling, and silently skipped entirely. If your accessories depend on another service (Home Assistant, for example), poll it for a 200 before restarting so the bridge re-advertises with its accessories already loaded.

**Motion notifications not arriving on your phone?** HomeKit defaults motion notifications to **off** for new camera accessories. In the Apple Home app: tap the camera → scroll down → **Status and Notifications** → turn on **Motion Notifications** (and **Activity Notifications** if available). You also need an Apple Home Hub (Apple TV, HomePod, or iPad) for notifications to push when you're away.

## Part 6: route live view and recording through go2rtc

> **Not actually optional once you patch.** `apply-snapshot-patch.sh` has no per-patch switch, and the
> routing is unconditional — `useGo2rtc` is true for every camera that has a name, which is all of them.
> So after patching, a Homebridge whose go2rtc is missing, stopped, or serving different stream names
> **loses live view and all HKSV recording**, because ffmpeg dials `rtsp://127.0.0.1:8554/<key>` and fails.
> If you only want snapshot tiles, stop after Part 4 and do not run the patch script.

By default `homebridge-google-nest-sdm` opens its **own** WebRTC connection to Google every time you tap a camera tile — separate from the warm stream go2rtc is already holding. That means 2–3 concurrent Google streams per camera (go2rtc's preload + each HomeKit view + the Google Home app). Nest enforces a concurrent-stream limit, and hitting it is what causes tiles that hang for many seconds or "never load."

You can make HomeKit live view reuse go2rtc's already-open stream instead, over local RTSP. **Be honest with yourself about what this does:** it does **not** make a single warm camera open faster (RTSP handshake + waiting for a keyframe to start clean stream-copy is ~2–4s, similar to or slightly slower than a direct WebRTC dial). What it buys is **consistency** — one shared Google stream instead of several, so the multi-viewer contention that causes the long hangs goes away. If your only pain was the occasional minute-long hang, this fixes it. If a single camera already opens fine for you, you can skip this.

Two go2rtc patches in this fork make the RTSP path viable for Nest:

- **Keyframe requests** (`pkg/webrtc/conn.go`): go2rtc sends an RTCP keyframe request (PLI) every 2s to the Nest source, so keyframes stay ~2s fresh. Without this, an idle Nest camera stretches its keyframe interval and RTSP consumers wait a long time to start. (This is media-plane RTCP — no SDM API quota cost.)
- **`sprop-parameter-sets` in the RTSP SDP** (`pkg/webrtc/conn.go`): go2rtc captures the H264 SPS/PPS from the stream and advertises them in the RTSP `DESCRIBE`, so ffmpeg knows the video dimensions immediately and a small `-probesize` is safe.

Both are already in the `go2rtc-nestfix` image you built in Part 3.

Then patch the plugin's `dist/StreamingDelegate.js` `startStream()` — before it calls the SDM streamer, use the local RTSP stream for any camera go2rtc manages:

```javascript
// near the top of startStream(), replacing:  const nestStreamer = await getStreamer(...)
let ffmpegArgs;
let nestStreamer;
let nestStream;
const go2rtcKey = (this.camera.displayName || '').toLowerCase().replace(/[^a-z0-9]+/g, '_').replace(/^_+|_+$/g, '');
// A go2rtc-managed camera ALWAYS uses RTSP. Do not gate this on snapshot freshness:
// if the stream is briefly cold, ffmpeg fails fast, which is the correct signal. Falling
// back to a Google dial instead opens a SECOND concurrent Nest session that collides with
// go2rtc's own — the result is a blank tile AND no live video. Only an unnamed camera
// (go2rtcKey === '') takes the direct dial.
const useGo2rtc = !!go2rtcKey;
if (useGo2rtc) {
    ffmpegArgs = '-rtsp_transport tcp -analyzeduration 3000000 -probesize 5000000 -i rtsp://127.0.0.1:8554/' + go2rtcKey;
} else {
    try {
        nestStreamer = await (0, NestStreamer_1.getStreamer)(this.log, this.camera, this.config);
        nestStream = await nestStreamer.initialize();
        ffmpegArgs = nestStream.args;
    } catch (error) {
        this.logThenCallback(callback, error);
        return;
    }
}
```

**Don't hand-apply this if you can avoid it** — [`patches/homebridge-plugin/StreamingDelegate.js.patch`](patches/homebridge-plugin/StreamingDelegate.js.patch) is the authoritative version and carries details omitted here for readability. The snippet above is to explain *what* changes and *why*.

Then guard the two places that assumed a streamer object always exists:
- the FfmpegProcess construction: pass `nestStream ? nestStream.stdin : undefined` (the RTSP path has no stdin pipe; FfmpegProcess already guards `if (stdin)`)
- `stopStream()`'s teardown: `if (session.streamer) await session.streamer.teardown()`

**One required safety addition.** The go2rtc RTSP input never ends (preload keeps it warm forever), unlike a Google WebRTC stream which self-expires after 5 min. So if HomeKit abandons a session without sending any RTCP, the ffmpeg transcode would run forever. Arm an inactivity watchdog right after the socket binds in `startStream()`:

```javascript
activeSession.timeout = setTimeout(() => {
    this.controller.forceStopStreamingSession(request.sessionID);
    this.stopStream(request.sessionID);
}, useGo2rtc ? 15000 : 45000);   // 15s grace on the warm RTSP path; 45s on a direct Google dial,
                                 // which legitimately takes longer to open. The socket 'message'
                                 // handler replaces this with rtcp_interval*2 on the first RTCP.
```

This `StreamingDelegate.js` change ships as [`patches/homebridge-plugin/StreamingDelegate.js.patch`](patches/homebridge-plugin/StreamingDelegate.js.patch) and is applied by the same `apply-snapshot-patch.sh`.

> **Requires Homebridge on the host network.** The live-view patch dials `rtsp://127.0.0.1:8554` from *inside* the Homebridge container, so `127.0.0.1` has to be the same host go2rtc listens on. Run the Homebridge container with `--network host` (as go2rtc does). If Homebridge is on Docker's default bridge network instead, `127.0.0.1` points at the container itself and the live-view dial fails — use the host's LAN IP, or move Homebridge to `--network host`. The **snapshot** path doesn't care (it's a file bind-mount), so this only affects Part 6.

### HKSV recording rides the warm stream too — and this matters more than live view

The same `StreamingDelegate.js` patch routes **HomeKit Secure Video recording** through the warm RTSP stream as well, using the same name-based check: any camera with a matching go2rtc stream records from it.

By default, when motion fires, the plugin's recording handler (`handleRecordingStreamRequest`) opens **yet another** fresh Google WebRTC session — a *second* concurrent stream for that camera (a *third* if you're also viewing live). That tips Nest over its per-device concurrent-stream limit, and every recording triggers an ugly cascade: the second dial contends with go2rtc's warm stream → go2rtc's stream gets throttled/dropped → it reconnects (a burst of `retry=` in the go2rtc log) → and the recording itself decodes garbage (`concealing 3721 DC/AC/MV errors in I frame`, corrupt frames) because it started against a contended, half-broken stream. The system "self-heals" a minute later, but the clip is ruined.

Routing recording through the warm RTSP stream instead (`rtsp://127.0.0.1:8554/<key>` for any go2rtc-managed camera) eliminates all of it: no second session, no contention, no reconnect burst, and the recorder runs against a clean, already-established stream. (As of the prebuffer work below, that recorder no longer transcodes video at all — see *Recording copies video*.) Measured before/after on a Pi 4: decode errors dropped from **thousands per recording to ~zero**, and recording-induced reconnect spikes went to **none**. This ships in `StreamingDelegate.js.patch`. It is no longer the only change in that function — the same patch also carries the audio fix, the video-copy change, and the prebuffer feed described below — and `HksvStreamer.js` now has its own patch too (it must accept a `Readable` on stdin for the prebuffer, and end ffmpeg's stdin on source close).

The patch also carries two teardown fixes the RTSP path needs.

The first is **not optional**. On the RTSP path there is no streamer object, but the base plugin's `closeRecordingStream` calls `recordingSessionInfo.nestStreamer.teardown()` unguarded. That throws a **synchronous** `TypeError` — which `Promise.resolve` does *not* absorb — out of `closeRecordingStream`, so `recordingSessionInfo` never clears and **recording is permanently wedged after the first clip on every go2rtc camera**. The patch hands that branch a no-op streamer (`{ teardown: async () => {} }`) so the unguarded call is harmless.

The second: the recording session must be reset in a `finally`, so a generator that throws cannot leave `handlingRecordingStreamingRequest` stuck true and block every later recording. (The related destroy-prior-session fix for issue #150 is **not** ours to claim here — it merged upstream as PR #217 and is already in stock 1.1.24; the patch carries it only as context.)

### The prebuffer: why clips used to open *after* the person had gone

Recording only starts once HomeKit asks for it, which is downstream of Google's Pub/Sub
delivery. Measured on this deployment:

```
Google event timestamp -> Pub/Sub delivery :  median 7.5s  (mode ~2s, p75 47.8s)
delivery -> ffmpeg connected + keyframe    :  ~1.0s
                                              ------
event timestamp -> first recorded frame    :  ~8.5s at the median (~3.0s at the mode)
```

Worse, Google's timestamp is itself late. For one doorbell event Google's *own* clip began
**6.1s before** the timestamp it published to us, so we were ~9.7s behind what Google
captured. A person walking to a door is gone by the first frame.

That mattered far more than it sounds, because of what HomeKit does next. If a camera's
**Recording Options** are set to People/Animals/Vehicles (rather than Any Motion), the hub
runs its *own* analysis on the footage and **silently discards the clip if it finds no
qualifying subject**. Every layer reports success — `closeRecordingStream` returns
`reason=NORMAL`, no error anywhere — and the clip simply never appears. That is the real
cause of "the doorbell missed someone", and it is not fixable by anything on the camera side.

`PrebufferManager.js` (new file) fixes it. Per camera it continuously remuxes the warm go2rtc
stream with `-c copy` into a rolling in-memory ring of fragmented-MP4 fragments, each
beginning on a keyframe. **No encoding**, so it costs roughly 150 KB/s and a few percent of
one core per camera, and about 2 MB of RAM. When a recording starts, the recorder is fed
`[buffered history][live]` through stdin, so the clip opens *before* the trigger.

Two design points worth keeping if you modify it:

- **Anchor to the event timestamp, not to "now".** Connection time varies with Pub/Sub
  latency (median 7.5s, p75 47.8s here — see the table above), so anchoring to the moment ffmpeg connects makes the
  recovered window vary by seconds run to run. `Camera.js` latches the Google timestamp when
  a STARTED motion/person event fires; the recorder anchors to that.
- **Advertise the pre-roll you actually want kept.** This was originally documented the
  other way round, and that was wrong. HomeKit does not merely bound its request by the
  advertised `prebufferLength` — it TRIMS the stored clip to it. A measured event
  (2026-07-29 16:06) served ~11 s of history and the kept clip began at exactly
  trigger-minus-4 s, with everything earlier discarded. Advertising a token 4000 ms
  therefore throws away most of what the ring recovers, and since the recording request
  arrives seconds AFTER the event timestamp, a 4 s ceiling means the median clip still
  starts after the subject has gone. Advertise `min(hksvPrebufferSeconds, retention)`.

Verified: a real doorbell event now opens on an empty porch **5 seconds before** the subject
appears, where it previously opened on their back as they left.

**It works, and it stays working.** Early on it did not — the ring would fill for hours and
then stop, and clips went back to opening late or not at all. That turned out not to be the
prebuffer at all but the go2rtc wrong-receiver bug described below, which starves a reader
silently. With that fixed (`nestfix-1.9.14-4`), measured over a full day on a Pi 4 with four
cameras:

| | before the receiver fix | after |
|---|---|---|
| reader stall-kills / 18h | **416** (300 on the doorbell) | **0** |
| longest reader uptime | ~61 seconds | **20.5 hours**, unbroken |
| video receivers per producer | 2 (one starved) | 1 |
| real events recorded | intermittent | every one, `reason=0` |

A live doorbell press on the morning after: motion at `10:30:37`, recording requested the same
second, **9.1 s of pre-trigger history served**, hub accepted the clip. Two more that morning
on another camera, both clean. So the pre-roll is not a lab result — it is what the hub
actually receives on a real press.

Config keys (both optional; the feature is **off** unless the first is set):

| Key | Default | Meaning |
|---|---|---|
| `hksvPrebufferSeconds` | unset (off) | Pre-trigger footage to serve AND advertise, in seconds. The hub trims the stored clip to the advertised value, so this bounds what is actually kept. Must not exceed the retention below. |
| `hksvPrebufferRetainSeconds` | `15` | How much history to hold in RAM per camera. Must comfortably exceed `hksvPrebufferSeconds` plus Pub/Sub delivery latency. |

```json
{
  "platform": "homebridge-google-nest-sdm",
  "hksvPrebufferSeconds": 6,
  "hksvPrebufferRetainSeconds": 15
}
```

Confirm it is working:

```bash
docker logs homebridge 2>&1 | grep "prebuffer.*serving"
# [prebuffer:front_door] serving 5 buffered fragments (~8.7s of history)
```

### Recording copies video — the transcode was never necessary

The stock recording path re-encodes with libx264. It does not need to, and the reason it did
is a chain of two unrelated-looking lines: the plugin advertises
`video.parameters.profiles: [HIGH]` for recording, and `handleRecordingStreamRequest` then
derives `-profile:v` from whatever the controller selected. Since Nest emits **Main**, that
combination forces a re-encode on every clip.

Nothing on the HomeKit side compares delivered bytes against the negotiation — hap-nodejs
treats each fragment as an opaque buffer and never parses `moof`/`mdat`/SPS. The proof is in
this very plugin: its **live** path already advertises Main and streams with `-codec:v copy`.
Upstream precedent too — homebridge-unifi-protect advertises Main *only* and records with
copy; scrypted copies whatever the camera emits and treats transcoding as a debug option.

So on any go2rtc-sourced camera the recorder now uses `-codec:v copy`. Only audio is
transcoded (Opus → AAC-ELD, which HomeKit genuinely requires). Measured on a Pi 4 with a
1600×1200 doorbell:

| | transcode | copy |
|---|---|---|
| CPU | ~1.8 of 4 cores | remux only |
| Encoder throughput | ~1.37× realtime | n/a |
| Frame rate | had to be capped to 15 to keep up | the source's native rate |
| Video | a re-encode of Google's encode | Google's original bytes |

That throughput figure was the margin against the hub's fragment timeout; under concurrent
load the transcode could fall below realtime, which is when clips truncate. With no encoder
there is nothing to fall behind.

Two things to know:

- **Fragment length becomes the source's IDR cadence** (~1.67 s here) rather than the
  negotiated 4000 ms. That is within contract: hap-nodejs documents `fragmentLength` as a
  maximum ("must not be longer than"), and `-movflags frag_keyframe` guarantees every
  fragment starts on a keyframe. Don't try to group fragments to reach 4000 ms — it is
  unnecessary and multi-`moof`-per-yield isn't something the spec describes.
- **The advertisement is deliberately left as `[HIGH]`.** Changing it would alter the
  supported-configuration hash, which makes hap-nodejs discard every hub's persisted selected
  configuration and forces a renegotiation. Copy needs no such change. `[LEVEL4_0]` must stay
  regardless — 1600×1200 is 7,500 macroblocks per frame, which exceeds Level 3.1/3.2's
  maximum frame size at *any* frame rate.

The libx264 block is retained for the non-go2rtc fallback path only.

### Confirm it's routing through RTSP

Enable Homebridge debug logging, tap a camera tile, and look for the patch's own line:

```bash
docker logs homebridge 2>&1 | grep "Using local go2rtc RTSP"
```

If it appears, live view is routed to the warm stream. That line appears whenever the camera's key is non-empty, even if go2rtc has no stream by that name: the plugin never falls back to a Google dial for a camera with a key, so a wrong key shows up as ffmpeg failing against `rtsp://127.0.0.1:8554/<key>` and a tile that will not play. (A Google dial instead means the key came out empty: a camera with no room, or one alone in a room whose name has no ASCII letter or digit, such as 居間. Rename the room in Google Home to give it a stream.) To check a key, compare the camera's key (its display name, lowercased, other characters → `_`; see [Key derivation](#discover-cameras-and-generate-the-config)) against the stream names in `curl -s http://127.0.0.1:1985/api/streams`. The accessory name can be an old one kept in Homebridge's cache (see [After a room change](#after-a-room-change-homebridge-keeps-the-old-name)), so it is not a reliable guide to the key.

To undo Part 6: reinstall the plugin (`npm install --save-exact homebridge-google-nest-sdm@1.1.25`, inside the container for Docker) and don't re-run the patch script. That reverts all five patches and removes `PrebufferManager.js` and `StreamKey.js`, so re-apply them if you still want the snapshot fix — there is no per-patch switch.

### When go2rtc receives but forwards nothing — check this FIRST

On 2026-07-30 a doorbell stream spent a morning in a state where go2rtc kept pulling from
Google at ~150 KB/s while delivering **nothing** to its consumers. Measured over 60s:

| | producer `bytes_recv` | video receiver `bytes` (consumers attached) |
|---|---|---|
| broken stream | 45.9 → 50.5 → 54.6 MB, climbing | frozen, unchanged |
| healthy stream | climbing | climbing |

go2rtc logged **no error at all**. Everything downstream looked like a different bug: the
prebuffer ring reader was starved and stall-killed every 60s, the fallback direct dial was
starved too, and every clip was lost with `closeRecordingStream reason=6`. Hours were spent
on the plugin before the real fault was found one layer down.

**This is the opposite of a "drought."** A drought is *inbound* drying up, which the fork's
watchdog in `pkg/webrtc/conn.go` already handles by re-dialling. This is *outbound* dying
while inbound stays healthy — so the drought watchdog cannot see it, by construction. Same
symptom, inverted mechanism.

Root cause is upstream, in stock go2rtc's producer reconnect (`internal/streams/producer.go`):
a receiver that fails to match a media/codec on re-dial is skipped by a bare `continue`, and
the following `conn.Stop()` closes it, severing every consumer attached to it — permanently
and silently. It is directly visible in the API: a consumer whose sender reports a `parent`
receiver id that no longer exists in the producer.

Diagnose (**note the API is on 1985 here, not go2rtc's default 1984**), sampling twice at
least 30s apart, since these are cumulative counters and one sample proves nothing:

```bash
curl -s http://127.0.0.1:1985/api/streams
```

Compare each producer's `bytes_recv` against the `bytes` on its **video** receivers that have
a non-empty `childs` list. Producer climbing + receiver frozen = wedged. Two counters that
look useful and are **not**: before go2rtc v1.10.0 an RTSP consumer's `bytes_send` increments
only in the error branch (it counts *failed* writes; [#2388](https://github.com/AlexxIT/go2rtc/issues/2388)),
and the `preload` consumer's counter freezes permanently
once that consumer has been severed, even while everything else is healthy.

Recovery is `docker restart go2rtc`. There is no per-stream restart in the API — `PATCH` only
calls `SetSource` and never touches the wedged connection, and `DELETE`+`PUT` rewrites the
config while leaking the running stream. Expect ~10 minutes of reader churn afterwards as
streams settle; that is normal, not a second fault.

`scripts/go2rtc-wedge-detector.py` automates the detection. It is **dry-run by default** —
run it unarmed first:

```bash
python3 scripts/go2rtc-wedge-detector.py --api http://127.0.0.1:1985/api/streams
```

Add `--arm` only after a quiet period confirms no false positives on your cameras. Its
defaults (500 KB per 30s interval before a frozen receiver counts as evidence) assume a Nest
source whose audio is ~4–8 KB/s; a source with high-bitrate audio needs re-tuning, because
`bytes_recv` counts audio RTP too while the signal is video-only.

`install.sh` runs it continuously, detect-only: it copies the script into `--scripts-dir`,
writes `/etc/systemd/system/go2rtc-wedge-detector.service` (the unit below, with its user and
paths filled in) running as the user who ran the installer, logs to `/var/log/nest/wedge-detector.log` with a weekly
`/etc/logrotate.d/nest-wedge` entry, and enables and restarts the unit. To arm it, add `--arm`
to the end of the `ExecStart` line, then
`sudo systemctl daemon-reload && sudo systemctl restart go2rtc-wedge-detector`; that user must
be in the `docker` group for the recovery command to work. A later run of `install.sh` keeps
`--arm` if it finds it on `ExecStart` (a mention in a comment does not count). It replaces any
unit already there, including one you wrote by hand from the steps below: other edits are lost,
and its output moves from the journal to that log file.

Without `install.sh`, write the same unit yourself, replacing `YOUR_USER` and the script path:

```ini
[Unit]
Description=Detect a go2rtc stream that receives media but forwards none of it
Documentation=https://github.com/ajplotkin/nest-homekit-cameras#when-go2rtc-receives-but-forwards-nothing--check-this-first
After=docker.service
Wants=docker.service

[Service]
Type=simple
User=YOUR_USER
# Without --arm on ExecStart this only observes and logs. To arm it, append --arm to
# ExecStart, then: sudo systemctl daemon-reload && sudo systemctl restart go2rtc-wedge-detector
ExecStart=/usr/bin/python3 /home/YOUR_USER/scripts/go2rtc-wedge-detector.py --api http://127.0.0.1:1985/api/streams --interval 30
StandardOutput=append:/var/log/nest/wedge-detector.log
StandardError=append:/var/log/nest/wedge-detector.log
Restart=always
RestartSec=30

[Install]
WantedBy=multi-user.target
```

```bash
sudo mkdir -p /var/log/nest
sudo systemctl daemon-reload
sudo systemctl enable --now go2rtc-wedge-detector.service
tail -f /var/log/nest/wedge-detector.log
```

The log goes to that file, not the journal, so `journalctl -u go2rtc-wedge-detector` shows
only systemd's own start and stop lines. Because systemd holds the file open, rotate it with
`copytruncate`, as the `install.sh` logrotate entry does.

Confirm what is actually running before trusting it — the log line states it, and so does the
process:

```bash
grep armed= /var/log/nest/wedge-detector.log | tail -1
ps -eo args | grep "[w]edge-detector.py"
```

One caveat worth knowing: `/api/streams` marshals the full stream map without holding
`streamsMu`, so polling it concurrently with a config-time stream mutation is theoretically
unsafe. Nothing mutates streams at runtime in this setup, but it is a reason not to poll far
more aggressively than the 30s default.

### The wrong-receiver bug — why a cold dial delivers audio but never video

A separate go2rtc fault, and the one behind most "the ring never fills" symptoms.

Every Nest producer ends up with **two** video receivers, and only one is ever fed:

```
receiver 34852  childs=true   bytes=0        profile=<nil>   <- the reader is attached HERE
receiver 34856  childs=false  bytes=3546841  profile=Main    <- all the video arrives HERE
rtsp video sender  parent=34852  bytes=None
rtsp audio sender  parent=34854  bytes=55349                 <- audio flows normally
```

`getMediaCodec` resolves the codec from the payload type Nest actually transmits, but the
narrowing of `media.Codecs` to that entry happens *after* `Connection.GetTrack`. A consumer
that wired up earlier matched the **first** codec in the answer's list, and `GetTrack` compares
receivers by `*Codec` **pointer** identity — so the two disagree and a second receiver is
created. `Codec.Match` elsewhere compares by name/clock-rate/channels, so the codebase matches
by value in one place and by pointer in another.

Audio is unaffected (one Opus payload type, no ambiguity), and that is exactly what makes it so
quiet: ffmpeg keeps reading audio, so its socket timeout never fires, and `-movflags
frag_keyframe` cannot cut a fragment without video keyframes. The reader sits alive, silent,
with nothing on stderr.

**It is deterministic, not intermittent.** A *cold* dial always mis-binds; a *warm* attach
always binds correctly, because by then `OnTrack` has narrowed `media.Codecs` to the single real
codec. That is why a camera can be healthy for hours and then break the moment everything
re-dials at once (a Homebridge or go2rtc restart).

Diagnose — a video receiver with `childs` but zero `bytes`, beside one with bytes and no
`childs`:

```bash
curl -s http://127.0.0.1:1985/api/streams | python3 -c "
import sys,json
d=json.load(sys.stdin)
for n,s in d.items():
    for p in s.get('producers') or []:
        for r in p.get('receivers') or []:
            c=r.get('codec') or {}
            if c.get('codec_type')=='video':
                print(n, r.get('id'), 'childs=%s'%bool(r.get('childs')),
                      'bytes=%s'%r.get('bytes'), 'profile=%s'%c.get('profile'))"
```

**Workaround until the fix ships: warm the stream before the reader attaches.** One snapshot
request forces the producer up and lets `OnTrack` narrow the codec, so the reader's next
connection is a warm attach and binds correctly:

```bash
curl -s -o /dev/null "http://127.0.0.1:1985/api/frame.jpeg?src=front_door"
```

Verified on this deployment: both cameras went from a repeating 22s fast-fail loop to
`reader_video_parent == fed_receiver` and stayed healthy. This is also why the snapshot warmer
service matters for more than snapshots.

## Reference

### SDM API Quotas

Source: [developers.google.com/nest/device-access/project/limits](https://developers.google.com/nest/device-access/project/limits)

| Limit | Value |
|---|---|
| `devices.executeCommand` per project/user | 10 QPM |
| Per trait command per device | 5 QPM |
| CAMERA/DOORBELL device instance | 30 QPM or 100 QPH |

Preload costs ~12 `ExtendWebRtcStream` calls/hour/camera — well within the 100 QPH device limit. The warmer makes zero SDM calls (it reads from go2rtc's local cache).

Note that the two limits that matter are scoped differently. The **100 QPH is per camera** (per device instance), so it does *not* get tighter as you add cameras — a warm stream is ~12 extends/hour whether you run 1 camera or 20, and each stays far under its own 100/hour. The one that *is* shared is **`devices.executeCommand` at 10 QPM per project/user**: each stream setup or extend is one command, so bursts matter. In steady state 20 cameras extend ~4 times/minute combined (well under 10 QPM), but if a go2rtc restart re-establishes many streams at once you can momentarily approach the per-minute cap and see a few `429`/`RESOURCE_EXHAUSTED` retries as they stagger out — harmless, and the reason the fork removed the tight inner retry loop (see Part 3) that used to amplify this.

A camera that's **switched off** costs a little more than an active one: the fork retries its cold preload every ~2 minutes (one `GenerateWebRtcStream` each) until it comes back — roughly 30 calls/hour per off camera, still well under the per-camera 100 QPH. If you keep many cameras off for long stretches and want to trim that, lengthen the retry interval in `retryPreload` (`internal/streams/preload.go`).

### Performance (measured on Raspberry Pi 4, arm64)

| Metric | Value |
|---|---|
| Cached snapshot served | ~26 ms |
| CPU (idle, with 3 warm streams) | ~0% (brief spikes during 10s transcode cycle) |
| Bandwidth per camera | ~1.5 Mbps continuous |
| RAM for snapshot files | ~200 KB |
| Stream startup (with PR #212 + `vEncoder: "copy"`) | First keyframe at +2127ms |
| CPU per HKSV recording (transcode, before) | ~1.8 of 4 cores, ~1.37x realtime |
| CPU per HKSV recording (copy, now) | remux + audio only |
| Prebuffer ring, per camera | ~150 KB/s, ~2 MB RAM, a few % of one core |
| Pre-trigger footage recovered | ~10.7s (clip opens ~5s before the subject appears) |

### None of this needs a bigger box

Every problem here has an expensive solution and a cheap one, and the expensive one is
usually the obvious one. The whole point of this setup is that it takes the cheap route each
time — so it runs comfortably on a 2 GB Pi 4 with room to spare for whatever else that Pi
is doing.

Measured on that Pi, steady state, four cameras (two live, two switched off):

```
load average           0.6 - 1.2                (4 cores, WHOLE box incl. non-camera
                                               containers; sampled 2026-08-07)
go2rtc                 8-18% of ONE core
ffmpeg ring readers    1-9% of one core each
entire camera stack    ~121 MB RAM
snapshot cache         tmpfs (RAM) — zero SD-card writes
```

Where the savings come from, in rough order of size:

- **Recording copies instead of re-encoding.** The transcode was ~1.8 of 4 cores per clip and
  ran at only ~1.37× realtime, so two concurrent recordings could fall behind and truncate.
  Copy has no encoder to fall behind. This is the single biggest win, and it turned out the
  transcode was never required — see *Recording copies video*.
- **The prebuffer is a remux, not a recorder.** It never decodes or encodes; it copies
  keyframe-aligned fragments into RAM and drops them out the back. ~150 KB/s and ~2 MB per
  camera buys ~9 s of pre-trigger footage. Continuous *recording* of four cameras would cost
  orders of magnitude more and is what the plugin's own README calls impractical.
- **Snapshots are served from RAM, not generated on demand.** A warm JPEG per camera lives on
  tmpfs and is read in ~26 ms. Nothing decodes a frame per tile request, and nothing writes to
  the SD card — which matters, because a snapshot-per-request design on an SD-backed Pi is a
  wear problem as much as a CPU one.
- **One Google session per camera, shared.** go2rtc holds a single SDM/WebRTC session and fans
  it out to the snapshot warmer, live view and HKSV recording alike. Stock, each of those opens
  its own dial, so a recording during a live view is a second concurrent session for the same
  device. Fewer dials, less contention, and it stays inside the per-device limit no matter how
  many things are watching.
- **Audio is the only thing still transcoded**, because HomeKit requires AAC-ELD and Nest sends
  Opus. That is cheap and unavoidable.

For context on the memory figure: ~121 MB covers go2rtc, the per-camera ring readers and the
snapshot cache together. Adding cameras costs roughly a ring reader each — tens of MB, not
hundreds — because nothing in the path buffers video beyond the few seconds of pre-roll.

### Testing the prebuffer

The ring is easy to break in ways that look fine: it can serve nothing, serve a stale
init segment, or ignore the anchor and hand over minutes-old footage as though it were
the trigger moment. None of that shows up as an error anywhere.

```bash
node scripts/test-prebuffer-e2e.js \
  /path/to/homebridge-google-nest-sdm/dist /tmp/clip.mp4 \
  rtsp://127.0.0.1:8554 front_door
```

It needs `node`, `ffmpeg` and `ffprobe` on the machine that runs it. The Homebridge image ships `node` and the plugin's bundled `ffmpeg` but no `ffprobe`, so run it on a workstation that can reach go2rtc's RTSP port (or in a throwaway `node` container with `ffmpeg` installed). Point it at a camera that is streaming: it checks the clip has both video and audio.

It fills the ring against your real restreamer, asks for history anchored in the past,
records a short live window, and then measures the finished clip. The assertions are
written so a broken ring fails rather than passes quietly:

- the clip must be **longer** than the live window — a ring serving nothing produces a
  clip exactly as long as the window
- the clip must **not** be longer than the history requested plus a fragment of slack —
  a ring that ignored the anchor and dumped its whole retention would otherwise pass
- the consumer must be released on destroy, since a leaked subscription keeps the ring
  queueing for a recording that has already ended

A healthy run recovers roughly `hksvPrebufferSeconds` of extra footage. It caught the
advertised-`prebufferLength` ceiling in practice: the same run recovered ~9 s before that
was fixed and ~11 s after.

### Checking for drift

A long-lived install stops matching the repo it came from. You fix something on the box to
restore service and mean to commit it later; you commit a fix here and mean to deploy it later.
Neither is noticed, because nothing compares the two — drift is normally found by accident,
while looking at one file for an unrelated reason.

```bash
./scripts/check-drift.sh --deep --host you@your-pi \
  --homebridge /path/to/homebridge --scripts /path/to/scripts
```

Run it from a checkout of this repo on your workstation (macOS or Linux). `--deep` needs `npm` (to fetch stock 1.1.25) and the [GitHub CLI](https://cli.github.com/) (`gh`, for the go2rtc comparison); without either, that check is skipped and says so.

It is **strictly read-only** — it never copies, patches or restarts anything. That is deliberate:
the thing it exists to catch is a stale patch script quietly reverting good code, so a checker
that could also "fix" would be the same hazard wearing a different hat.

It reports, in order:

- **Byte-identical artifacts** — the scripts, `PrebufferManager.js` and `StreamKey.js`, which should match exactly.
- **Plugin version** — the `package.json` version field, as metadata only (see below).
- **Reproducibility** (`--deep`) — fetches pristine `EXPECT_VER` from npm, applies this repo's
  diffs, and compares the result to your live `dist/`. Byte-identical or it isn't reproducible.
  This is the only check that actually proves your deployment is the one documented here.
- **go2rtc** — patch markers in the running binary, plus a **generation** check that compares the
  binary's self-reported git revision (`GET /api` -> `.revision`) against the fork tag `install.sh`
  builds. A mismatch is drift, not advice. A binary built without git (anything compiled in
  `golang:*-alpine`, including `install.sh` before 2026-10-30) carries no revision, and the check
  reports it as `unproven` (not drift, but the run no longer ends "Everything checked is in
  sync"); rebuild with `./install.sh --rebuild` to make it provable.
- **Recovery kit freshness** — whether `~/nest-recovery/` on the box still matches the repo, since
  that kit is what you run when the patches are wiped (a plugin reinstall, or a container start
  whose pin no longer matches the installed version).
- **Process age** — whether Homebridge has actually been reloaded since the last `dist/` write.
- **Repo go2rtc patch vs fork tag** (`--deep`) — whether `patches/go2rtc-nest.patch` and the fork
  tag describe the same code, file by file.
- **Deployment inputs** — `vEncoder: copy` and the prebuffer setting in `config.json`, the number
  of go2rtc streams, and, if you keep copies of the systemd unit files in `<scripts>/systemd-units/`, whether they still match `/etc`.
- **Stale whole-file patch blobs** — this repo shipped whole-file copies before 2026-07-19 and
  moved to unified diffs precisely because pasting a stale whole file silently reverts everything
  done since. Any surviving `*.patched` tree can still do that, so it is flagged.

**What it does and does not check — read this before trusting a green result.** It now
covers the go2rtc side, which it did not used to. On every run it reports whether the running
binary is patched and whether its revision matches the fork tag this repo ships; a mismatch
reads `WRONG BUILD` and names both revisions. Adding `--deep` also verifies that all 25 files
in `patches/go2rtc-nest.patch` match that tag, and separately reproduces the plugin's `dist/`
from stock 1.1.25 plus the repo's patches.

That check exists because the blind spot was not hypothetical: the keyframe-watchdog fix
(4s → 60s) lived in `patches/go2rtc-nest.patch` here for days while the fork tag the guide told
people to build from still shipped the old 4s version, and a drift report could not have
revealed it. It caught the same class of drift again on 2026-09-16, when the patch and the tag
had moved to `nestfix-1.9.14-15` and this README still pinned `-11`.

Still outside its scope: `go2rtc.yaml` stream contents beyond a count, and whether the
warmer/wedge systemd units are enabled as opposed to merely matching.

**`package.json` is reported but never treated as authoritative.** Patching `dist/` in place
doesn't make npm rewrite the version field, so a plugin whose code matches one release can keep
reporting another indefinitely. It still matters — `apply-snapshot-patch.sh` compares that field
against its `EXPECT_VER` and refuses to run when they differ — but it says nothing about which
code is executing. Only `--deep` answers that.

> **Pin the plugin to the version the patches were cut from.** If your Homebridge
> `package.json` pins a fork or tarball whose version field differs from `EXPECT_VER`, the
> recovery script refuses on the one machine you need it on, and every wipe becomes manual
> surgery. This deployment pinned a tarball reporting `1.1.23` whose `dist/` was byte-identical
> to npm `1.1.24`; repointing the pin to `1.1.24` changed no running code and restored
> one-command recovery. (That was before the move to 1.1.25; the pin is now `1.1.25`.)

> **Keep the recovery kit ON the box.** "Re-run `apply-snapshot-patch.sh`" is only useful if the
> script and `patches/` are actually there — a wipe is exactly when you don't want to be copying
> files over first. Stage them once:
>
> ```bash
> ssh you@your-pi 'mkdir -p ~/nest-recovery/scripts ~/nest-recovery/patches'
> scp -r scripts/apply-snapshot-patch.sh you@your-pi:~/nest-recovery/scripts/
> scp -r patches/homebridge-plugin you@your-pi:~/nest-recovery/patches/
> ```
>
> (`patches/homebridge-plugin` includes `known-generations.txt`, which the script needs to upgrade a file patched by an older kit.)
>
> Then recovery is `sudo env HOMEBRIDGE_DIR=/path/to/homebridge bash ~/nest-recovery/scripts/apply-snapshot-patch.sh` followed
> by the `pkill` reload.

Exit status is 0 when clean and 1 on drift, so it works as a cron canary. When something has
drifted, establish the **direction** before copying anything: the repo may be ahead (deploy it),
or the box may be ahead and carrying an undeployed hotfix (commit it).

### Related Issues and PRs

- [go2rtc #2311](https://github.com/AlexxIT/go2rtc/issues/2311) — `nest: wrong status: 400` / IPv6 ICE failure diagnosis
- [homebridge-google-nest-sdm #214](https://github.com/potmat/homebridge-google-nest-sdm/issues/214) — Api.js crash on `relationUpdate` events
- [homebridge-google-nest-sdm #215](https://github.com/potmat/homebridge-google-nest-sdm/issues/215) — README corrections (project ID confusion, self-hosted Pub/Sub, Node regression)
- [homebridge-google-nest-sdm PR #212](https://github.com/potmat/homebridge-google-nest-sdm/pull/212) by [@littlepope81](https://github.com/littlepope81) — stream startup latency + configurable `analyzeduration`/`probesize` — **merged in 1.1.24**
- [homebridge-google-nest-sdm PR #216](https://github.com/potmat/homebridge-google-nest-sdm/pull/216) — the Pub/Sub auto-reconnect fix from this repo — **open** (events silently stopping after a connection drop); still carried here as `Api.js.patch`, which also carries the `StreamKey.js` hook for two or more cameras in one room, so it stays even if #216 is merged
- [homebridge-google-nest-sdm PR #217](https://github.com/potmat/homebridge-google-nest-sdm/pull/217) — the HKSV recording session-leak fix from this repo (orphaned ffmpeg / memory growth; relates to #150) — **merged in 1.1.24**
- [homebridge-google-nest-sdm PR #223](https://github.com/potmat/homebridge-google-nest-sdm/pull/223) — HKSV recording-lifecycle hardening from this repo (hang-on-dead-input, stale-close, teardown-rejection) — **merged in 1.1.24**
- [homebridge-google-nest-sdm PR #224](https://github.com/potmat/homebridge-google-nest-sdm/pull/224) — reset the recording session in a `finally` (follow-up to #223) — **open**; still carried here in `StreamingDelegate.js.patch`
- [homebridge-google-nest-sdm PR #218](https://github.com/potmat/homebridge-google-nest-sdm/pull/218) by [@littlepope81](https://github.com/littlepope81) — hardens the Pub/Sub handler against `relationUpdate`/malformed events ([issue #214](https://github.com/potmat/homebridge-google-nest-sdm/issues/214)) — **merged in 1.1.24** (this repo's `Api.js.patch` now reuses the base guard and only adds reconnect)
- [homebridge-google-nest-sdm PR #219](https://github.com/potmat/homebridge-google-nest-sdm/pull/219) by [@littlepope81](https://github.com/littlepope81) — drops replayed/stale events so a reconnect/restart backlog can't fire phantom motion/recordings — **merged in 1.1.24** (this repo relies on the base plugin's version; the standalone Camera.js/Doorbell.js stale-event patches were dropped once it merged)
- [homebridge-google-nest-sdm PR #225](https://github.com/potmat/homebridge-google-nest-sdm/pull/225) by [@littlepope81](https://github.com/littlepope81) — stops Google API errors writing the OAuth Bearer token (and the event-image token) into `homebridge.log` — **merged in 1.1.25**, which is why the patches here are now cut against 1.1.25

- [homebridge-google-nest-sdm #231](https://github.com/potmat/homebridge-google-nest-sdm/issues/231) — `MAX_EVENT_AGE_SECONDS = 30` discards real events, because Pub/Sub first deliveries are routinely 46-57s late — **open**; this repo raises the gate to 120s in `Camera.js.patch`
- [homebridge-google-nest-sdm #232](https://github.com/potmat/homebridge-google-nest-sdm/issues/232) — HKSV clips truncated by x264 lookahead/B-frames, which a live source can never recover from — **open**; now moot on the go2rtc path, which no longer encodes at all
- [homebridge-google-nest-sdm #233](https://github.com/potmat/homebridge-google-nest-sdm/issues/233) — `prebufferLength: 4000` advertised to HomeKit with no prebuffer implemented behind it — **open**; answered by `PrebufferManager.js` here, submitted upstream as [PR #240](https://github.com/potmat/homebridge-google-nest-sdm/pull/240) (*Add an opt-in HKSV pre-trigger buffer*, open)
- [homebridge-google-nest-sdm #234](https://github.com/potmat/homebridge-google-nest-sdm/issues/234) — every HKSV clip recorded **silent**: an unconditional `-an` at the head of `videoArgs` overrode the whole AAC-ELD block, because `HksvStreamer` appends videoArgs *after* audioArgs — **open**; fixed here in `StreamingDelegate.js.patch`

- [homebridge-google-nest-sdm #235](https://github.com/potmat/homebridge-google-nest-sdm/issues/235) — HKSV recording re-encodes video unnecessarily; `-codec:v copy` works and the `-profile:v` requirement is self-imposed — **open**
- [homebridge-google-nest-sdm PR #237](https://github.com/potmat/homebridge-google-nest-sdm/pull/237) — the silent-recordings fix from this repo (issue #234) — **open**
- [homebridge-google-nest-sdm PR #238](https://github.com/potmat/homebridge-google-nest-sdm/pull/238) — copy the camera H.264 for HKSV recording on the WebRTC path, dropping the libx264 transcode (issue #235); RTSP cameras keep transcoding — **open**
- [homebridge-google-nest-sdm #230](https://github.com/potmat/homebridge-google-nest-sdm/issues/230) by [@littlepope81](https://github.com/littlepope81) — "Serve real snapshot tiles and advertise HKSV motion triggers" — **open**; this repo is a working end-to-end implementation of exactly that, which is why [#236](https://github.com/potmat/homebridge-google-nest-sdm/issues/236) from here was closed as a duplicate of it

**go2rtc bugs found while building this (reported upstream):**

- [go2rtc #2389](https://github.com/AlexxIT/go2rtc/issues/2389) — a WebRTC producer creates **two** video receivers for one codec, and consumers can attach to the one that is never fed. `getMediaCodec` resolves the codec from the transmitted payload type, but `media.Codecs` is narrowed only *after* `GetTrack`, which matches receivers by `*Codec` **pointer** identity. Audio is unaffected (single Opus payload type), so ffmpeg keeps reading audio, its socket timeout never fires, and `frag_keyframe` never cuts a fragment — the reader sits alive and silent. **This is the root cause of "the prebuffer ring never fills"**; a cold dial always mis-binds, a warm attach never does — **closed 2026-11-28, fixed** by #2480 (merged 2026-11-26), released in v1.10.0; [ae08f38](https://github.com/AlexxIT/go2rtc/commit/ae08f3867), the maintainer's rework of [PR #2412](https://github.com/AlexxIT/go2rtc/pull/2412) by [@ucbmckee](https://github.com/ucbmckee), also locks `GetTrack` so a consumer and `OnTrack` cannot create a second receiver concurrently; fixed in this fork at `nestfix-1.9.14-4`, which took a camera from 300 stall-kills in 18 hours to zero; since `nestfix-1.11.0-1` the fork also has upstream's fix. [PR #2375](https://github.com/AlexxIT/go2rtc/pull/2375) by [@misecichin](https://github.com/misecichin) diagnosed and fixed the same root cause upstream on 2026-07-22, nine days before this fork's fix; it was closed on 2026-11-26 in favour of [PR #2480](https://github.com/AlexxIT/go2rtc/pull/2480) by [@rkj](https://github.com/rkj), the later refinement that also adopts the transmitted codec
- [go2rtc #2387](https://github.com/AlexxIT/go2rtc/issues/2387) — `Producer.reconnect()` silently drops receivers it cannot re-match (two bare `continue`s, no log at any level), and the following `conn.Stop()` then severs their consumers permanently. Directly observable: a consumer whose sender reports a `parent` receiver id the producer no longer has — **closed 2026-12-09 as a duplicate**: the maintainer counts the duplicate-receiver part as fixed by #2480, and tracks the silently dropped receivers in [#2692](https://github.com/AlexxIT/go2rtc/issues/2692) (open), with a proposed fix in [PR #2769](https://github.com/AlexxIT/go2rtc/pull/2769) (open)
- [go2rtc #2388](https://github.com/AlexxIT/go2rtc/issues/2388) — the RTSP consumer's `bytes_send` is incremented inside the `err != nil` branch, so it counts **failed** writes; a perfectly healthy consumer reports zero. The same inverted pattern is in three backchannel consumers — **closed 2026-11-28, fixed** by [7bbf03f](https://github.com/AlexxIT/go2rtc/commit/7bbf03fb2) (the RTSP consumer; its commit message credits #2605 by `@dajiaohuang`, a pull request and account no longer on GitHub) and [5dc53dc](https://github.com/AlexxIT/go2rtc/commit/5dc53dca8) (the three backchannel consumers), both released in v1.10.0, so `nestfix-1.11.0-1` has the fix; `go2rtc-wedge-detector.py` never reads `bytes_send`, so it works the same on older builds

**Bugs other people found in this fork (credit to them):**

- [@donparlor](https://github.com/donparlor), on [go2rtc #2351](https://github.com/AlexxIT/go2rtc/pull/2351) — audited the Nest stall watchdog read-only against their own tree and found that `stallDone` is created with `defer close(stallDone)` inside the `OnTrack` callback, which is the same scope as the read loop. A fatal `remote.Read()` or `rtp.Packet.Unmarshal()` therefore returns, runs the defer, and tears down the watchdog at exactly the moment it is needed. Their framing was Opus holding the PeerConnection open; the gap turned out to be wider, since Google's consent checks keep ICE up on their own, but the defer was the find. They also supplied the only live capture of the failure — H264 frozen for ten minutes beside advancing Opus, with no reconnect — and, in parallel with the clock-step diagnosis here, called for monotonic elapsed-time tracking in place of `UnixNano()` reconstruction. Fixed here in `nestfix-1.9.14-12` through `-15`. `-16` additionally takes two things from them: the `core.Waiter` result-publication race they found while race-testing their own patch, reproduced here under `-race`, and their decision to count and discard a malformed RTP packet rather than close the transport over one bad byte. `-18` and `-19` accidentally dropped the discard (the `-18` edit was made on a stale copy of `conn.go`); `-20` restores it, with a test that fails if it goes missing again.

**Contributed to this fork directly:**

- [ajplotkin/go2rtc PR #1](https://github.com/ajplotkin/go2rtc/pull/1) by [@speedycars](https://github.com/speedycars) — reorders delayed Nest H.264 RTP packets before depayloading, the RTP reorder buffer in `pkg/webrtc/nest_reorder.go`

**Upstream go2rtc work this fork builds on (credit to the authors):**

- [go2rtc PR #2368](https://github.com/AlexxIT/go2rtc/pull/2368) — the Nest keyframe-request + `sprop-parameter-sets`-in-SDP patches from this fork, submitted upstream. The RTSP-SDP gap was raised first by [@benholtz](https://github.com/benholtz) on #2351 two days earlier; the in-band STAP-A capture used here is this fork's, since the parameter sets are not in fact repeated in Google's SDP. **Closed unmerged 2026-11-22**: the maintainer declined to change the WebRTC code shared by every source for one manufacturer's cameras, so the fork keeps carrying it
- [go2rtc PR #2378](https://github.com/AlexxIT/go2rtc/pull/2378) — `rtcConn` never closed the PeerConnection on a failed dial, leaking it plus its ICE agent's mDNS `:5353` sockets on every retry. A powered-off camera accumulated 142 leaked sockets on one host, which starved mDNS and left HomeKit accessories at "No Response". From this fork, **merged 2026-11-28** ([5c9ee07](https://github.com/AlexxIT/go2rtc/commit/5c9ee07ad)), released in v1.10.0
- [go2rtc PR #2380](https://github.com/AlexxIT/go2rtc/pull/2380) — `RTPDepay` began depayloading at whatever packet arrived first, so attaching mid-fragmented-NAL produced a synthesized, head-truncated "keyframe" that passes `IsKeyframe` but cannot decode. `/api/frame.jpeg` builds a fresh depayloader per request and hit it constantly. From this fork, submitted upstream and closed 2026-11-28 in favour of master's [1bf163e](https://github.com/AlexxIT/go2rtc/commit/1bf163e13) (see #2609), which skips FU-A fragments until a start fragment arrives and so covers the same case. 1bf163e is in v1.10.0, and since `nestfix-1.11.0-1` the fork uses it in place of its own fix; the fork's FU-A tests pass against it and stay as `pkg/h264/rtp_fua_test.go`
- [go2rtc PR #2351](https://github.com/AlexxIT/go2rtc/pull/2351) by [@tillo](https://github.com/tillo) — loops the Nest stream-extension timer and stops sharing session state between cameras (adopted here; the fork adds transient-error retry on top). Since `nestfix-1.9.14-22` the fork also takes its later [5fa15e7](https://github.com/AlexxIT/go2rtc/commit/5fa15e74aa5660d794af837fe1d417428ecf7494), a 30 s minimum between extensions, prompted by [@aglose](https://github.com/aglose), in place of this fork's own clamp, which missed the case where Google omits `expiresAt`
- [go2rtc PR #2194](https://github.com/AlexxIT/go2rtc/pull/2194) by [@MechanicalCoderX](https://github.com/MechanicalCoderX) — Nest expiry/token/timeout/leak fixes (the ~83-minute HTTP timeout fix is adopted here)
- [go2rtc PR #2327](https://github.com/AlexxIT/go2rtc/pull/2327) by [@zephleggett](https://github.com/zephleggett) — reap the keyframe consumer on client disconnect (defense-in-depth for the snapshot warmer). Closed 2026-11-28: master took its `WriteBuffer` race fix ([7109ed4](https://github.com/AlexxIT/go2rtc/commit/7109ed46a)) and fixed keyframe-consumer cleanup separately in [253c178](https://github.com/AlexxIT/go2rtc/commit/253c1784e) (issue #2624). Both are in v1.10.0, and since `nestfix-1.11.0-1` the fork uses them in place of its own copy. One difference: upstream gives up after 15 s with no keyframe and returns a 500 (override with `?timeout=`), where the fork's copy waited until the client left. The snapshot warmer here stops waiting at 8 s, so it never reaches that limit
- [go2rtc PR #2193](https://github.com/AlexxIT/go2rtc/pull/2193) by [@MechanicalCoderX](https://github.com/MechanicalCoderX) — H264/homekit bounds guards against malformed device data. The H264 half (`GetFmtpLine`) is in v1.10.0 as [b553731](https://github.com/AlexxIT/go2rtc/commit/b5537311); the `pkg/homekit/helpers.go` half is still carried here

## License

go2rtc is [MIT licensed](https://github.com/AlexxIT/go2rtc/blob/master/LICENSE). This fork carries a small set of Nest-focused patches: a Google STUN server and no inner SDM retry loop in `pkg/nest/client.go`; keyframe-request, `sprop-parameter-sets`, a dial gate that waits for the Nest video track, and a stall watchdog in `pkg/webrtc/conn.go` (which also closes the transport when a Nest video track's `remote.Read` fails, since the watchdog's own `defer` would otherwise die with it, discards a malformed RTP packet rather than closing over a single bad byte, and measures its ages on the monotonic clock so an NTP step cannot read as a media gap); and stream-extension resilience and token replacement on a 401 in `pkg/nest/api.go`. It also incorporates the community PRs credited above. Only the `pkg/webrtc/conn.go` additions are gated to the Nest source (`FormatName == "nest/webrtc"`), apart from three that reach every WebRTC connection: an atomic received-bytes counter, `MarshalJSON` reading the receivers under `receiverMu`, and `Close` releasing the dial gate. The rest are **not** Nest-specific and affect any source that exercises them: `internal/streams/preload.go` (a preload whose source is down retries in the background, and deleting it cancels the retry), `internal/streams/producer.go` (a debug line when a producer ends without an error), `internal/mjpeg/mjpeg.go` and `internal/mp4/mp4.go` (a warning when no keyframe arrives before the timeout, and in mjpeg an error line when the transcode fails), `internal/ffmpeg/jpeg.go` (stderr surfacing), `pkg/homekit/helpers.go` (clamps an out-of-range H.264 profile or level index), `pkg/webrtc/client.go` (sets the answer's medias before `SetRemoteDescription`, so an early `OnTrack` is not dropped — every WebRTC client source) and `pkg/webrtc/producer.go` (snapshots the receiver list under upstream's lock on `Stop` — every WebRTC connection). The RTP reorder buffer in the new `pkg/webrtc/nest_reorder.go` runs only on Nest video tracks, gated in `conn.go`. That is the full set of sources the patch touches, 12 of them, plus 12 test files and `go.mod`, which lists testify again because v1.11.0 dropped it and the fork's tests use it. The H264 depacketiser, `GetFmtpLine` and `WriteBuffer` fixes this fork used to carry are upstream in v1.10.0, and the `Waiter.Done` result-publication race (found by [@donparlor](https://github.com/donparlor)) is fixed upstream in v1.11.0. The changes above are bug fixes rather than Nest behaviour changes, but if you run other sources through this fork, know that they are in the path.
