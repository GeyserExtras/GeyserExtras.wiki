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


# Utilities

## `enable-block-ghosting-fix`
#### Values: `true` | `false`
#### Default: `false`
Updates the block at the player's line of sight every tick to remove ghost blocks.

## `auto-reconnect`
#### Values: `true` | `false`
#### Default: `true`
When the server closes or Geyser reloads, reconnect all Bedrock Players to the server using `external-address` and `external-port`.

