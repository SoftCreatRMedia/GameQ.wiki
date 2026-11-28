# HTTP and directory protocols

[Home](Home) · [Architecture](Architecture) · [Protocol options](Protocol-Options) · [Supported identifiers](Supported-Servers)

GameQ 5.2.0 introduced a shared, injectable HTTP transport; 5.2.1 includes the same public transport API. Every HTTP request uses the configured `GameQ\Http\ClientInterface`. This includes direct JSON status endpoints, official directories, authenticated REST APIs, Epic Online Services requests, and older protocols that construct HTTP packet templates. Native UDP and non-HTTP TCP queries continue to use GameQ's socket query implementation.

GameQ provides shared bases for JSON status endpoints, official address-matched directories, and addressless directory targets. They use the same injectable HTTP transport:

| Base | Network path | Intended use |
|---|---|---|
| `GameQ\Protocols\JsonHttp` | Configured HTTP client to the server's calculated or overridden query port. | The game server exposes its own JSON-over-HTTP status endpoint. |
| `GameQ\Protocols\OfficialDirectory` | Configured HTTP client to a fixed project-operated HTTPS directory. | Status is advertised through a public server list. |
| `GameQ\Protocols\VirtualHttp` | Configured HTTP client to a concrete protocol's fixed directory endpoint. | A session has an invite/identity but no public gameplay address or port; the payload need not be JSON. |

A server listed in a directory does not necessarily expose a status endpoint at its own address. Conversely, a direct JSON status endpoint does not imply that the server appears in a public directory.

## Configuring the HTTP transport (5.2+)

`GameQ\Http\CurlClient` is the default and needs no additional Composer package. Applications that do not call `setHttpClient()` retain the normal standalone behavior.

The optional Guzzle adapter preserves client configuration such as a proxy while enforcing the protocol's timeout, TLS verification, redirect refusal, decoded response-size limit, and disabled automatic cookies. Install Guzzle separately:

```sh
composer require guzzlehttp/guzzle:^7.9
```

```php
use GameQ\GameQ;
use GameQ\Http\GuzzleClient;
use GuzzleHttp\Client;
use GuzzleHttp\Psr7\HttpFactory;

$factory = new HttpFactory();
$httpClient = new GuzzleClient(
    new Client(['proxy' => 'http://proxy.example:8080']),
    $factory,
    $factory,
);

$gameQ = (new GameQ())->setHttpClient($httpClient);
```

`GameQ\Http\Psr18Client` accepts any PSR-18 client together with PSR-17 request and stream factories. PSR-18 does not define per-request transport options, so configure timeouts, TLS verification, redirect refusal, proxy behavior, and streaming on the underlying client. GameQ bounds the response while reading it, but an implementation may already have buffered the body before returning it.

A transport without PSR support can implement `GameQ\Http\ClientInterface` directly:

```php
public function send(GameQ\Http\Request $request): GameQ\Http\Response;
```

Implementations must honor `Request::$timeout` and `Request::$maxResponseBytes`, verify HTTPS certificates and hostnames, refuse redirects, and throw `GameQ\Http\HttpException` for transfer failures. Return HTTP error statuses as `Response` objects; the individual protocol decides whether a status represents an offline server or a protocol error.

`GameQ::setHttpClient()` updates protocols for servers already registered on that instance and applies the client to servers added later. For a separately created `Server`, inject the client through `$server->protocolInstance()->setHttpClient($client)`.

HTTP failures retain GameQ's established offline-result behavior. The selected client is not used for UDP or non-HTTP TCP packets. Directory caches are isolated per client instance, and Windrose authentication cookies remain scoped to the current server query.

### Affected integrations

The 5.2 transport boundary covers every HTTP path rather than only `JsonHttp` and `OfficialDirectory`:

