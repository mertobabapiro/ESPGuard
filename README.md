# ESPGuard

Anti-ESP and freecam protection for Paper servers. ESPGuard limits what clients receive about underground terrain, storage and entities using configurable depth-based visibility.

## Features

Configure visibility depths and enabled worlds. Control hidden sections, storage data and covered block updates, as well as visibility of players, mobs, animals and dropped items. Staff bypass and reload are available; supported sounds can optionally be filtered. Saved world blocks are not changed.

## Requirements

Paper, Java 21 or newer, and PacketEvents 2.13.0. The BuiltByBit listing reports runtime tests on Paper 1.21.4, 1.21.5, 1.21.8 and 1.21.11. Paper API 1.21.4 or newer is required; Minecraft 1.20 is not supported.

## Installation

Download `ESPGuard-v1.5-DRM-Free.jar` from [Releases](https://github.com/mertobabapiro/ESPGuard/releases/tag/v1.5). Install PacketEvents 2.13.0 and place both JARs in the server's plugins folder. Start the server and configure enabled worlds, visibility depths and language.

The bundled INSTALL.txt says no key, account or external license service is required. This build has not been runtime-tested here.

The earlier `ESPGuard-v1.5-unobfuscated.jar` is a different build containing BuiltByBit license placeholders. Its activation outside BuiltByBit has not been verified; it remains as a legacy asset.

## Scope

ESPGuard is not a complete anti-cheat or full ore-obfuscation system. It cannot erase information already received by a client. Folia, Bedrock/Geyser and protocol translation plugins are outside the verified support scope.
