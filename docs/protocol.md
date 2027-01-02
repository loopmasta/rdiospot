# rdiospot protocol v1 (subprotocol svxhotspot.v1)

This is the control interface of rdiospot, the simplex SvxLink hotspot firmware for the rdio board. The hotspot's own web page uses it, and so can any other program. It does not depend on a browser.

WebSocket, JSON text messages, one `state` object, stable error codes. It is a separate protocol and is not compatible with the rdio app.

## 1. Transport

| Item | Value |
|---|---|
| WebSocket | `ws://<host>/ws` on port 80 (the same server as the page and the update), text frames only, UTF-8 JSON, at most 1024 bytes per message |
| Subprotocol | `svxhotspot.v1` (the client asks for it with `Sec-WebSocket-Protocol`, the hotspot echoes it) |
| Other subprotocols | the connection is closed right after the handshake, so a wrong client fails at once |
| Browser pages (`Origin`) | a page of another website is refused in the same way: the `Origin` must be `http://` with the hotspot's IP address or its host name (alone or with `.local`, `.fritz.box`, `.lan`, `.home.arpa`). A client without an `Origin` (app, script) is accepted. |
| Nesting | a message nested deeper than 8 levels is refused (`bad_request`); the commands need up to 3 |
| Bonjour | service `_svxhotspot._tcp` on port 80, instance name `rdiospot`, host name `rdiospot-<callsign>.local` (lower case; `rdiospot.local` while no callsign is set), TXT record `proto=1`, `fw`, `name` |
| Web page | `GET /` on port 80 serves the page, gzip-compressed only (`Content-Encoding: gzip`; a client without `gzip` in `Accept-Encoding` gets 406). `GET /icon.png` is its tab and home screen icon (cached for a week). The page is one client of this WebSocket and has no special rights. |
| Limits | **one WebSocket client** and 3 open sockets (the client, a page load, an update). **The newest client takes over:** the one before it gets `{"t":"event","e":"replaced"}` and is closed (a client should not reconnect by itself after that, or two clients take the place from each other in turn). The reflector link and the relay keep running while a client is connected. A new connection is closed before the handshake when the free heap is under 20 KB at that moment (during a relay, for example); the client tries again. Only a firmware update holds the link down (`link.state` `paused`, a running transmission stops with `tx_stopped` `update`); the hotspot restarts after it, and after a failed update the link comes back (not within 16 s of the drop: the server still holds the old session). |
| Login | none (decided). The access point and the Wi-Fi network are the protection. |
| Binary frames | none in v1 (no audio goes to the client) |

Message rules:

1. Every message has a type `t` (string, required).
2. A command may carry an integer `id`. The hotspot repeats it in `ack` or `err`. A command without `id` gets no `ack`, but still gets an `err` if it fails.
3. Unknown message types and unknown fields are ignored by both sides. This makes later extensions safe.
4. Units are in the field names: `_hz`, `_ms`, `_s`. Frequencies are integer Hz (145.300 MHz = `145300000`).
5. Booleans are JSON booleans.
6. **Secrets are write-only.** The Wi-Fi password, the AP password and the reflector key are never sent to a client. The state only says whether they are set.

Replies:

    {"t":"ack","id":7}
    {"t":"err","id":7,"code":"busy_tx","msg":"Stop transmitting first"}

`code` is stable and for programs. `msg` is English text for people and may change.

## 2. Connection start

There is no login. Right after the handshake the hotspot sends `hello` and then the full `state`, to that client only.

### hello

    {"t":"hello","proto":1,"fw":"0.2.27"}

| Field | Meaning |
|---|---|
| `proto` | protocol version |
| `fw` | firmware version |

Everything else a client needs is in the state.

## 3. State

