# GameQ documentation

GameQ queries game and voice servers from PHP and returns protocol-native data together with a predictable normalized result. This documentation describes the maintained SoftCreatR Media fork and version 5 behavior.

## Getting started

1. [Install GameQ](Installation).
2. Run the [quick-start examples](Quick-Start).
3. Select an identifier from [supported servers](Supported-Servers).
4. Check [server definitions and query ports](Servers) when a server does not use its default layout.

## Documentation map

### Configuration

- [Server definitions and ports](Servers)
- [Global options](Global-Options)
- [Filters](Filters)

### Guides

- [Understanding results](Results)
- [Protocol-specific options](Protocol-Options)
- [Bulk queries and performance](Performance)
- [Troubleshooting](Troubleshooting)
- [Security](Security)

### Reference

- [Supported server identifiers](Supported-Servers)
- [Protocol families](Protocol-Families)
- [HTTP clients and directory protocols](HTTP-and-Directory-Protocols)
- [Normalized result fields](Result-Fields)

### Development and migration

- [Architecture](Architecture)
- [Adding a protocol](Adding-a-Protocol)
- [Tests and fixture generation](Testing)
- [Upgrading from GameQ 4.x](Upgrading-from-4.x)

## Project status

Version 5 is the maintained release line and requires PHP 8.1 or newer. Stable identifiers are expected to be production-ready, but game-server query formats can change independently of this library. Beta identifiers need additional real-world coverage and are labeled in the [supported-server table](Supported-Servers).

Open issues in the [fork's issue tracker](https://github.com/SoftCreatRMedia/GameQ/issues). Do not include passwords, authentication tokens, private addresses, or unredacted packet captures in public reports.