| Category | Examples |
|---|---|
| Direct status and web feeds | Build and Shoot, DarkMultiPlayer, Eco, Farming Simulator, Stationeers, TShock, and Cfx/FiveM HTTP subqueries |
| Public listings and official directories | BeamMP, Factorio, Luanti/Minetest, Vintage Story, Renegade X, and OpenRCT2 |
| Epic Online Services | ARK: Survival Ascended, RuneScape: Dragonwilds, and Squad directory/authentication requests |
| Authenticated or plugin APIs | Palworld, WARDOGS/WDRCON, and Windrose+ |

Protocol-specific authentication and matching rules remain unchanged. Injection replaces only the HTTP transport; it does not turn a directory-backed protocol into a direct server query or remove required credentials.

## `JsonHttp`

`JsonHttp` extends the generic `Http` protocol. It constructs a direct HTTP/1.1 `GET` request and sends it through the configured HTTP client:

```http
GET /configured-path HTTP/1.1
Host: server-address:query-port
Accept: application/json
Connection: close
```

IPv6 literals are enclosed in brackets in the `Host` header. The configured client port remains `gq_port_client`; the calculated or explicitly configured `query_port` is used for the connection and HTTP `Host` value.

The shared response processing:

1. combines the received response records;
2. validates the HTTP status line and header terminator;
3. accepts only successful `2xx` responses;
4. decodes the body with `JSON_THROW_ON_ERROR`;
5. requires an object or array at the JSON document root;
6. normalizes it to a string-keyed PHP array;
7. calls the subclass's `processJson(array $data): array` method.

Invalid HTTP framing, a non-success status, malformed JSON, or a scalar JSON document raises `ProtocolException`. Raw JSON bodies without an HTTP envelope are accepted for deterministic protocol fixtures.

`JsonHttp` deliberately does not implement authentication, redirects, arbitrary methods, or custom request bodies. A service requiring those features needs a purpose-built protocol. HTTPS is available to protocols whose transport selects it and remains subject to the configured client's security policy.

### Implementing a subclass

A concrete class normally declares its identifier, display name, path, query-port offset, normalization map, and JSON result mapping:

```php
class Examplejson extends JsonHttp
{
    protected string $protocol = 'examplejson';
    protected string $name = 'examplejson';
    protected string $name_long = 'Example JSON Server';
    protected int $port_diff = 1;
    protected string $path = '/status.json';

    protected function processJson(array $data): array
    {
        $result = new Result();
        $result->add('name', $data['name'] ?? null);

        return $result->fetch();
    }
}
```

The concrete parser must validate and normalize its own schema. The shared base proves only that the response is a successful HTTP response containing syntactically valid, non-scalar JSON.

### Existing implementations

#### Build and Shoot / piqueserver

The `buildandshoot` identifier queries piqueserver's optional `/json` status service.

- Default game port: `32887`.
- Calculated status/query port: `32886` (`port_diff = -1`).
- Override: `options.query_port`.
- Results: server name and version, map, current and maximum players, player details, and the decoded document under `raw`.

Player data may be a flat list or blue/green team groups. GameQ accepts both forms, converts string-only entries to player rows, and ignores entries without a usable name. The status service must be enabled by the server administrator.

#### Kerbal Space Program DarkMultiPlayer

The `kspdmp` identifier queries DarkMultiPlayer's optional status document at `/`.

- Conventional game port: `6702`.
- Calculated status/query port: `6703` (`port_diff = 1`).
- Override: `options.query_port`.
- Results: project-defined status fields such as server/protocol versions, game and warp modes, player count and limit, mod-control and cheat state, plus available player names.

Players may be advertised as a comma-separated string or structured JSON entries. GameQ supports both and maps `nickname` to the player name. DarkMultiPlayer's HTTP status port is configurable and may be disabled, so `6703` is a convention rather than a guarantee.

These direct implementations use the per-server `http_timeout` option when configured and otherwise inherit GameQ's normal query timeout. The option is transport-independent; it is no longer specific to cURL.

## `OfficialDirectory`