One object holds everything a client displays. After `hello` the hotspot sends it in full. Later it sends only the changed fields (JSON merge patch: objects are merged, other values replaced).

    {"t":"state",
     "link":{"state":"online","tg":26599,"active_tg":26599,"monitor":[91,262],"monitor_jump":true,"retry_in_s":0,"error":null},
     "talker":{"tg":26599,"call":"DL1ABC","self":false},
     "radio":{"band":"vhf","freq_hz":145300000,"ctcss_rx":0,"ctcss_tx":0,"sq":1,"bw_khz":25,"power":"low","rx_gain_db":0,"tx_gain_db":0,"eq":{"on":false,"bands":[{"hz":420,"db":-9,"q":1.2},{"hz":3000,"db":3,"q":1.5},{"hz":1500,"db":0,"q":1}]},"tx_limit_s":300,
              "tune_pending":false,
              "rx":{"open":false},"tx":{"on":false}},
     "reflector":{"call":"DB0XYZ","key_set":true},
     "station":{"sysop":"Max","locator":"JO62RM","location":"Berlin","website":"https://example.org/"},
     "net":{"mode":"sta","ssid":"HomeNet","password_set":true,"ip":"192.168.1.40","host":"rdiospot-db0xyz.local","rssi_dbm":-58}}

| Path | Writable | Meaning |
|---|---|---|
| `link.state` | no | connection to the reflector, see below |
| `link.tg` | yes (`set`) | the home talkgroup: selected whenever no monitored TG is active. 0 = none (the hotspot is online but silent). Applied at once with SelectTG and stored. The default is 9990 (the parrot). |
| `link.active_tg` | no | the TG selected at the server now: `link.tg`, or a monitored TG the hotspot switched to (section 7). 0 while not online. Received RF goes to this TG. |
| `link.monitor` | yes (`set`) | monitored TGs: up to 10 (8 before 0.2.21), each 1 to 99999999, stored sorted and without duplicates. Sent to the server (MsgTgMonitor) after every login and on every change; the server then reports talkers on them. An empty list ends the monitoring. Stored. |
| `link.monitor_jump` | yes (`set`) | `true`: switch to a monitored TG when somebody starts to talk there and the selected TG is quiet (section 7). `false` (the default): stay on `link.tg`. Stored. |
| `link.retry_in_s` | no | seconds until the next login attempt while `state` is `retry` |
| `link.error` | no | last error code or `null` |
| `talker` | no | who talks now on the selected TG, from TalkerStart and TalkerStop. `null` when nobody. `self` is true if it is this hotspot. The reflector never says who talks at login, so this can be empty while audio is already running. |
| `radio.band` | yes (`config band`, only during the setup) | the band of the SA818S / DRA818 module: `"vhf"` (2 m, 134 to 174 MHz, the default) or `"uhf"` (70 cm, 400 to 480 MHz). The module cannot report it. |
| `radio.freq_hz` | yes (`set`) | the one simplex frequency, used for receiving and transmitting, inside the band. Default 145300000 (145.300 MHz) on VHF, 433400000 (433.400 MHz) on UHF |
| `radio.ctcss_rx`, `ctcss_tx` | yes | 0 = off, 1 to 38 = 67.0 to 250.3 Hz (DRA818 table) |
| `radio.tune_pending` | no | a retune is waiting for the end of a transmission or of received RF |
| `radio.sq`, `bw_khz` | yes | squelch 0 to 8, bandwidth 12.5 or 25 |
| `radio.power` | yes (`set`) | transmit power: `"low"` (0.5 W, the default) or `"high"` (1 W), the module's H/L pin. Applies at once, also while transmitting, stored. Does not retune. |
| `radio.rx_gain_db` | yes (`set`) | level of the audio sent to the server, in dB relative to the reference level (0 dB), integer -12 to +12. This is what the FM-Funknetz parrot page measures. Applies at once, stored. |
| `radio.tx_gain_db` | yes (`set`) | level of the audio sent to the user's FM radio (handheld, mobile or base station), same range. The deviation ceiling (the limiter) does not move, so a higher gain lifts quiet speech and compresses loud peaks, and cannot over-deviate. Allowed while transmitting, stored. |
| `radio.eq` | yes (`set`) | equalizer on the audio from the server before it is transmitted, to fit it to the speaker of the user's radio: 3 peaking filters one after the other. `on` (off by default) and `bands`, always all 3: `hz` 200 to 3500, `db` -12 to 6 (0 = no effect), `q` 0.3 to 4. Either of the two can be sent alone. Rounded to 1 Hz, 0.1 dB and 0.01. The default values fit the internal speaker of an ICOM IC-705. Applies from the next audio frame, also while transmitting, stored. Does not retune. Since 0.2.24; replaces `radio.boom_filter`, which is ignored now. |
| `radio.tx_limit_s` | yes (`set`) | the longest talk in seconds, in both directions (reflector to RF and RF to reflector), 60 to 600, default 300. The rest of a longer talk is not relayed (section 7). Applies at once, also to a running transmission, stored. Does not retune. |
| `radio.rx.open` | no | the module's squelch line: a signal is received (the user's radio is transmitting) |
| `radio.tx.on` | no | the hotspot transmits towards the user's radio |
| `reflector.call` | yes (`config`) | the callsign the hotspot logs in with. The server (`reflector-network.de`, port 5308, FM-Funknetz) is fixed. |
| `reflector.key_set` | no | a key is stored. The key itself is never sent. |
| `net` | no | Wi-Fi: `mode` `ap` or `sta`, `ssid`, `password_set` (a password is saved for the joined network), `ip`, `host` (the Bonjour name: `rdiospot-<callsign>.local`, `rdiospot.local` while no callsign is set), `rssi_dbm` |

