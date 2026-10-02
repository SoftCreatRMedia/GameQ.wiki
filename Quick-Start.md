# Quick start

[Home](Home) · [Installation](Installation) · [Servers and ports](Servers)

## Query one server

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use GameQ\GameQ;

$gameQ = new GameQ();
$gameQ->addServer([
    'id' => 'main',
    'type' => 'css',
    'host' => '127.0.0.1:27015',
]);

$results = $gameQ->process();
$server = $results['main'];

printf(
    "%s is %s\n",
    $server['gq_hostname'] ?? 'Server',
    $server['gq_online'] ? 'online' : 'offline',
);
```

`host` contains the client/connect port. GameQ calculates a different query port for protocols with a known offset.

## Query several server types together

```php
$gameQ = new GameQ();
$gameQ->addServers([
    [
        'id' => 'source',
        'type' => 'css',
        'host' => '192.0.2.10:27015',
    ],
    [
        'id' => 'quake',
        'type' => 'cod4',
        'host' => '192.0.2.20:28960',
    ],
    [
        'id' => 'unreal',
        'type' => 'ut2004',
        'host' => '192.0.2.25:7777',
    ],
    [
        'id' => 'voice',
        'type' => 'teamspeak3',
        'host' => '192.0.2.30:9987',
        'options' => [
            'query_port' => 10011,
        ],
    ],
]);

$gameQ->setOption('timeout', 5);
$results = $gameQ->process();
```

The result is keyed by each explicit `id`. Without an `id`, GameQ uses the resolved address and client port.

## Use an application-managed HTTP client

GameQ 5.2 and newer can route all HTTP-backed protocols through a custom client. This does not affect native UDP or non-HTTP TCP queries.

```php
use GameQ\GameQ;
use GameQ\Http\GuzzleClient;
use GuzzleHttp\Client;
use GuzzleHttp\Psr7\HttpFactory;

$factory = new HttpFactory();
$gameQ = (new GameQ())->setHttpClient(new GuzzleClient(
    new Client(['proxy' => 'http://proxy.example:8080']),
    $factory,
    $factory,
));
```

The client applies to servers already added to this `GameQ` instance and to servers added afterward. See [HTTP and directory protocols](HTTP-and-Directory-Protocols) for the default cURL client, generic PSR-18 integration, custom transports, limits, and security requirements.

## Load server definitions from JSON

`servers.json`:

```json
[
  {
    "id": "public-css",
    "type": "css",
    "host": "192.0.2.10:27015"
  },
  {
    "id": "public-minecraft",
    "type": "minecraft",
    "host": "192.0.2.20:25565"
  }
]
```

```php
$gameQ = new GameQ();
$gameQ->addServersFromFiles(__DIR__ . '/servers.json');
$results = $gameQ->process();
```

An array of JSON filenames is also accepted. Missing, unreadable, invalid, or non-array files are ignored. Individual entries still go through normal server validation.

## Add filters

Normalization is enabled by default. Add optional filters before processing:

```php
$gameQ
    ->addFilter('stripcolors')
    ->addFilter('secondstohuman', [
        'timekeys' => ['time', 'uptime'],
    ]);
```

See [filters](Filters) and [understanding results](Results) for the complete behavior.

## Reuse an instance

`process()` does not remove configured servers. Call `clearServers()` before filling the same instance with a different list:

```php
$firstResults = $gameQ->process();

$gameQ->clearServers()->addServer($nextServer);
$nextResults = $gameQ->process();
```

For large lists, continue with [bulk queries and performance](Performance).
