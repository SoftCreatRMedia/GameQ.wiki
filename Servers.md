# Server definitions and query ports

[Home](Home) · [Supported identifiers](Supported-Servers) · [Protocol options](Protocol-Options)

Every server passed to `addServer()` or `addServers()` is an associative array.

| Key | Required | Meaning |
|---|---:|---|
| `type` | Yes | GameQ identifier such as `css`, `cod4`, `ut2004`, or `teamspeak3`. Identifiers are case-insensitive. |
| `host` | Normally | Address and client/connect port, for example `example.net:27015` or `[2001:db8::10]:27015`. Omit for invite-keyed virtual targets such as `chupathingy`. |
| `id` | No | Stable result key chosen by the application. Normally defaults to the resolved address and client port; virtual targets use their protocol-defined identity. |
| `options` | No | Per-server options such as `query_port`, credentials, or protocol-specific switches. |

```php
$gameQ->addServer([
    'id' => 'public-server',
    'type' => 'css',
    'host' => 'game.example.net:27015',
    'options' => [
        'query_port' => 27016,
    ],
]);
```

## Client port versus query port

For most network-addressed protocols, the port in `host` is the port players use to connect. GameQ asks the selected protocol for its query port. For example, a protocol with an offset of `1` queries client port `27015` on port `27016`. Some protocols use an independent fixed query-port default instead. LIMP MODE is a documented exception: `host` identifies its reachable A2S monitoring socket, not a Steam relay/gameplay endpoint. See [protocol options](Protocol-Options#additional-official-dedicated-server-integrations).

If the server administrator configured a different query port, override the calculation:

```php
'options' => [
    'query_port' => 28015,
],
```

`query_port` must be an integer or a decimal integer string between `1` and `65535`. It is required for TeamSpeak 2 and TeamSpeak 3 because their server-query ports cannot be derived reliably from the selected virtual server's client port.

## Address formats

Accepted examples:

```text
192.0.2.10:27015
game.example.net:27015
[2001:db8::10]:27015
```

An IPv6 literal must be enclosed in square brackets. Hostnames are currently resolved to IPv4 with PHP's `gethostbyname()`; use a bracketed IPv6 literal when IPv6 is required.

Missing ports, invalid IP literals, unresolved hostnames, unknown protocol types, and out-of-range ports raise `GameQ\Exception\ServerException` while the server definition is added.

### Invite-keyed virtual targets

Chupathingy identifies a session by `options.server_invite`, not by a public IP/port. Omit both `host` and `options.query_port`; supplying either is rejected. Its default result ID is `chupathingy:<invite>`. See the [complete configuration example](Protocol-Options#chupathingy-invite-keyed-public-directory).

For these targets, `Server::$ip`, `$port_client` and `$port_query` are `null`. The typed `ip()`, `portClient()` and `portQuery()` accessors throw when network metadata is unavailable. Do not substitute the directory's address or HTTPS port for a game endpoint.

## Result IDs

Use explicit IDs whenever the result must be associated with an application record:

```php
$gameQ->addServers([
    ['id' => 'database-42', 'type' => 'tf2', 'host' => '192.0.2.42:27015'],
    ['id' => 'database-43', 'type' => 'tf2', 'host' => '192.0.2.43:27015'],
]);

$results = $gameQ->process();
$server42 = $results['database-42'];
```

IDs should be unique within a `GameQ` instance. Duplicate result IDs overwrite earlier results when the final result array is assembled.

## JSON server lists

`addServersFromFiles()` accepts one filename or a list of filenames. Each file contains the same array shape accepted by `addServers()`:

```json
[
  {
    "id": "database-42",
    "type": "tf2",
    "host": "192.0.2.42:27015"
  }
]
```

Missing, unreadable, malformed, and non-array files are skipped. Valid-looking entries are still validated by `Server`, so an entry with a missing host or unknown type can raise `ServerException`.

Do not place protocol passwords or tokens in a web-accessible JSON file. See [security](Security).