### link.state

| Value | Meaning |
|---|---|
| `no_config` | callsign, key or host is missing |
| `waiting_wifi` | no network yet (access point mode or join failed) |
| `connecting` | TCP to the server is being opened |
| `login` | login, ServerInfo and NodeInfo in progress |
| `online` | logged in and the UDP audio path works |
| `retry` | a try failed, the next one is in `retry_in_s` |
| `paused` | a firmware update is being written: the link is held down until the restart (or until the update failed) |
| `denied` | the server answered `Access denied` repeatedly (wrong key, unknown callsign, or the callsign is already connected elsewhere) |

The reflector login follows the SvxReflector protocol 2. Retry rules the hotspot follows:

- After a dropped connection the old session lives on at the server for up to 15 s, and a reconnect then gets `Access denied`. The first denial is therefore treated as a normal retry, not as a wrong key.
- Retries back off (15 s, 30 s, 60 s, then every 5 min), because repeated failed logins can lock the callsign out for about 4 minutes.
- NodeInfo is sent as soon as ServerInfo arrives (the server drops a node without it after about 20 s). It is built from an allow-list: `sw` `SvxLink`, `swVer` `1.8.0`, `nodeClass` `simplex`, `Type` `2`, and the frequency. The optional station info (section 4, `config`) is added. The key is never part of it, because FM-Funknetz publishes NodeInfo publicly.

## 4. Commands (client to hotspot)

### set

Changes writable state without a restart. Any subset of fields, applied together.

    {"t":"set","id":1,"link":{"tg":26599}}
    {"t":"set","id":5,"link":{"monitor":[262,91],"monitor_jump":true}}
    {"t":"set","id":2,"radio":{"freq_hz":145300000,"ctcss_rx":0,"ctcss_tx":0,"sq":4,"bw_khz":25}}
    {"t":"set","id":3,"radio":{"rx_gain_db":2,"tx_gain_db":-1}}
    {"t":"set","id":4,"radio":{"power":"high"}}
    {"t":"set","id":6,"radio":{"eq":{"on":true}}}

