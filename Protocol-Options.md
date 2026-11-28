# Protocol-specific options

[Home](Home) · [Protocol families](Protocol-Families) · [Security](Security)

Most GameQ identifiers need only a `type` and `host`. Per-server options are exceptions for custom query ports, optional subqueries, credentials, or an external service used by a particular protocol.

```php
$gameQ->addServer([
    'type' => 'css',
    'host' => '192.0.2.10:27015',
    'options' => [
        'query_port' => 27016,
    ],
]);
```

Unknown options are retained for third-party protocol extensions but otherwise ignored.

## Common option

| Option | Type | Meaning |
|---|---|---|
| `query_port` | `int` or decimal string | Override the query port calculated from the client port. Must be between 1 and 65535. |

The option applies at the `Server` level to network-addressed protocols. Use it whenever an administrator changed the query port from the game-specific default. Virtual directory targets, currently `chupathingy`, reject a supplied `host` or `query_port` because neither represents their target.

## Established native protocol families

Most long-standing UDP and TCP protocols have no additional public options:

| Family | Example identifiers | Normal configuration |
|---|---|---|
| Source and GoldSource | `css`, `tf2`, `cs16`, `arkse`, `dimraeth` | `host`; optionally `query_port`, `query_players`, and `query_rules` |
| GameSpy | `bf1942`, `bf2`, `crysis`, `minecraft` | `host`; optionally `query_port` |
| Quake | `quake2`, `quake3`, `cod4`, `urbanterror` | `host`; optionally `query_port` |
| Unreal 2 | `ut2004`, `unreal2` | `host`; optionally `query_port` |
| Doom 3 | `doom3`, `quake4` | `host`; optionally `query_port` |
| Frostbite/Battlefield | `bfbc2`, `bf3`, `bf4`, `bfh` | `host`; optionally `query_port` |
| RakNet | `minecraftbe`, `minecraftpe` | `host`; optionally `query_port` |
| Voice servers | `teamspeak2`, `teamspeak3`, `ventrilo` | `host`; TeamSpeak also requires `query_port` |

Named protocols inherit their family's behavior and can override port offsets or normalization. Use the named game identifier when one exists; use a generic family identifier only for another compatible server implementation.

## Additional official dedicated-server integrations

| Identifier | Configure in `host` | Query default | Notes |
|---|---|---|---|
| `nuclearoption` | Gameplay address, normally UDP `7777` | Gameplay + 1 (`7778`) | Ports are independently configurable. Supply `query_port` whenever it differs from +1. Hidden servers may not answer. |
| `limpmode` | Reachable A2S socket, normally UDP `27016` | Same as `host` | This is not a gameplay/relay endpoint. Remote access requires an explicitly reachable query socket. |
| `heroslegacy` | Gameplay address, normally UDP `7777` | Fixed UDP `27016` | Independent ports; set `query_port` if changed. `query_rules` defaults to `false` because the tested server did not answer RULES. |
| `ruinstofortress` | Gameplay address, normally UDP `7777` | Fixed UDP `27015` | No unverified custom offset. Specify another actual query socket through `query_port`; the tested build did not expose its advertised custom sockets. |

All four reuse Source's `query_players` / `query_rules` switches and require no query authentication. Their advertised password flags describe server output, not verified join-password enforcement. No direct-join URI has been verified for these integrations.

`dieneuekrone` is a separate HTTPS-directory query. Set the master's gameplay address/port (normally UDP `7777`) in `host`, not the private report port `7778`. The `query_port` option is not used for matching or fetching this directory. The service URL is fixed and cannot be replaced by a URL in options or a returned record.

| Die Neue Krone option | Type / default | Meaning |
|---|---|---|
| `server_id` | Optional lowercase hexadecimal string, 16–64 characters | Pin the public master ID in addition to address/port matching. Never a registration secret. |
| `directory_address` | Optional hostname or IP string | Match the exact advertised hostname spelling when it differs from the resolved `host`. Does not trigger DNS lookups of directory-supplied names. |
| `directory_cache_ttl` | Integer seconds, default `30`; `0` disables caching | Reuse the fixed directory response through the configured HTTP client. Cached stale heartbeats still cannot mark a server online. |
| `http_timeout` | Positive integer seconds, default `5` | Timeout for the HTTPS directory request. |

Only schema 1, at most 500 masters and 32 rooms per master are accepted. Master IDs and room IDs must be unique. Expired/ambiguous/malformed records stay offline. The existing transport verifies TLS, refuses redirects and bounds the decoded response to 16 MiB. No web-admin password, heartbeat key, client ticket or server-registration secret is required or returned. See [Supported Servers](Supported-Servers) for the captured data and experimental limitations.

## Source-family optional queries

