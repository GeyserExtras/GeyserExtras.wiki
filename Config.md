> If Geyser-Spigot is detected, all required config changes will be automatically applied.
# Java Parity

## `enable-custom-cooldown`
### **Requires `show-cooldown: "false"` in Geyser's config.**
#### Values: `true` | `false`
#### Default: `true`
Enable the custom cooldown.

## `enable-java-only-block-placement`
### Requires `disable-bedrock-scaffolding: true` in Geyser's config for forward block placements.
#### Values: `true` | `false`
#### Default: `false`
Forces block placements to not be hold-bridgable/scaffold-bridgeable.


# Fixes

## `enable-block-ghosting-fix`
#### Values: `true` | `false`
#### Default: `false`
Updates the block at the player's line of sight every tick to remove ghost blocks.

## `enable-knockback-attack-sprint-fix`
#### Values: `true` | `false`
#### Default: `true`
Enables the Knockback Attack Sprint fix.

In Java, when you execute a Knockback attack, the player stops sprinting for one tick.
The workaround for Bedrock tricks the client into having no hunger for a tick, however this temporarily makes the hunger bar look empty.

# Features

## `auto-reconnect`
#### Values: `true` | `false`
#### Default: `true`
When the server closes or Geyser reloads, reconnect all Bedrock Players to the server using `external-address` and `external-port`.

## `external-address`
#### Values: Any valid IP or Domain Address
#### Default: `"mc.exampleaddress.net"`
This is the external Bedrock address players connect to via WAN, NOT LAN/localhost.
**You should set this to the address you give to your players.**

## `external-port`
#### Values: Any whole number from 0-65535
#### Default: `19132`
This is the external Bedrock port players connect to via WAN, NOT LAN/localhost.
**You should set this to the port you give to your players.**