- A change of `link.tg` sends SelectTG to the server and is stored (flash write is debounced). `ack` follows when it is sent. If the hotspot is not online, the TG is stored and used at the next login.
- A change of `radio` frequency, CTCSS, squelch or bandwidth retunes the module. While the hotspot is transmitting, the change is stored, `ack` follows at once, `radio.tune_pending` is `true`, and the transmission ends at once (`tx_stopped` `retune`): the module is retuned and the rest of the talk, if the server still sends it, is transmitted on the new tuning. While the hotspot receives RF, `ack` also follows at once and the retune waits until nothing is received, but not longer than 30 s, and not at all while the squelch is 0 (always open). If the module then refuses it, the previous tuning comes back and the event `{"t":"event","e":"tune_failed"}` is sent. Gains apply at once, also while transmitting. A change of `rx_gain_db`, `tx_gain_db`, `eq`, `tx_limit_s` or `power` does not retune. When nothing is transmitted or received, `ack` follows once the module has taken the tuning and read it back. If the module refuses it, the last accepted tuning is set again and stays stored.
- The module's three audio filters (pre/de-emphasis, low-pass, high-pass) are always on: the voice setting. There is no setting for them.
- Errors: `bad_value`, `out_of_band` (frequency outside the band: 134 to 174 MHz on VHF, 400 to 480 MHz on UHF), `tune_rejected`, `tune_failed`.

### config

Settings that are stored. The server settings apply without a restart (the hotspot logs out and in again). Joining or forgetting a Wi-Fi network restarts the hotspot: `ack`, then `{"t":"event","e":"restarting"}`, then the restart after 500 ms.

    {"t":"config","id":3,"reflector":{"call":"DB0XYZ","key":"secret"}}
    {"t":"config","id":8,"station":{"sysop":"Max","locator":"JO62RM","location":"Berlin","website":"https://example.org/"}}
    {"t":"config","id":6,"join":{"ssid":"HomeNet","password":"..."}}
    {"t":"config","id":7,"forget_network":true}
    {"t":"config","id":9,"band":"uhf"}

| Field | Rule |
|---|---|
| `reflector.call` | 3 to 16 characters, A-Z, 0-9, `-`. Stored in upper case. Either field may be sent alone. |
| `reflector.key` | non-empty, up to 64 bytes UTF-8. Write-only. Stored encrypted. |
| `station.sysop` | optional operator name, up to 48 characters, no control characters, `"` or `\`. Sent as `sysop`. |
| `station.locator` | optional Maidenhead locator of 4, 6 or 8 characters (`JO62`, `JO62RM`, `JO62RM45`), stored in upper case. Sent as `qth[0].pos.loc`. |
| `station.location` | optional place name, same rules as `sysop`. Sent as `nodeLocation`. |
| `station.website` | optional link, `http://` or `https://` with a host, up to 100 characters, no spaces. Sent as `Website`. |
| `join.ssid`, `join.password` | SSID 1 to 32 characters. Password 8 to 63 characters, empty = open network, except for the network that is saved already: an empty password keeps its saved password. |
| `forget_network` | forget the saved network and go back to access point mode |
| `band` | `"vhf"` or `"uhf"`, the band of the SA818S / DRA818 module. Accepted **only during the setup**: access point mode and no saved network; otherwise `band_locked`. It can be changed until a network is saved; `forget_network` or the BOOT button bring the setup back, the band stays. If the frequency is outside the new band it moves to the band's default (145.300 or 433.400 MHz, CTCSS off) and the module is retuned; if the module does not take it, `tune_failed` and nothing is stored. Stored at once, no restart. |

The four `station` fields are all optional and any subset may be sent: an empty string removes the field from the NodeInfo. They are public (FM-Funknetz republishes the NodeInfo on its open MQTT feed), take effect with a new login (the hotspot logs out and in again) and are kept on a BOOT reset. The key names are those the FM-Funknetz dashboard uses. The hotspot always sends `nodeClass:"hotspot"` and `Type:"3"` (dashboard type: hotspot).

Errors: `station_invalid`, `password_invalid` (the Wi-Fi password of `join`), `ssid_invalid`, `call_invalid`, `key_invalid`, `band_locked`, `tune_failed` (band), `bad_value` (band). A `config` that restarts the hotspot (join, forget network) is also taken while it transmits: the transmission ends first (`tx_stopped` `restart`). A `config` with settings that need a restart together with `reflector` is rejected (`bad_request`), so one message does one kind of change.