Source-family servers can skip the optional A2S player and rules requests:

```php
'options' => [
    'query_players' => false,
    'query_rules' => false,
],
```

| Option | Default | Meaning |
|---|---:|---|
| `query_players` | `true` | Request A2S player information when available. |
| `query_rules` | `true` | Request A2S rules when available. |

The initial A2S information query still runs. Disable optional requests when an application needs only basic status or when a server blocks player/rules queries.

Delverium/Lodestone inherits these optional queries. Both `password` and normalized `gq_password` retain the advertised bit; GameQ does not verify authentication. Lodestone 0.2.6 reported zero even with a join password configured. Its fixed map label must not be mistaken for the world name.

Subnautica 2/BeaconServer also inherits the Source player/rules switches. Configure the gameplay port (default `27015`); the derived query port is `27017` (+2), unless `query_port` is explicitly set. Querying needs no RCON, HTTP-admin or join password. `gq_password` is the responder's advertised flag, not a test of authentication. Map `Awake` is a fixed label and scores are zero. The game plugin must be running: after its heartbeat expires, the query supervisor stops replying even if the supervisor itself remains alive.

## Chupathingy: invite-keyed public directory

```php
$gameQ->addServer([
    'type' => 'chupathingy',
    // Deliberately no host and no query port.
    'options' => [
        'server_invite' => $invite, // exactly 64 hexadecimal characters
        'http_timeout' => 5,
        'directory_cache_ttl' => 5,
    ],
]);
```

| Option | Default | Meaning |
|---|---:|---|
| `server_invite` | required | Exactly 64 hexadecimal characters; a `halo://join/<token>` URI is also accepted and normalized to the lowercase token. Legacy 44-character invites are not supported. |
| `http_timeout` | `5` | HTTP request timeout in seconds, clamped to 1–30. |
| `directory_cache_ttl` | `5` | Client-scoped directory-cache lifetime in seconds, clamped to 0–60; zero disables reuse. |

The HTTPS endpoint is fixed in code. Arbitrary directory URLs are not accepted.
TLS verification stays enabled, redirects are refused, and responses are bounded
to 32 KiB, 64 records and 22 tab-separated fields per record. Invalid/duplicate
target matches fail closed. `directory_response` exists only for trusted offline
fixture injection; do not expose it as an owner-facing server option.

The default result ID is `chupathingy:<invite>`; `id` can override it as usual.
Network metadata is genuinely absent: `gq_address`, `gq_port_client` and
`gq_port_query` are `null`, while `gq_joinlink` is the validated invite URI. Do not
substitute the directory hostname or HTTPS port 443. Consumers using `Server`
objects directly must handle their nullable address properties; the typed
`ip()`/port accessors are for network-addressed targets and throw when unavailable.
No directory request duration should be presented as game-server ping.

Only sessions published in the public directory are discoverable. Native
`player_count` preserves the directory's count separately from GameQ's `players`
roster array. Team IDs are roster assignments, not invented team names. Missing
password state, scores, rules and latency remain unknown.

## Dot Query Protocol (DQP1)

```php
$gameQ->addServer([
    'type' => 'dotquery',
    'host' => '192.0.2.10:28766',
    'options' => [
        'query_port' => 27099, // obtain the actual value from the operator
        'query_gzip' => true,
    ],
]);
```

| Option | Default | Meaning |
|---|---:|---|
| `query_port` | same as `host` port | Actual UDP DQP listener port; there is no universal game default. |
| `query_gzip` | `true` | Advertise support for gzip responses. |
| `query_conditional` | `false` | Send the cached revision on subsequent queries by this protocol instance to the same endpoint and section set. An unchanged reply reuses the previous sections and preserves the returned `unchanged` marker. Timers/performance may therefore be cached, not freshly measured. |
| `query_perf` | `false` | Request the optional native performance section. |
| `query_stats` | `false` | Request optional server statistics. |
| `query_player_stats` | `false` | Request optional player statistics; subject to the server's privacy configuration. |

Default sections are `info`, `players`, `rules`, `game`, `teams`, `rotation` and
`build`. Native sections and their metadata are retained. The exchange requires
an address/port-bound challenge; transaction/cookie consistency and fragment
identity are checked. Limits are 16 fragments, 1,174 payload bytes per datagram
and 1 MiB decompressed JSON. Malformed, conflicting, incomplete and ERROR replies
do not produce an online result. WebSocket querying and optional response-signature
verification are not implemented; no signing/admin secret is requested.

## TeamSpeak query port

TeamSpeak 2 and 3 require the server-query port because it cannot be derived reliably from a virtual server's client port:

```php
$gameQ->addServer([
    'type' => 'teamspeak3',
    'host' => '192.0.2.10:9987',
    'options' => [
        'query_port' => 10011,
    ],
]);
```

