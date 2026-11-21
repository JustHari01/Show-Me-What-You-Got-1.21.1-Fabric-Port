# Show Me What You Got (UNOFFICIAL 1.21.1 Fabric Port)

An unofficial compatibility port of [Show Me What You Got](https://www.curseforge.com/minecraft/mc-mods/show-me-what-you-got) by Apace for Minecraft 1.21.1. It lets players share an item from their inventory in chat, including an item tooltip for clients with the mod installed.

## Use

While hovering over an item in an inventory, hold Ctrl and press the chat key (Ctrl+T by default). The chat screen opens with the item attached; add a message and send it as usual.

## Requirements and multiplayer

- Minecraft 1.21.1
- Fabric Loader 0.16.14 or newer
- Fabric API 0.116.18+1.21.1 or newer
- Java 21 or newer

Install the mod on both the client and server for full sharing and item tooltips. Players without the mod can still receive the chat message, but they do not get the custom item tooltip.

## Port and license

This compatibility build adapts upstream version 1.2.0, originally released for Minecraft 1.21.3, to Minecraft 1.21.1. The item-sharing flow, packet payload, server message decoration, and client tooltip behavior are retained. The client tooltip layout and item rendering calls were adjusted to the 1.21.1 tooltip API; the remaining changes update build coordinates, attribution, and port documentation.

Original author and source: [Apace / Show Me What You Got](https://github.com/apace100/show-me-what-you-got). The upstream source declares the MIT License; its copyright and license notice are preserved in `LICENSE` and in the release JAR. This unofficial port is not affiliated with or endorsed by Apace.

Port source and issue reports: https://github.com/JustHari01/Show-Me-What-You-Got-1.21.1-Fabric-Port

Build verification: Gradle compilation and remapping succeed for Minecraft 1.21.1. An isolated in-game session has not yet been run, so confirm Ctrl+T item sharing and tooltip rendering in a client and multiplayer session before treating the port as runtime-tested.

AI assistance was used for the Minecraft 1.21.1 compatibility work, this project's new icon, and release preparation.