The join of a new network is tried first: if it fails, the hotspot goes back to access point mode and reports it in the `join` event.

### ping

`{"t":"ping","id":9}` is answered with `ack`.

### identify

`{"t":"identify","id":10}` lights the board's blue LED (GPIO2 of the ESP32 DevKit) for 500 ms and is answered with `ack`, so a board can be found among several. A new request starts the time again. The LED is also on while the hotspot transmits; identify then turns it off for the 500 ms.

## 5. Device name

- The device name is `rdiospot`, fixed: the access point's SSID and the Bonjour instance name of `_svxhotspot._tcp`. Two units in access point mode at the same place share the SSID: set them up one at a time.
- The mDNS host name is `rdiospot.local` until a callsign is set, then `rdiospot-<callsign>.local` (lower case, a DNS label of letters, digits and `-`). It follows a change of `reflector.call` at once, without a restart.
- Each hotspot logs in with its own callsign, because the reflector allows only one session per callsign.
- The access point password is `12345678` and cannot be changed. It is also the key of the over-the-air update.

## 6. Events (hotspot to client)

Events report things that happened, as opposed to state that is. They go to all clients unless noted.

| Message | Meaning |
|---|---|
| `{"t":"event","e":"restarting"}` | the hotspot restarts now |
| `{"t":"event","e":"replaced"}` | another client connected and took over; this connection is closed next. Do not reconnect by yourself. |
| `{"t":"event","e":"join","result":"ok","ssid":"HomeNet","ip":"192.168.1.40"}` | once after connect, to that client: result of the last boot's join. `result`: `ok`, `fail`, `away` (also with `reason`), `trial` |
| `{"t":"event","e":"tx_stopped","reason":"time_limit"}` | the hotspot dropped its transmitter. `reason`: `time_limit`, `no_audio`, `module_error`, `flush`, `update` (a firmware update holds the link), `retune` (a new tuning from a client, see section 4), `restart` (a `config` that restarts the hotspot) |
| `{"t":"event","e":"rx_stopped","reason":"time_limit"}` | received RF ran into the time limit: it is no longer sent to the reflector until the squelch has closed (since 0.2.21) |
| `{"t":"event","e":"link_error","code":"access_denied","msg":"Access denied"}` | the server refused or closed the session. The code is also in `link.error`. |

## 7. Behaviour: simplex rules

The module cannot receive while it transmits, and the user's radio cannot either. The hotspot therefore works as an arbiter. These rules are part of the protocol because the state fields depend on them.