The client port selects the virtual server; `query_port` selects the TeamSpeak query service.

## Additional option reference

A smaller group of plugin-, HTTP-, REST-, or master-backed protocols exposes extra options:

| Identifier | Option | Default | Purpose |
|---|---|---:|---|
| `cfx` | `web_port` | query port | Port serving `players.json` and `info.json`. |
| `buildandshoot`, `kspdmp` | `http_timeout` | global query timeout | Direct JSON-over-HTTP request timeout in seconds, with a minimum of one second. |
| `hytaleone` | `auth_token` | none | OneQuery V2 authentication token. |
| `hytaleone` | `query_players` | `true` | Request advertised player-list pages. |
| `metin2` | `admin_page_query` | `false` | Use the restricted read-only `IS_SERVER_UP` and `USER_COUNT` interface instead of the public channel-status query. |
| `fs13`–`fs25` | `web_port` | query port | Dedicated-server web administration port. |
| `fs13`–`fs25` | `web_code` | empty | Code included in the statistics-feed request. |
| `palworld` | `admin_password` | none | Password required by the REST API. |
| `palworld` | `rest_username` | `admin` | REST API Basic-authentication username. |
| `palworld` | `http_timeout` | `5` | HTTP connect and request timeout in seconds. |
| `factorio`, `beammp` | `http_timeout` | `5` | Public-listing request timeout in seconds. |
| `dragonwilds` | `http_timeout` | `5` | Official EOS authentication and directory timeout, clamped to 1–30 seconds. |
| `scum` | `master_timeout` | `5` | Master-proxy connection/read timeout in seconds. |
| `scum` | `master_servers` | built-in list | Ordered compatible master-proxy destinations. |
| `wardogs` | `query_port` | none | Required WDRCON HTTP API port; it cannot be derived from the gameplay port. |
| `wardogs` | `rcon_password` | none | Required WDRCON bearer token. Treat it as a high-value administration secret. |
| `wardogs` | `rcon_scheme` | `http` | WDRCON URL scheme; accepts only `http` or `https`. |
| `wardogs` | `http_timeout` | `5` | HTTP connect and request timeout in seconds, with a minimum of one second. |

These options are protocol-specific and should not be copied to unrelated server definitions.

## External-service behavior

- `cfx` performs its normal native query and supplements it with HTTP metadata. `cfxinfo` and `cfxplayers` are internal helpers, not normal server types. RageMP uses `gtar` and a different master-list protocol.
- `hytaleone` expects the OneQuery plugin. Its token is optional unless required by the plugin, and disabling `query_players` still returns basic information.
- Metin2 normally queries the selected channel directly and reports its availability/load state. Set `admin_page_query` to `true` only when the GameQ host is explicitly allowed through the server's `ADMINPAGE_IP`; this mode additionally returns the exact local, total, and per-empire player counts. It does not expose player names.
- Farming Simulator uses versioned identifiers. `fs13` and `fs15` parse XML; `fs17`, `fs19`, `fs22`, and `fs25` parse JSON from the web administration feed.
- Palworld requires its REST API and administrator credentials. Its calculated query port is the client port plus one unless `query_port` overrides it.
- Factorio and BeamMP match the configured server against their public HTTPS listings. Private or unlisted servers cannot be discovered through those implementations.
- Dragonwilds uses fixed `api.epicgames.dev` authentication and matchmaking endpoints with the dedicated-server credential distributed by Jagex. Applications do not configure or receive that credential. Redirects are refused, TLS certificates and hostnames are verified, responses are limited to 8 MiB, and sessions must match the configured public address and exact gameplay port. Ambiguous matches fail instead of returning an arbitrary server.
- SCUM matches the configured IPv4 address and client port against a master-proxy response. Treat custom `master_servers` as privileged configuration because it controls outbound TCP destinations.
- WARDOGS queries the separately installed WDRCON API and does not expose unauthenticated server status. GameQ calls only its read-only status, capabilities, players, health, and server-ID endpoints. Redirects are refused, responses are limited to 2 MiB, and `rcon_scheme` controls whether the configured endpoint uses HTTP or HTTPS.

Palworld's official REST service uses Basic authentication over plaintext HTTP. Query it only across a trusted network or tunnel and do not expose the administration endpoint directly to the internet.

## Credentials and configuration ownership

Keep `auth_token`, `web_code`, `admin_password`, `rcon_password`, private master destinations, privileged Metin2 query switches, and future protocol secrets in server-side protected configuration. Do not accept them from public request parameters or store them in web-accessible JSON files.

## Internal test options

Some protocol classes accept injected API or master responses so their tests never access live services. Those options are deliberately omitted here and must not be treated as application APIs.
