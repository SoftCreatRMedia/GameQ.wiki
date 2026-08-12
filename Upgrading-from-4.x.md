# Upgrading from GameQ 4.x

[Home](Home) · [Installation](Installation) · [Changelog](https://github.com/SoftCreatRMedia/GameQ/blob/main/CHANGELOG.md)

GameQ 5 is a deliberate major-version break. Normal composition-based usage remains familiar, but applications that subclass protocols or filters must review the new native signatures, inheritance changes, and stricter validation before upgrading.

## Composer package

Replace the upstream package requirement with the maintained fork:

```json
{
  "require": {
    "softcreatr/gameq": "^5.0"
  }
}
```

Then update Composer:

```sh
composer remove austinb/gameq --no-update
composer require softcreatr/gameq:^5.0
composer check-platform-reqs
```

Review the lockfile and deployed package name rather than assuming that changing an import statement selects the fork; both packages expose the `GameQ` namespace.

## Platform requirements

Version 5 requires PHP 8.1 or newer plus `curl`, `libxml`, `simplexml`, and `xml`. `bz2` is optional and only needed for bzip2-compressed Source/A2S split responses. Test the exact deployment runtime, not only a development CLI installation.

## Intentional API changes

Normal `GameQ` usage remains familiar:

```php
$gameQ = new GameQ\GameQ();
$gameQ->addServer([
    'type' => 'css',
    'host' => '192.0.2.10:27015',
]);
$results = $gameQ->process();
```

Version 5 adds native parameter and return types throughout the public and protected extension API. In particular:

- protocol implementations return arrays from `processResponse()`;
- filter implementations use `apply(array $result, Server $server): array`;
- shared-family parsing helpers now declare their buffer, array, scalar, and return types;
- `Secondstohuman::iterate()` returns the transformed array instead of mutating an array passed by reference.

Custom subclasses must update overridden method signatures to remain compatible with their version 5 parent. Do not copy the old 4.x signatures into a version 5 extension.

Two protocol aliases also have intentional inheritance changes:

- `Minecraftpe` now follows `Minecraftbe` and the RakNet implementation rather than the Java `Minecraft`/GameSpy3 hierarchy;
- `Squad` now follows the EOS implementation rather than inheriting the Source parser.

Code that called inherited protected helpers, accessed inherited protected properties, or assumed either old parent class must be adapted. Several parser internals were also consolidated into shared traits or rewritten helpers; compare every custom protocol directly with its version 5 parent rather than relying only on its class name.

## Deprecation

`Server::protocol()` is deprecated because its historical nullable return type does not describe an initialized `Server`. New code should use:

```php
$protocol = $server->protocolInstance();
```

The deprecated method remains available in version 5.

## Stricter validation

Version 5 rejects invalid ports, malformed host definitions, unsafe buffer operations, truncated framing, inconsistent lengths, oversized responses, and malformed JSON/XML more consistently. Code that previously relied on warnings, truncation, coercion, or partial parsing can now receive `ServerException`, `QueryException`, or `ProtocolException`.

Wrap server construction and processing appropriately, and use debug mode in staging to identify bad definitions:

```php
$gameQ->setOption('debug', true);
```

Do not “fix” a new exception by disabling bounds or framing checks. Verify the server type, query port, and current wire format first.

## Query behavior changes

- Source/Source 2 challenges, player queries, and rules queries are response-driven follow-ups.
- Native TCP/TLS queries wait for complete buffered records and HTTP bodies.
- Large lists are processed in bounded batches, defaulting to 50 servers.
- Response size, packet count, decompression, and follow-up limits are enforced.
- HTTP/master protocols validate status codes, schemas, timeouts, and response sizes.

Applications with very large lists should review [performance and batching](Performance). Applications that expose server configuration to users must review [security](Security).

## Custom protocols and filters

If the application ships subclasses:

1. run them on PHP 8.1 or newer;
2. update overridden signatures to match the version 5 parent contract;
3. check changed shared-family behavior against recorded fixtures;
4. replace calls to deprecated APIs;
5. run static analysis and the application test suite;
6. confirm the custom autoloader still resolves `GameQ\Protocols\<Type>` and `GameQ\Filters\<Name>`.

## Recommended rollout

1. Upgrade in a branch and run `composer test` for GameQ plus the consuming application's tests.
2. Query representative servers for every protocol used in production.
3. Compare normalized and native result shapes.
4. Test offline, malformed, slow, and credentialed endpoints separately.
5. Deploy with logging around GameQ exceptions and monitor offline/error rates by protocol.

See the [changelog](https://github.com/SoftCreatRMedia/GameQ/blob/main/CHANGELOG.md) for the complete version 5 summary.