- **RF to reflector.** While the squelch line is open (`radio.rx.open`) and the link is `online` with a TG selected, the hotspot sends Opus frames (20 ms, 8 kHz mono) as UDP audio. When the squelch closes (after a short tail time), it sends FlushSamples. If another station is already the talker on the TG, the server drops the audio silently. The hotspot sees this through TalkerStart of another callsign, does not claim to transmit, and reports it in `talker`.
- **Reflector to RF.** When audio arrives for the selected TG and the squelch line is closed, the hotspot keys the module and plays the audio. It releases the transmitter on FlushSamples (after the last audio frame), on TalkerStop when no FlushSamples and no audio follow for 0.3 s, or after 3 s without audio (the server's own talker timeout).
- **Collision.** If the squelch is open when reflector audio arrives, the received RF has priority: the incoming reflector audio is dropped, not buffered. If the user's radio starts to transmit while the hotspot transmits, the hotspot finishes the current transmission first (the module cannot receive meanwhile).
- **Time limit.** The hotspot drops its transmitter when one talk has been on air for `radio.tx_limit_s` (`tx_stopped` `time_limit`). The rest of that talk is dropped: the hotspot transmits again after the end of the talk (FlushSamples, TalkerStop or 3 s without audio) or when another TG is selected. A short roger beep (1000 Hz, then 1600 Hz, 80 ms each) ends the transmission. Received RF has the same limit: the hotspot sends FlushSamples (`rx_stopped` `time_limit`) and no more audio until the squelch has closed, then transmits the beep.
- **No audio, no carrier.** The transmitter is never keyed without audio data.
- **Own talker.** A TalkerStart naming this hotspot's own callsign sets `talker.self` true.
- **Monitored TGs.** The server sends audio only for the selected TG, so the hotspot switches itself. A TG is *quiet* when nobody talks on it, nothing is received or transmitted, and the last activity (talker, audio, squelch, transmitter) is at least 30 s ago; the home TG counts as quiet right after the login. With `link.monitor_jump` on, a TalkerStart on a monitored TG while the selected TG is quiet selects that TG at once (the start of that talk is lost: the server sends audio only from the switch on). The hotspot stays there while there is activity, so keying the user's radio answers on that TG, and goes back to `link.tg` after 30 s of quiet; activity on the home TG does not end it early. Whichever monitored TG starts first wins, there is no priority. Setting `link.tg` selects it at once, also over a monitored TG. Turning switching off does not cut a monitored TG short: it still goes back after the quiet time.

The exact tail times and jitter buffer size are tuned on the bench.

## 8. Over-the-air update

HTTP on port 80, independent of the protocol version:

1. `GET /update/nonce` returns a fresh nonce (32 hex characters, single use, valid for 30 s).
2. `POST /update` with the image (`rdiospot.bin`) as the body and two headers: `X-Sha256` = SHA-256 of the image, `X-Auth` = HMAC-SHA256 with the access point password as the key over the nonce (16 bytes) followed by the SHA-256 (32 bytes), both hex.

Answers: 200 and a restart, 403 (wrong authentication), 409 (an update is running). A running transmission does not refuse an update: it ends (`tx_stopped` `update`) and the flash is written once the transmitter is off, 429 (wait a second after a failure), 400 (bad size). The new image runs in the second slot and is confirmed after 15 s when it has joined the saved network; if it has not within 60 s, the previous version comes back (rollback). Without a saved network, or when the update came in through the access point, the access point is enough.

## 9. Safety rules

- The hotspot only transmits audio that came from the reflector for the selected TG, and the beep of the time limit.
- The transmitter is dropped after `radio.tx_limit_s` (at most 10 minutes), after 3 s without audio, and on any module error.
- `freq_hz` outside the module's range is refused (`out_of_band`).
- A tuning the module rejects leaves the previous one in place, and the hotspot does not transmit until a tuning was accepted.
- Holding BOOT for 5 s forgets the saved network and brings the setup back. The reflector settings (callsign, key, TG), the station info and the band are kept.

## 10. Extension rules

- New fields, message types and error codes can be added at any time. Everything unknown is ignored.
- Experimental fields start with `x_` and are not promised to stay.
- `proto` goes up only when an existing message changes meaning or a field is removed.

## 11. Error codes

| Code | Meaning |
|---|---|
| `bad_request` | malformed message, wrong types, or a combination that is not allowed |
| `bad_value` | a value is out of range |
| `out_of_band` | frequency outside the module's band |
| `band_locked` | `config band` outside the setup (the hotspot has joined a network, or one is saved) |
| `tune_rejected`, `tune_failed` | the module did not take the tuning |
| `password_invalid`, `ssid_invalid` | the Wi-Fi password or SSID of `join` breaks its rule |
| `call_invalid`, `key_invalid` | server setting rule violated |
| `station_invalid` | a station info field breaks its rule (the whole message is refused) |
| `access_denied` | the server answered `Access denied` |
| `server_unreachable` | no TCP connection to the server |
| `connection_lost` | an established session ended: the server closed it, was silent for 15 s, or the link stalled while sending (the `msg` says which) |
| `udp_unavailable` | login worked but the UDP audio path did not |
| `no_node_info` | the server dropped the node for missing NodeInfo |
| `protocol_error` | the server sent something the hotspot does not understand |
