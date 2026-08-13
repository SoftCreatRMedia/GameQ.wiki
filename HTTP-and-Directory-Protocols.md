# HTTP and directory protocols

[Home](Home) · [Architecture](Architecture) · [Protocol options](Protocol-Options) · [Supported identifiers](Supported-Servers)

GameQ provides two shared bases for JSON-backed status protocols. They use different network paths and solve different problems:

| Base | Network path | Intended use |
|---|---|---|
| `GameQ\Protocols\JsonHttp` | Direct TCP connection to the configured server and query port. | The game server exposes its own JSON-over-HTTP status endpoint. |
| `GameQ\Protocols\OfficialDirectory` | cURL request to a fixed project-operated HTTPS directory. | Status is advertised through a public server list. |

A server listed in a directory does not necessarily expose a status endpoint at its own address. Conversely, a direct JSON status endpoint does not imply that the server appears in a public directory.

## `JsonHttp`

`JsonHttp` extends the generic `Http` protocol. It sends a direct HTTP/1.1 `GET` request through GameQ's normal TCP query implementation:

```http
GET /configured-path HTTP/1.1
Host: server-address:query-port
Accept: application/json
Connection: close
```

IPv6 literals are enclosed in brackets in the `Host` header. The configured client port remains `gq_port_client`; the calculated or explicitly configured `query_port` is used for the connection and HTTP `Host` value.

The shared response processing:

1. combines the received TCP response records;
2. validates the HTTP status line and header terminator;
3. accepts only successful `2xx` responses;
4. decodes the body with `JSON_THROW_ON_ERROR`;
5. requires an object or array at the JSON document root;
6. normalizes it to a string-keyed PHP array;
7. calls the subclass's `processJson(array $data): array` method.

Invalid HTTP framing, a non-success status, malformed JSON, or a scalar JSON document raises `ProtocolException`. Raw JSON bodies without an HTTP envelope are accepted for deterministic protocol fixtures.

`JsonHttp` deliberately does not implement authentication, HTTPS through cURL, redirects, arbitrary methods, or custom request bodies. A service requiring those features needs a purpose-built protocol.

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

These direct implementations use GameQ's normal query timeout. They do not use the cURL-specific `http_timeout` option.

## `OfficialDirectory`

`OfficialDirectory` is an abstract base for JSON server lists operated by a game project. It does not query the configured game server directly. During `beforeSend()`, it downloads a fixed directory URL and lets the concrete implementation find the matching advertised address and port.

The shared downloader enforces:

- HTTPS-only cURL requests;
- HTTP status `200`;
- `Accept: application/json` and a `GameQ` user agent;
- a configurable connection/request timeout through `http_timeout`, defaulting to five seconds;
- a hard 16 MiB response limit, including streamed or chunked downloads;
- JSON decoding with exceptions;
- process-local reuse by directory URL through `directory_cache_ttl`, defaulting to 30 seconds.

Set `directory_cache_ttl` to `0` to force a fresh download for every query. This is not a persistent cache and is not shared between PHP workers.

Concrete implementations match the configured query port and advertised address. Set `directory_address` when GameQ uses an internal IP, alternate DNS name, proxy address, or another value that differs from the public listing.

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

## Choosing the correct model

Use `JsonHttp` when the configured server owns a simple unauthenticated JSON-over-HTTP status endpoint. Use `OfficialDirectory` when a stable, official public directory is the source of status. Use a dedicated protocol for authenticated REST APIs, multiple endpoints, non-JSON responses, redirects, or custom TLS/security requirements.

All external fields remain untrusted server data. Escape them for their output context and do not allow untrusted users to select arbitrary destinations. See [security](Security) and [adding a protocol](Adding-a-Protocol).
