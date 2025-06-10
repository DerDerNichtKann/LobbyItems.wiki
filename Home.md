# LobbyItems Plugin Wiki

Welcome to the **LobbyItems** plugin wiki! This plugin provides customizable lobby cosmetics for Minecraft servers, including grappling hooks, double jump, and elytra boost functionality.

## Table of Contents

- [[Installation](https://claude.ai/chat/7a0751bf-6592-4a7d-9a1e-7b8a7fec97b4#installation)](#installation)
- [[Configuration](https://claude.ai/chat/7a0751bf-6592-4a7d-9a1e-7b8a7fec97b4#configuration)](#configuration)
- [[Commands & Permissions](https://claude.ai/chat/7a0751bf-6592-4a7d-9a1e-7b8a7fec97b4#commands--permissions)](#commands--permissions)
- [[Features](https://claude.ai/chat/7a0751bf-6592-4a7d-9a1e-7b8a7fec97b4#features)](#features)

---

## Installation

### Requirements
- **Minecraft Version**: 1.16+ (Paper/Spigot)
- **Java Version**: 8+

### Setup
1. Download the latest release from the [[Releases](https://claude.ai/releases)](../../releases) page
2. Place the `.jar` file in your server's `plugins` folder
3. Restart your server
4. Configure the plugin in `plugins/LobbyItems/config.yml`
5. Reload the plugin or restart the server

---

## Configuration

The plugin is fully configurable through the `config.yml` file. Below are the main configuration sections:

### Cosmetic Box Settings

```yaml
cosmetic-box:
  permission: "lobbyitems.cosmeticbox"
  material: "ENDER_CHEST"
  display-name: "&6&lCosmetic Box"
  lore:
    - "&7Right-click to open"
    - "&6Choose your lobby items!"
  use-in-worlds:
    - "world"
  give-on-join:
    enabled: true
    worlds:
      - "world"
    slot: 8
    send-message: true
```

### GUI Configuration

```yaml
gui:
  title: "&9&lLobby Items"
  size: 27
  filler:
    row-0:
      material: "LIGHT_BLUE_STAINED_GLASS_PANE"
    row-1:
      material: "CYAN_STAINED_GLASS_PANE"
    row-2:
      material: "BLUE_STAINED_GLASS_PANE"
```

### Cosmetic Items

#### Grappling Hook
```yaml
items:
  grappling-hook:
    enabled: true
    slot: 10
    material: "FISHING_ROD"
    display-name: "&6Grappling Hook"
    permission: "lobbyitems.grappling"
    cooldown-ticks: 60
    velocity-multiplier: 3.0
    upward-velocity: 0.9
```

#### Double Jump
```yaml
  double-jump:
    enabled: true
    slot: 13
    material: "FEATHER"
    display-name: "&6Double Jump"
    permission: "lobbyitems.doublejump"
    cooldown-ticks: 60
    jump-height: 1.25
    horizontal-boost: 2.5
    sound: "ENTITY_ENDER_DRAGON_FLAP"
```

#### Elytra Boost
```yaml
  elytra:
    enabled: true
    slot: 16
    material: "ELYTRA"
    display-name: "&6Elytra"
    permission: "lobbyitems.elytra"
    boost-duration-ticks: 100
    boost-velocity: 1.25
```

### World Restrictions

You can restrict cosmetics to specific worlds:

```yaml
cosmetics:
  allowed-worlds:
    - "world"
    - "lobby"
```

*Leave empty for all worlds*

### Custom Item Names

Configure the display names of cosmetic items:

```yaml
cosmetics:
  item-names:
    elytra: "&bCosmetic Elytra"
    grappling-hook: "&bCosmetic Grappling Hook"
    double-jump: "&bCosmetic Double Jump"
```

### Messages & Sounds

```yaml
messages:
  cosmetic-activated: "&aCosmetic activated!"
  no-permission: "&cYou don't have permission to use this!"
  box-received: "&aYou received a Cosmetic Box! Right-click to open."

sounds:
  success: "ENTITY_PLAYER_LEVELUP"
  error: "BLOCK_NOTE_BLOCK_BASS"
```

---

## Commands & Permissions

### Commands

- `/lobbyitems` - Opens the cosmetic selection GUI - Permission: `lobbyitems.cosmeticbox`

### Permissions

- `lobbyitems.cosmeticbox` - Access to cosmetic box - Default: op
- `lobbyitems.grappling` - Use grappling hook - Default: op  
- `lobbyitems.doublejump` - Use double jump - Default: op
- `lobbyitems.elytra` - Use elytra boost - Default: op

---

## Features

### 🎣 Grappling Hook
- **Functionality**: Pull yourself towards blocks by right-clicking with a fishing rod
- **Configurable**: Velocity, upward force, and cooldown
- **Usage**: Right-click to cast hook, automatically pulls when hitting a block

### 🪶 Double Jump
- **Functionality**: Launch yourself forward and upward
- **Configurable**: Jump height, horizontal boost, sound effect, and cooldown
- **Usage**: Right-click with feather item while looking in desired direction

### 🪽 Elytra Boost
- **Functionality**: Boost your elytra flight speed while sneaking
- **Configurable**: Boost velocity, duration, and particle effects
- **Usage**: Equip elytra, start gliding, then hold sneak to boost

### 📦 Cosmetic Box
- **Auto-give on join**: Configurable per world
- **GUI Selection**: Beautiful interface for choosing cosmetics
- **Inventory slot**: Configurable placement
- **Custom lore**: Fully customizable description

---
