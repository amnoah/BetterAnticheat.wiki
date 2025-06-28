When using BetterAnticheat, there are a couple things to keep in mind:

## Installation

When installing BetterAnticheat, just add the jar to your server and then install the corresponding [PacketEvents](https://modrinth.com/plugin/packetevents) version. On the Spigot/Paper/Folia platforms, you can also install [BetterReload](https://modrinth.com/plugin/betterreload) for reloading functionality. Then, restart your server, configure as needed, and use BetterAnticheat.

## Alerts

There is no alerts command for BetterAnticheat (as there are no built-in commands!), rather if you have the alerts permission you will **always** receive alerts messages. By default this permission is `better.anticheat`, but it can be configured to whatever you would like in your settings.yml file.

## Reloading

BetterAnticheat also does not have any command for reloading configuration files. It does support [BetterReload](https://modrinth.com/plugin/betterreload) on the Spigot/Paper/Folia platforms and the built-in refresh event on Sponge, but there is no native command. 

If you are changing a check's enabled status from `false` to `true` - **PLEASE RESTART THE SERVER**. Some checks may have false flags if you enable them while the server is running, and you will not be given support for that.