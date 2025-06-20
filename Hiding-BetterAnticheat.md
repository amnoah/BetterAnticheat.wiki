# Intro

While security by design is ideal, cheat developers will often find bypasses to use based on \anticheat systems used on a server. So, to ensure cheaters are caught we can hide anticheats so cheaters are unsure of what bypasses work. Unlike many other anticheats, BetterAnticheat has no command system (due to its minimal design), meaning it cannot be identified through command autocomplete. The anticheat has no setbacks, meaning it runs silently unknown to cheaters. The easiest way to identify if a server has the anticheat is to see in in `/plugins` or in autocomplete using `/about` - which we can luckily stop.

To hide the plugin on the server, we can change its name, authors, and version to obscure it from players. If you have any plugin with a dependency on BetterAnticheat, you should NOT do this. Please seek other solutions in that case as this would prevent those depending plugins from properly loading with and accessing BetterAnticheat.

# Universal Steps

1. With the [7-Zip](https://www.7-zip.org) program installed, open the 7-Zip File Manager GUI program. 
2. Navigate to the file directory where your BetterAnticheat jar is located, double clicking it to open it in the 7-Zip GUI.

## Spigot/Paper/Folia Steps

3. You should now be at a screen with the folders `better` and `META-INF`, and files `checks.yml`, `plugin.yml`, and `settings.yml`. Double click on `plugin.yml` to open it.
4. To modify the name of the plugin, change the value after `name`. This should contain only regular characters (a-zA-Z0-9), without any spaces or special characters.
5. To modify the version of the plugin, change the value after `version`. It is considered standard to use [semantic versioning](https://semver.org/), which would look like `1.92.3` or `219.0.64`.
6. To modify the authors of the plugin, change the list after `authors`. This should be written in yaml list formatting, meaning each author should be a new line, indented by two spaces, a dash, and then the author name.
7. Do NOT modify any other values in the `plugin.yml` as those changes may break the plugin.
8. Save the file and close it. 7-Zip should ask something along the lines of "Do you want to update the file in the archive?". Select yes.
9. Use the jar in your server.

Example `plugin.yml`:
```yml
name: HiddenPlugin
version: 0.0.0
main: better.anticheat.spigot.BetterAnticheatSpigot
api-version: 1.13
load: POSTWORLD
folia-supported: true
softdepend:
  - BetterReload
depend:
  - packetevents
authors:
  - Notch
  - Jeb
  - Mojang
  - Microsoft
```