`OfficialDirectory` is an abstract base for JSON server lists operated by a game project. It does not query the configured game server directly. During `beforeSend()`, it downloads a fixed directory URL through the configured HTTP client and lets the concrete implementation find the matching advertised address and port.

The shared downloader enforces:

- HTTPS-only requests;
- HTTP status `200`;
- `Accept: application/json` and a `GameQ` user agent;
- a configurable connection/request timeout through `http_timeout`, defaulting to five seconds;
- a hard 16 MiB response limit, including streamed or chunked downloads;
- JSON decoding with exceptions;
- process-local reuse by HTTP-client instance and directory URL through `directory_cache_ttl`, defaulting to 30 seconds.

Set `directory_cache_ttl` to `0` to force a fresh download for every query. This is not a persistent cache and is not shared between PHP workers.

Concrete implementations select the matching advertised address and port according to the directory's schema. Most use the configured query port; Die Neue Krone matches the master's client/gameplay port instead, because its report channel is internal-only. Where supported, set `directory_address` when the configured address differs from the public listing.

If a directory is unavailable, invalid, oversized, or does not contain the configured server, the result is offline. Directory-backed protocols cannot discover private or intentionally unlisted servers.

### Implementing a subclass

An implementation provides three protocol-specific parts:

- `directoryUrl()` returns the fixed official HTTPS JSON endpoint;
- `findServer(mixed $response, Server $server)` validates the directory shape and returns the one matching entry or `null`;
- `processResponse()` maps that entry to native and normalized GameQ results.

Keep directory matching deterministic and include the port. Handle IPv4, IPv6, DNS names, and `directory_address` according to the directory's schema. Retain useful advertised metadata, but do not invent fields absent from the listing. Tests should inject a directory response rather than depend on a live external service.

### Existing implementations

| Identifier | Directory behavior and notable results |
|---|---|
| `luanti` | Preferred current identifier for Luanti. Matches address/DNS and port and returns advertised metadata, normalized population/password fields, and player names when `clients_list` is public. |
| `minetest` | Compatibility identifier using the same Luanti/Minetest official directory implementation. |
| `vintagestory` | Matches the advertised `serverIP` endpoint and retains metadata such as server name, game version, play style, mods, password state, and population. |
| `renegadex` | Matches the official IP and port, combines the advertised name prefix/name, and exposes map, population, player limit, password state, and server variables. |
| `openrct2` | Matches advertised IPv4 and IPv6 addresses and returns server metadata plus map dimensions, date, guests, park value, and cash when provided. |
| `dieneuekrone` | Matches the master's gameplay address/port, optionally pinned by public `server_id`. Returns aggregate human counts, version and room metadata; no master-wide player capacity or roster is invented. Rejects stale, duplicate and ambiguous records. |

## `VirtualHttp`

`VirtualHttp` is an abstract `Http` subclass for an identity without a public gameplay endpoint. A concrete implementation supplies `targetId()` and performs its fixed-endpoint request in `beforeSend()` through the injected HTTP client. It must enforce its own bounded framing, deterministic identity matching and privacy rules; the base is not a generic arbitrary-URL query.

The current implementation is [Chupathingy](Protocol-Options#chupathingy-invite-keyed-public-directory), which reads the public CE Delta List using an invite token. Do not extend `OfficialDirectory` merely to invent an IP/port for such a session. Virtual targets omit `host` and `query_port`; their normalized address and port fields are genuinely `null`.

## Choosing the correct model

Use `JsonHttp` when the configured server owns a simple unauthenticated JSON-over-HTTP status endpoint. Use `OfficialDirectory` for a fixed official JSON directory with address/port matching, or `VirtualHttp` for a directory identity without a public network endpoint. Use a dedicated protocol for authenticated REST APIs, multiple endpoints, non-JSON responses or custom security requirements. Do not follow redirects to arbitrary destinations.

All external fields remain untrusted server data. Escape them for their output context and do not allow untrusted users to select arbitrary destinations. See [security](Security) and [adding a protocol](Adding-a-Protocol).
