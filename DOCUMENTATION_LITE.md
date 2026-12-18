Vanilla Tweaks™ Lite documentation<br>
As-of version: `1.19.1-beta`<br>
Last updated: `December 18, 2026`<br>

---
---

### Introduction

Vanilla Tweaks™ Lite (VT) is a native, Dynamic Link Library (DLL) mod for Minecraft Bedrock Edition for Windows, developed and owned by ambient (`@ambiennt` on Discord). It aims to make subtle, but powerful improvements to gameplay (specifically PVP), as well as add several quality of life mods.

VT is developed for the keyboard and mouse control scheme. Other schemes, such as controller, are not supported.

The VT DLL is built for the 64-bit version of Minecraft for Windows and requires an x86-64 CPU with AVX2 (or newer) instruction set support.

The current versions that VT supports are: `26.33`.

---
---

### Installation and Setup

At any given time, VT will likely **not** support the latest version of Minecraft Bedrock Edition (MCBE). It is therefore recommended that users disable automatic Microsoft Store updates (if applicable) and use a third-party version manager, such as [mc-w10-version-launcher](https://github.com/MCMrARM/mc-w10-version-launcher), to install and manage supported versions of the game.

If the version manager fails to unpack the game's `.msixvc` package, you can use [mcbe-gdk-unpack-archive](https://github.com/bubbles-wow/mcbe-gdk-unpack-archive) to download the matching GDK build as a plain archive and extract it manually. The archive contains the unpacked game files, avoiding the license-gated virtual disk format used inside `.msixvc` packages.

The mod, distributed as a `.dll`, must be injected into a running instance of MCBE using a DLL injector. Any compatible injector may be used, though [MCBE-DLL-Injector](https://github.com/ambiennt/MCBE-DLL-Injector/releases/) is recommended for its simple UI and minimal dependencies.

If the DLL injector cannot find MCBE even though it is running, or an injection attempt appears to do nothing, close and reopen it with elevated privileges (i.e., right-clicking and pressing **Run as administrator**), then retry. Windows may otherwise deny the injector the process access needed to load the DLL.

Some antivirus software may incorrectly flag or quarantine the VT DLL. If this occurs, adding the DLL or VT directory as an antivirus exclusion may be necessary. For users running Windows Defender, [Defender Control](https://github.com/pgkt04/defender-control) is recommended if fully disabling the antivirus is required.

A successful injection will display the `Vanilla Tweaks Lite by Ambient` watermark and append a version tag to the MCBE window title bar. VT can be unloaded, or "ejected," by pressing `Ctrl` + `L` or by entering `.eject` in the in-game chat. See the [Commands](#commands) section for a complete list of available commands.

For simplicity, and to keep development focused on core features, VT does not provide a configuration UI. All configuration and user-provided files are stored in the mod directory:

`%APPDATA%\Minecraft Bedrock\vanilla_tweaks\`

This directory can be opened by entering the path above into the Windows `Run` dialog. The mod directory and its root `config.json` file are created automatically upon injection if they do not already exist. The active `config.json` is loaded when VT is injected and can be reloaded at runtime using the in-game `.config reload` command.

Unless otherwise stated, all relative paths shown in this documentation (e.g., `.\fonts\`) are relative to the mod directory.

---
---

### Syntax Legend

#### Command Syntax

Command arguments use the following notation:

- `<name: type>` = a required argument
- `[name: type]` = an optional argument
- `[name: type = value]` = an optional argument with the specified default value
- `name` identifies the argument
- `type` identifies the expected value type

For example:

`example <required-value: string> [optional-value: bool = false]`

requires a `string` argument named `required-value` and accepts an optional `bool` argument named `optional-value`. If `optional-value` is omitted, it defaults to `false`.

Where multiple literal values are separated by `/`, one of the listed values must be specified. For example:

`example <start [mode: string]/stop/status>`

requires one of `start`, `stop`, or `status`. The `start` value additionally accepts an optional `string` argument named `mode`.

#### Allowed Values

The `Allowed values` field uses set, interval, and descriptive notation:

- `{...}` = a finite set of explicitly allowed values, e.g. `{0, 1, 2}`
- `[a, b]` = a closed interval; both endpoints are included
- `(a, b)` = an open interval; both endpoints are excluded
- `[a, b)` / `(a, b]` = a half-open interval; only one endpoint is included
- *description* = an open-ended or context-dependent domain that cannot be enumerated, e.g. *any namespaced item identifier*

#### Server Addresses

Server addresses use the `<address>:<port>` format. The `address` may be a DNS hostname or a numeric IP address, and `port` must be a value in the range `[0, 65535]`. IPv4 addresses must contain four decimal octets without leading zeros. IPv6 addresses must be enclosed in square brackets so their colons are not confused with the port separator.

The `*` symbol may be used as a port wildcard, meaning "all ports for this address."

Examples:

- `127.0.0.1:3000`
- `play.example1.net:19132`
- `geo.server.com:*`
- `[2001:db8::1]:19132`
- `[2001:db8::1]:*`

---
---

### Commands

Commands are only executable through the in-game chat interface. The default command prefix is `.`, but is configurable via the `command_prefix` setting (see below). The syntax for running a command follows similarly to vanilla commands, i.e. `<prefix> <command> <args...>`. Command arguments are delimited by one or more spaces. To pass text containing spaces as a single argument, surround the entire argument with quotes; the quoted text is then parsed as one argument with the surrounding quotes removed. For example, `"my spaced argument"` is parsed as the single argument `my spaced argument`.

---

#### `config <reload [file-name: string]/open/copy/paste>`
Provides config utility functions. Aliases: `cfg`.

The `reload` enum reloads config data at runtime. When `file-name` is omitted, the default `config.json` file is reloaded. When `file-name` is specified, the corresponding file is loaded from the `.\configs\` folder relative to the mod directory. This differs from ejecting, then re-injecting VT, because this will not serialize its config options back to the default `config.json` and overwrite any tentative changes.

The `open` enum opens the current `config.json` file using the system-defined program. If no suitable default application is available, the Windows application picker is opened so that a program can be selected manually.

The `copy` enum copies the current `config.json` contents to the system clipboard.

The `paste` enum reads the contents of the system clipboard and applies it as the active config (same effect as `.config reload`). This action only takes effect if the clipboard contains valid JSON; otherwise the current config is left unchanged.

Example usage:
- `.config reload`
- `.config reload alternate_config.json`
- `.config open`
- `.config copy`
- `.config reload`
- `.config paste`
- `.cfg reload`

---

#### `customchat <enable/disable/connect/disconnect>`
Controls the custom chat system for the `custom_chat` feature. Aliases: `cc`.

The `enable` enum activates custom chat mode. When enabled, messages will default to being routed through the configured external chat server. This does not establish a network connection by itself.

The `disable` enum deactivates custom chat mode. Outgoing messages will default to vanilla Minecraft chat instead. It does not close an existing connection to the external chat server, so incoming custom chat messages will still appear while connected.

The `connect` enum attempts to establish a connection to the configured `custom_chat` endpoint. If not currently connected, this must be called before messages can be sent through the external chat server. If already connected or currently connecting, the request is ignored.

The `disconnect` enum closes the current connection to the external chat server. If not currently connected, the request is ignored.

Note: `enable`/`disable` control outgoing message routing, while `connect`/`disconnect` control the network connection. When custom chat mode is disabled but the client remains connected, incoming custom chat messages still appear, and outgoing messages use vanilla chat unless explicitly prefixed.

Example usage:
- `.customchat enable`
- `.customchat disable`
- `.customchat connect`
- `.customchat disconnect`
- `.cc enable`

---

#### `directory`
Opens the mod directory in the system file explorer. Aliases: `dir`.

Example usage:
- `.directory`
- `.dir`

---

#### `eject`
Unloads VT from MCBE. This process takes about 200 milliseconds. If successful (although this command should never fail), the watermark in the titlebar should disappear.

Example usage:
- `.eject`

---

#### `help [page-number: int = 1]`
Shows a paginated list of client commands with their aliases and usage. Displays up to 20 commands per page (1-indexed). If the requested page is out of range, the nearest valid page is shown.

Example usage:
- `.help 1`

---

#### `ip`
Prints numerical IP, DNS, and port information of the currently joined server.

Example usage:
- `.ip`

---

#### `netstat [verbose: bool = false]`
Displays network statistics for the currently connected server. Aliases: `.ping`.

Example usage:
- `.netstat true`
- `.ping`

---

#### `transfer <endpoint: string>`
Transfers from the current server to another server. The endpoint must include a port and may be a hostname, IPv4 address, or bracketed IPv6 address. Ports may be in the range `[0, 65535]`.

Example usage:
- `.transfer play.example.net:19132`
- `.transfer 127.0.0.1:19132`
- `.transfer [2001:db8::1]:19132`

---

#### `relog`
Rejoins the current external server without manually disconnecting and reselecting it. This command only applies to external servers; if used while in a local world, the command is ignored.

Example usage:
- `.relog`

---

#### `stealskin <player-name: string> [fetch-from-world: bool = false]`
Steals a player's skin, cape, and geometry data. Player name lookups are case insensitive. `fetch-from-world` retrieves the skin data from the target player in the world instead of from the pause menu's player list. Prefer this option if no skin data is available from the player list, or if the skin retrieved from the player list differs from the player's current in-world skin. Retrieved files are written to the `.\stolen_skin_assets\` folder. This folder is created automatically when needed.

Example usage:
- `.stealskin username123`
- `.stealskin "spacedusername 456" true`

---
---

### Built-in Features

VT has certain features that are non-configurable due to the vast amount of internal changes required to implement. As such, supporting the ability to turn on/off said feature would be too difficult to maintain.

---

#### Java Inventory, Input, and Movement System (Lite)

Java Inventory, Input, and Movement System (JIIMS) overhauls the input, and input -> build action pipeline to be more continuous and precise. This new system borrows heavily from the mechanics of Minecraft Java Edition (MCJE). Here, 'build action' refers to an attack (left click) or interact (right click) input. Additionally, JIIMS also applies changes to local player movement and packet handling to reduce some of the negative effects of latency.

- MCBE has a longstanding client-side desynchronization issue where changes to equipment slots (such as which hotbar slot is selected) are not reported to the server until the next game tick. Because item use and other inventory transactions can occur at a higher frequency than a tick, there is a short window (up to one tick) in which the client may attempt to use an item before the server is informed of the new changes to the relevant slot. In that case, the server can legitimately reject the action because it does not match the server's current view of the local player's equipment items. JIIMS addresses this issue by sending the relevant updates immediately and in-order relative to subsequent item-use actions, ensuring the server receives it before the corresponding use occurs. In practice, many modern servers implement their own mitigation by tolerating or reconciling this bug, so the difference may be subtle depending on the server.

- In vanilla MCBE, certain 'simulation-tick' item-use interactions (automatically generated while interact is held, rather than from discrete input presses) are still forwarded to the server even when they are predicted to fail. This contributes to client/server block placement desynchronization and reduced item-use reliability on higher latency connections. JIIMS cancels these predicted-failure interactions to ensure only meaningful item-use actions are sent during continuous use (e.g., holding interact while placing blocks or using items).

- When a container screen is closed, JIIMS preserves the client's predicted item stack state for the main inventory, hotbar, offhand, armor, and shared UI slots, where applicable, including items returned from the cursor and crafting/table inputs. In vanilla MCBE, inventory changes made within a container screen are predicted immediately while the screen remains open, but the corresponding player inventory slots outside the container screen don't reflect those changes until the server acknowledges them. JIIMS carries the container screen's predicted state into the player's local inventory when the screen closes, allowing the client to immediately use or otherwise interact with the updated item stacks instead of waiting for a server acknowledgement, which is especially beneficial on higher-latency connections. These predictions carry across immediately opening another container, so inventory actions in that screen start from the predicted close result. Newer moves in the opened screen take precedence, and server rejections remain authoritative.

- JIIMS immediately clears the local player's item-use state once the item being used reaches its charged state, such as when a crossbow finishes charging. In vanilla MCBE, the client may continue treating the item as actively being used until the server acknowledges the completed use state, causing the charging/charged animation and related item-use state to repeat or persist unnecessarily. JIIMS ends the client use state as soon as the charged item is detected, making charged-item use feel more responsive, particularly on higher-latency connections.

- When opening a container releases the cursor, JIIMS resends held shift so shift-click works immediately even if shift was pressed before opening the screen.

- Enchantment options can be clicked while holding shift, allowing items to be shift-clicked into the enchanting table and enchanted without releasing shift.

- Simulation-tick interactions behave differently for interactive blocks (e.g. crafting tables, chests, buttons, levers). A simulation-tick interact is only sent once per block position for interactive blocks; further interactions will not repeat until the player manually resends interact on a different block coordinate.

- The client's latency-sensitive local actor states now ignore stale server-initiated metadata corrections. This includes sneaking, sprinting, item use, gliding, spin attack, swimming, and crawling. When the server sends actor flag updates for the local player, JIIMS preserves the client's currently predicted values for these states instead of allowing the server to overwrite them with potentially delayed data. This reduces visible twitching and interruption on high latency connections, such as sprint/sneak jitter, crossbow charging flicker, swimming/crawling state corrections, and other short-lived state desynchronizations. Note: these states are preserved only for local client continuity; the server remains authoritative over whether the corresponding gameplay action is accepted.

- The local player's hitbox and collision box are predicted client-side instead of being sourced exclusively from server metadata. Server updates to the local player's width, height, hitbox, and collision box metadata are ignored, while actor scale updates are still allowed. Instead, JIIMS updates the local collision shape directly in response to client-predicted pose changes. This improves consistency for movement states that depend on the player's current pose, such as sneaking, swimming, crawling, and gliding, without waiting for the server to send updated collision metadata. As with other JIIMS prediction changes, this affects the client's local prediction and presentation only; the server remains authoritative for gameplay and collision validation.

- Some servers implement a server-authoritative movement speed system, in which the default movement speed, and (de)buffs from movement-related mob effects, like speed and slowness, are superfluously sent to the client. This can make movement speed feel delayed and occasionally unresponsive on high latency. To combat this, JIIMS performs client-side calculations of the local player's own movement speed and ignores server corrections.

- The cursor position is reinitialized when the cursor is released and becomes visible. In vanilla MCBE, the cursor position may remain stale until the mouse is moved again, which can cause UI interactions to use an outdated cursor location. Reinitializing the mouse position ensures UI interactions use the correct cursor location immediately.

---
---

### Configurable Features

#### `animation_options`
- Type: `object`
- Various options to customize how items, players, and the camera animate.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `attack_while_using_item`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Plays the right arm/right item swing animation when attacking while using an item. The first-person animation is based on the MCJE 1.7 swing animation. This is a strictly visual change and does not network an attack action to the server.
	- `disable_projectile_throw_swing`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Disables the first and third-person right arm/right item swing animation when throwing a projectile. This behavior is based on MCJE 1.7. This only disables the animation for the local player, not other players.
	- `sword_block`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Enables a custom implementation based on the MCJE 1.7 sword blocking animation in first and third person while interacting with a sword. This is a strictly visual change and does not network a sword block action to the server.
	- `item_matrix_fix`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Restores the default hardcoded matrix transformations (position, rotation, and scale) for certain vanilla items (such as snowballs and arrows) and all custom items, bypassing their data-driven settings.
	- `java_body_rotation`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Keeps the player's body aligned with their head when strafing backwards, based on the MCJE 1.9+ body rotation behavior. Vanilla MCBE instead turns the body diagonally relative to the head when strafing backwards.
	- `java_bow`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Enables a custom implementation based on the MCJE 1.7 bow animation in first and third person. This replaces the default JSON-based bow attachable. When enabled, it also allows `enchant_glint_color.smooth_world_uv` to apply to bows.
	- `java_crossbow`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Enables a custom implementation based on the MCJE 1.14+ crossbow animation in first and third person. This replaces the default JSON-based crossbow attachable. When enabled, it also allows `enchant_glint_color.smooth_world_uv` to apply to crossbows.
	- `java_fire`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Changes the fire model and UV animation rendered for entities on fire to resemble that of MCJE 1.7.
	- `limb_swing_fix`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Fixes a bug where pressing the jump key reduces the player's arm and leg swing amplitude while moving.
	- `java_first_person_item_height`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Replaces the first-person item height animation with rules based on MCJE 1.7 for the mainhand, mirrored for the offhand. Items lower and rise when equipping items, switching hotbar slots, placing blocks, or consuming items.
	- `camera_offset_interpolation`
		- Type: `object`
		- Controls the camera's transition speed when sneaking, climbing, sleeping, or entering a horizontal pose. Each response specifies the fraction of the remaining distance covered in 50 ms: `0.5` matches the vanilla decay rate, while `1.0` snaps to the target on the next update. Values below `0.05` are clamped to `0.05` so the offset continues moving toward its target.
		- Fields:
			- `enabled`
				- Type: `bool`
				- Allowed values: {`true`, `false`}
				- Toggles the parent object.
			- `sneak_response`
				- Type: `float`
				- Allowed values: [`0.05`, `1.0`]
				- Controls the camera's transition speed when sneaking and standing back up.
			- `climbing_response`
				- Type: `float`
				- Allowed values: [`0.05`, `1.0`]
				- Controls the camera's transition speed when entering and leaving a climbing offset.
			- `sleeping_response`
				- Type: `float`
				- Allowed values: [`0.05`, `1.0`]
				- Controls the camera's transition speed when sleeping and waking up.
			- `horizontal_pose_response`
				- Type: `float`
				- Allowed values: [`0.05`, `1.0`]
				- Controls the camera's transition speed when entering and leaving horizontal poses, such as swimming or crawling.
	- `java_view`
		- Type: `object`
		- Controls camera and first-person view animations based on the MCJE 1.7 implementation. This includes damage tilt, walking bobbing, vertical movement tilt, and first-person rotation lag. It takes precedence over the vanilla `Damage Tilt` and `View Bobbing` settings and disables the 'breathing' animation in which first-person items bob up and down slightly while idle.
		- Fields:
			- `enabled`
				- Type: `bool`
				- Allowed values: {`true`, `false`}
				- Toggles the parent object.
			- `camera_damage_tilt_directional_yaw`
				- Type: `float`
				- Allowed values: [`-180.0`, `180.0`)
				- Controls the camera's damage tilt direction in degrees. A value of `0.0` tilts to the right, while `-180.0` tilts to the left. Values of `90.0` or `-90.0` produce forward/backward tilt.
			- `first_person_objects_damage_tilt_directional_yaw`
				- Type: `float`
				- Allowed values: [`-180.0`, `180.0`)
				- Controls the damage tilt direction of first-person objects in degrees. A value of `0.0` tilts to the right, while `-180.0` tilts to the left. Values of `90.0` or `-90.0` produce forward/backward tilt.
			- `camera_damage_tilt_multiplier`
				- Type: `float`
				- Allowed values: (`-∞`, `+∞`)
				- Controls the timing curve of the camera's damage tilt animation. This changes how the tilt progresses rather than its maximum angle. A value of `0.0` disables damage tilt for the camera. See this [visual representation](https://www.desmos.com/calculator/ruih0owh8a) of the timing curve.
			- `first_person_objects_damage_tilt_multiplier`
				- Type: `float`
				- Allowed values: (`-∞`, `+∞`)
				- Controls the timing curve of damage tilt applied to first-person objects (equipped mainhand/offhand items, hands, etc.). A value of `0.0` disables damage tilt for first-person objects.
			- `camera_bob_strength`
				- Type: `float`
				- Allowed values: (`-∞`, `+∞`)
				- Controls the strength of the camera's walking bob and vertical movement tilt. Higher values produce stronger motion. A value of `0.0` disables both effects for the camera.
			- `first_person_objects_bob_strength`
				- Type: `float`
				- Allowed values: (`-∞`, `+∞`)
				- Controls the strength of walking bob and vertical movement tilt applied to first-person objects. Higher values produce stronger motion. A value of `0.0` disables both effects for first-person objects.
			- `first_person_objects_rotation_response`
				- Type: `float`
				- Allowed values: [`0.05`, `1.0`]
				- Controls how quickly first-person objects follow changes in pitch and yaw. A value of `0.5` closes half the gap in 50 ms, matching the MCJE 1.7 response rate. A value of `1.0` catches up on the next update.
			- `first_person_objects_rotation_strength`
				- Type: `float`
				- Allowed values: (`-∞`, `+∞`)
				- Scales the pitch/yaw offset of first-person objects when looking around. A value of `0.1` matches MCJE 1.7. A value of `0.0` disables this motion.

---

#### `block_overlay_options`
- Type: `object`
- Customizes the outline and highlight for the block selected by the camera's pick ray. This feature takes precedence over the vanilla `Outline Selection` setting.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `outline`
		- Type: `object`
		- Draws an outline along the selected block's bounding box.
		- Fields:
			- `enabled`
				- Type: `bool`
				- Allowed values: {`true`, `false`}
				- Toggles the parent object.
			- `color`
				- Type: `RGBA HTML color`
				- Allowed values: [`#00000000`, `#FFFFFFFF`]
				- Sets the outline color and opacity.
			- `line_thickness`
				- Type: `float`
				- Allowed values: [`0.0`, `0.1`]
				- Sets the thickness of each outline edge in blocks when `use_line_thickness` is enabled.
			- `use_line_thickness`
				- Type: `bool`
				- Allowed values: {`true`, `false`}
				- Draws each outline edge as a 3D bar with rectangular faces (quads). Each bar extends inward from the bounding box and is up to `line_thickness` blocks wide and deep. When disabled, thin line segments trace the edges as a wireframe.
	- `overlay`
		- Type: `object`
		- Highlights the selected block's entire model.
		- Fields:
			- `enabled`
				- Type: `bool`
				- Allowed values: {`true`, `false`}
				- Toggles the parent object.
			- `color`
				- Type: `RGBA HTML color`
				- Allowed values: [`#00000000`, `#FFFFFFFF`]
				- Sets the highlight color.

---

#### `cache_xbox_authentication_token`
- Type: `bool`
- Allowed values: {`true`, `false`}
- Caches the Xbox game server authentication token after a successful multiplayer join and reuses it for future server join attempts while the token remains valid. This can reduce server join latency by skipping the repeated Xbox authentication request normally performed before each remote server connection. Cached tokens are account-specific and are not reused after expiration or when signed into a different Xbox account.

---

#### `center_cursor`
- Type: `bool`
- Allowed values: {`true`, `false`}
- Centers the cursor within the game window whenever it becomes visible, such as when opening a container screen. The cursor is centered relative to the game window itself, not the full desktop. This differs from vanilla in that the cursor reappears at its last visible absolute screen position if it still clips within the game window.

---

#### `client_side_container_opening`
- Type: `object`
- Opens configured container screens client-side without waiting for server acknowledgement. Inventory open and close requests still reach the server, while the client opens the inventory and completes container close cleanup immediately. Matching inventory open acknowledgements are consumed even if the inventory has already been closed locally.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `server_whitelist`
		- Type: `array` of `string`
		- Allowed values: *any server address*
		- Specifies the server addresses on which client-side container opening is enabled when `client_side_container_opening.use_server_whitelist` is enabled.
	- `use_server_whitelist`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Restricts client-side container opening to the server addresses specified by `client_side_container_opening.server_whitelist`. When disabled, client-side container opening may be used on any server.
	- `containers`
		- Type: `object`
		- Configures client-side opening for individual container types.
		- Fields:
			- `inventory`
				- Type: `object`
				- Configures client-side opening of the player inventory.
				- Fields:
					- `enabled`
						- Type: `bool`
						- Allowed values: {`true`, `false`}
						- Toggles the parent object.
					- `container_id`
						- Type: `int`
						- Allowed values: [`-128`, `127`]
						- Specifies the protocol-level container ID used when opening the player inventory. `0` is commonly used as the static inventory container ID. This setting is an implementation detail and should only be changed if you know what the target server expects. Some servers assign the expected container ID dynamically; because the client cannot predict such an ID before the server acknowledges the request, client-side inventory opening will not work on those servers.

---

#### `command_prefix`
- Type: `string`
- Allowed values: *all non-empty strings whose first character is not `/`*
- Sets the prefix by which client commands are executed. Messages beginning with this prefix are parsed as client commands; other messages are sent as normal chat.

---

#### `cubecraft_tweaks`
- Type: `object`
- Various options to improve the user experience on CubeCraft. This feature only applies while connected to a server matching one of the addresses in `cubecraft_tweaks.servers`.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `servers`
		- Type: `array` of `string`
		- Allowed values: *any server address*
		- Specifies the server addresses to treat as CubeCraft. The list can include regional hostnames, proxy addresses, and IPv4 or IPv6 addresses used to connect directly.
	- `disable_serverside_entity_culling`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Disables CubeCraft's perspective-based server-side entity culling. CubeCraft uses both distance-based and perspective-based culling to avoid sending entities that the server believes should not currently be visible to the player. This option only affects the perspective-based system and does not disable distance-based culling. Perspective-based culling is used while the server believes the player is in first-person perspective, and hides entities that it determines are outside the player's field of view. Because this visibility decision is made server-side, latency or stale perspective/view information can cause entities to pop in/out, appear late, or remain invisible even when they should be visible on the client.
	- `accept_server_movement_updates`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Allows the server to update the local player's sprinting and sneaking flags as well as movement speed and its modifiers. This is a temporary workaround to reduce movement corrections until CubeCraft's anti-cheat can account for how JIIMS predicts movement.
	- `disable_crossbow_charge_prediction`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Waits for the server to confirm that a crossbow has finished charging before ending the charge locally. This is a temporary workaround to reduce movement corrections until CubeCraft's anti-cheat accounts for JIIMS restoring normal movement speed as soon as the charge completes.
	- `suppress_failed_block_interactions`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Suppresses failed item uses while holding a block and failed placement attempts against non-interactive vanilla blocks. This can prevent CubeCraft from rejecting valid placements after repeated interactions at the same position.
---

#### `custom_chat`
- Type: `object`
- Routes chat messages to a user-hosted external server, rather than sending them to server the player is currently connected to. This enables private, uncensored conversations between VT users that persist across different Minecraft servers, and provides faster message delivery in situations where server-side chat throttling occurs. An example chat server implementation can be found [here](https://github.com/ambiennt/tcp-chat-server).
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `default_to_custom_chat`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Controls the default routing behavior when typing messages. A setting value of `true` means messages are sent to the external chat server by default, and vice versa.
	- `endpoint`
		- Type: `array` of `string`
		- Allowed values: *any server address with port*
		- The address of the external chat server to connect to.
	- `route_custom_to_vanilla_prefix`
		- Type: `string`
		- Allowed values: *all non-empty strings whose first character is not `/`*
		- When in custom chat mode, messages beginning with this prefix are routed to vanilla Minecraft chat instead of the external chat server. Example (prefix set to `;`): `;hello non-VT users!`.
	- `route_vanilla_to_custom_prefix`
		- Type: `string`
		- Allowed values: *all non-empty strings whose first character is not `/`*
		- When NOT in custom chat mode, messages beginning with this prefix are routed to the external chat server instead of the vanilla Minecraft chat. Example (prefix set to `,`): `,hello VT users!`.
	- `use_route_custom_to_vanilla_prefix`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the `custom_chat.route_custom_to_vanilla_prefix` behavior.
	- `use_route_vanilla_to_custom_prefix`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the `custom_chat.route_vanilla_to_custom_prefix` behavior.

---

#### `custom_font`
- Type: `object`
- Loads a user-provided TrueType or OpenType font from the `.\fonts\` folder and uses it for text rendered by VT, such as its custom displays and editor widgets. This does not change the font used by Minecraft's native UI. When enabled, this folder is created automatically if it does not already exist.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `file_name`
		- Type: `string`
		- Allowed values: *any valid `.ttf` or `.otf` file name*
		- Specifies the font file name within the `.\fonts\` folder. Example: `my_font.ttf`. If the value is empty, has an unsupported extension, or refers to a file that cannot be read or parsed as a font, no custom font is loaded and VT continues using its built-in Segoe UI font.
	- `pixel_font_mode`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Enables crisp, hard-edged rendering for pixel-style fonts using monochrome rasterization and hinting. This mode changes how font sizes are interpreted, so fonts may appear larger and may require particular sizes to maintain even pixel proportions. If you want to use Minecraft's default Mojangles font, copy `.\data\fonts\Mojangles.ttf` from the game installation directory into the mod's `.\fonts\` folder and set `custom_font.file_name` accordingly. Mojangles renders most consistently at font sizes that are multiples of 10.0.

---

#### `debug_render_options`
- Type: `object`
- Controls the MCBE's debug rendering overrides.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `disable_terrain_rendering`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Disables terrain rendering.
	- `disable_entity_rendering`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Disables entity rendering.
	- `disable_block_entity_rendering`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Disables block entity rendering, such as chest models.
	- `disable_sky_rendering`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Disables clouds, sun, and moon tessellation, and sky tinting. This is an override of disabling the vanilla `Render Clouds` and `Beautiful Skies` setting. Enabling this setting nets a minor performance improvement.
	- `disable_weather_rendering`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Disables rain, snow, and thunder rendering. Enabling this setting nets a minor performance improvement when such weather is present.

---

#### `disable_block_waterlogging`
- Type: `object`
- Prevents the local player from waterlogging configured blocks with a water bucket. 'Waterlogging' refers to placing a water source block inside another block. When a block listed in `disable_block_waterlogging.block_whitelist` is targeted, water placement is redirected to the adjacent position on the selected face. The interaction is blocked if that position cannot directly receive water or is another protected waterloggable block. Other bucket types and blocks not listed in the whitelist retain their vanilla behavior.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `block_whitelist`
		- Type: `array` of `string`
		- Allowed values: *any namespaced block identifier*
		- Contains the block identifiers for which waterlogging is disabled. Entries that are not waterloggable have no effect. The default list contains `minecraft:web`. Preventing cobweb waterlogging allows water to break the cobweb instead of leaving it intact, and avoids server/client desyncs on servers such as CubeCraft that reject cobweb waterlogging transactions.

---

#### `disable_chat_tts_hotkey`
- Type: `bool`
- Allowed values: {`true`, `false`}
- Disables the hardcoded `Control` + `B` hotkey to toggle the vanilla `Text To Speech For Chat` setting.

---

#### `disable_hotbar_scrolling`

- Type: `bool`
- Allowed values: {`true`, `false`}
- Prevents mouse wheel scrolling from changing the currently selected hotbar slot. Hotbar slots may still be selected through their corresponding hotkeys. This feature is primarily intended to help the user learn and rely on hotbar hotkeys instead of scrolling through slots with the mouse wheel.

---

#### `enchant_glint_color`
- Type: `object`
- Configures the enchant glint color.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `base_ui_color`
		- Type: `RGBA HTML color`
		- Allowed values: [`#00000000`, `#FFFFFFFF`]
		- Sets the base enchant glint color for UI items. The alpha channel of this setting overrides the vanilla `Glint strength` setting.
	- `base_world_color`
		- Type: `RGBA HTML color`
		- Allowed values: [`#00000000`, `#FFFFFFFF`]
		- Sets the base enchant glint color for world items and equipment. The alpha channel of this setting overrides the vanilla `Glint strength` setting.
	- `base_ui_color_fills_ui_slot_area`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Determines whether the base enchant glint for UI items fills the full inventory slot area instead of only the non-transparent pixels of the item sprite. Currently, this option does not properly blend the enchant overlay's alpha channel when the vanilla `Anti-aliasing` setting is greater than 1.
	- `smooth_world_uv`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Corrects how the enchant glint overlay samples UVs on 2D texture items rendered in the world. Instead of sampling from a single corner of each item texture pixel, the glint uses the full pixel area, fixing the pixelated appearance on flat item textures and bringing the appearance closer to MCJE. Enabling this setting may cause visual artifacts when used alongside the ray tracing graphics mode.
	- `ui_uv_rotation`
		- Type: `Vec2`
		- Allowed values: [`-180.0`, `180.0`)
		- Sets the UV rotation, in degrees, for the enchant glint rendered on UI items. The X and Y components control the rotation of each glint layer.
	- `world_uv_rotation`
		- Type: `Vec2`
		- Allowed values: [`-180.0`, `180.0`)
		- Sets the UV rotation, in degrees, for the enchant glint rendered on world items and equipment. The X and Y components control the rotation of each glint layer.
	- `ui_inverse_uv_scale_multiplier`
		- Type: `int`
		- Allowed values: (`-∞`, `+∞`)
		- Controls how densely the enchant glint texture is tiled on UI items. Higher values make the glint pattern appear smaller and repeat more frequently. Lower values make it appear larger and repeat less frequently.
	- `world_inverse_uv_scale_multiplier`
		- Type: `int`
		- Allowed values: (`-∞`, `+∞`)
		- Controls how densely the enchant glint texture is tiled on world items and equipment. Higher 	values make the glint pattern appear smaller and repeat more frequently. Lower values make it appear larger and repeat less frequently.
	- `ui_uv_anim_speed_multiplier`
		- Type: `float`
		- Allowed values: (`-∞`, `+∞`)
		- Scales the UV animation speed for the enchant glint rendered on UI items. Higher values make the glint move faster. Lower values make it move more slowly. This setting overrides the vanilla `Glint speed` setting.
	- `world_uv_anim_speed_multiplier`
		- Type: `float`
		- Allowed values: (`-∞`, `+∞`)
		- Scales the UV animation speed for the enchant glint rendered on world items and equipment. Higher values make the glint move faster. Lower values make it move more slowly. This setting overrides the vanilla `Glint speed` setting.

---

#### `entity_hitboxes`
- Type: `object`
- Draws an outline along each visible entity's hitbox bounds.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `line_thickness`
		- Type: `float`
		- Allowed values: [`0.0`, `0.1`]
		- Sets the thickness of each hitbox edge in blocks when `use_line_thickness` is enabled.
	- `primary_hitbox_color`
		- Type: `RGBA HTML color`
		- Allowed values: [`#00000000`, `#FFFFFFFF`]
		- Sets the color for the primary hitbox.
	- `primary_hitbox_selected_color`
		- Type: `RGBA HTML color`
		- Allowed values: [`#00000000`, `#FFFFFFFF`]
		- Sets the primary hitbox color for the entity selected by the camera's pick ray.
	- `render_for_players_only`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Skips rendering hitboxes on non-player entities.
	- `sub_hitbox_color`
		- Type: `RGBA HTML color`
		- Allowed values: [`#00000000`, `#FFFFFFFF`]
		- Sets the sub-hitbox color of multi-part entities (e.g., the Ender Dragon). This setting has no effect on entities without sub-hitboxes.
	- `use_line_thickness`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Draws each hitbox edge as a 3D bar with rectangular faces (quads). Each bar is `line_thickness` blocks wide and deep. When disabled, thin line segments trace the edges as a wireframe.

---

#### `entity_overlay_color`
- Type: `object`
- Configures state-dependent overlay colors for specific entity types. Base entity models and their equipped armor can be configured independently.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `entities`
		- Type: `object`
		- Configures overlay overrides by namespaced entity identifier, such as `minecraft:player`. Entries may be added or removed as needed; entities without an entry use vanilla overlay behavior.
		- Fields:
			- `<entity identifier>`
				- Type: `object`
				- Presence: optional
				- Fallback when omitted: The entity uses vanilla overlay behavior.
				- Configures overlay overrides for the specified entity. The `base` and `armor` objects are independently optional; an empty entity config has no effect.
				- Fields:
					- `base`
						- Type: `object`
						- Presence: optional
						- Fallback when omitted: The entity's base model uses vanilla overlay behavior. `entity_overlay_color.entities.<entity identifier>.armor` can still override armor independently.
						- Configures the entity's base model, excluding armor. Each field is independently optional; an empty `base` object has no effect.
						- Fields:
							- `overlay_color`
								- Type: `RGBA HTML color`
								- Presence: optional
								- Allowed values: [`#00000000`, `#FFFFFFFF`]
								- Fallback when omitted: Uses the vanilla overlay color.
								- Sets the overlay color used when no hurt, death, or on-fire overlay takes precedence.
							- `hurt_color`
								- Type: `RGBA HTML color`
								- Presence: optional
								- Allowed values: [`#00000000`, `#FFFFFFFF`]
								- Fallback when omitted: Uses the vanilla hurt overlay color.
								- Sets the overlay color used when the entity is taking damage or is in an applicable death animation.
							- `on_fire_color`
								- Type: `RGBA HTML color`
								- Presence: optional
								- Allowed values: [`#00000000`, `#FFFFFFFF`]
								- Fallback when omitted: Uses the vanilla on-fire overlay color.
								- Sets the base overlay color used while the entity is on fire and the hurt overlay does not take precedence.
							- `oscillate_on_fire_color`
								- Type: `bool`
								- Presence: optional
								- Allowed values: {`true`, `false`}
								- Fallback when omitted: Uses the vanilla behavior (`true`).
								- Sets whether the green and alpha channels of `entity_overlay_color.entities.<entity identifier>.base.on_fire_color` change over time, in parity with vanilla MCBE. Set this to `false` to keep the configured on-fire color solid.
					- `armor`
						- Type: `object`
						- Presence: optional
						- Fallback when omitted: armor uses the resolved values from `entity_overlay_color.entities.<entity identifier>.base`, or vanilla values when the corresponding `base` fields are also omitted.
						- Configures armor equipped by the entity when rendered in the world. It supports the same optional fields and state behavior as `entity_overlay_color.entities.<entity identifier>.base`. Each supplied field overrides the corresponding resolved `base` value; omitted fields inherit from `base`, then fall back to vanilla values. An empty `armor` object has no additional effect.
						- Fields:
							- `overlay_color`
								- Type: `RGBA HTML color`
								- Presence: optional
								- Allowed values: [`#00000000`, `#FFFFFFFF`]
								- Same as `entity_overlay_color.entities.<entity identifier>.base.overlay_color`, but applies to armor.
							- `hurt_color`
								- Type: `RGBA HTML color`
								- Presence: optional
								- Allowed values: [`#00000000`, `#FFFFFFFF`]
								- Same as `entity_overlay_color.entities.<entity identifier>.base.hurt_color`, but applies to armor.
							- `on_fire_color`
								- Type: `RGBA HTML color`
								- Presence: optional
								- Allowed values: [`#00000000`, `#FFFFFFFF`]
								- Same as `entity_overlay_color.entities.<entity identifier>.base.on_fire_color`, but applies to armor.
							- `oscillate_on_fire_color`
								- Type: `bool`
								- Presence: optional
								- Allowed values: {`true`, `false`}
								- Same as `entity_overlay_color.entities.<entity identifier>.base.oscillate_on_fire_color`, but applies to armor.
	- Below is an example config that changes the player's hurt overlay, lets armor inherit that color, and gives armor a separate solid on-fire color:
	```json
	{
		// ...
		"entity_overlay_color": {
			"enabled": true,
			"entities": {
				"minecraft:player": {
					"base": {
						"hurt_color": "#00FFFF99"
					},
					"armor": {
						"on_fire_color": "#FF8000B3",
						"oscillate_on_fire_color": false
					}
				}
			}
		}
		// ...
	}
	```

---

#### `fast_kbm_input`
- Type: `bool`
- Allowed values: {`true`, `false`}
- Preserves available keyboard and mouse button transitions between frames, helping prevent quick presses and releases from being skipped at low frame rates. While the window remains focused, available mouse movement, button, and scroll readings are processed individually in order. This alternative input processing system only updates keyboard and mouse input and ignores other kinds of input, such as gamepad or touch. This feature does not support mouse-to-touch emulation, Windows ClickLock, Windows wheel-direction inversion, or the absolute-movement fallback for remote sessions.

---

#### `first_person_model_matrix`
- Type: `object`
- Applies separate translation, rotation, and scale transforms to first-person held items and the fire overlay. Each transform is applied in translation -> rotation -> scale order. Rotation values are specified in degrees and applied in x -> y -> z order.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `base`
		- Type: `object`
		- Adjusts the first-person held item and hand transforms.
		- Fields:
			- `translation`
				- Type: `Vec3`
				- Allowed values: (`-∞`, `+∞`) for each component
				- Applies an additive translation. Values are specified as `{x, y, z}` offsets.
			- `rotation`
				- Type: `Vec3`
				- Allowed values: (`-∞`, `+∞`) for each component
				- Applies an additive rotation. Values are specified in degrees as `{x, y, z}` Euler angles.
			- `scale`
				- Type: `Vec3`
				- Allowed values: (`-∞`, `+∞`) for each component
				- Applies `{x, y, z}` scale factors. `{1.0, 1.0, 1.0}` preserves the original size. Negative values may mirror the model, but can cause rendering artifacts such as inverted or backface-culled geometry.
	- `fire`
		- Type: `object`
		- Adjusts the first-person flames displayed while the player is on fire.
		- Fields:
			- `translation`
				- Type: `Vec3`
				- Allowed values: (`-∞`, `+∞`) for each component
				- Applies an additive translation to the fire overlay. Values are specified as `{x, y, z}` offsets.
			- `rotation`
				- Type: `Vec3`
				- Allowed values: (`-∞`, `+∞`) for each component
				- Applies an additive rotation to the fire overlay. Values are specified in degrees as `{x, y, z}` Euler angles.
			- `scale`
				- Type: `Vec3`
				- Allowed values: (`-∞`, `+∞`) for each component
				- Applies `{x, y, z}` scale factors to the fire overlay. `{1.0, 1.0, 1.0}` preserves the original size. Negative values may mirror the flames, but can cause rendering artifacts such as inverted or backface-culled geometry.
	- `show_debug_editor`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Shows an in-game editor with separate `Base` and `Fire` tabs for adjusting translation, rotation, and scale at runtime. Each tab has independent reset controls.

---

#### `fog_options`
- Type: `object`
- Controls fog render distance by applying multipliers to the base fog distance. Higher values push fog farther from the camera, and vice versa. Setting very large multipliers effectively disables fog.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `base_overworld_distance_multiplier`
		- Type: `float`
		- Allowed values: [`0.0`, `+∞`)
		- Multiplies the base fog distance in the Overworld dimension when the camera is not submerged (not in water, lava, or powder snow).
	- `base_nether_distance_multiplier`
		- Type: `float`
		- Allowed values: [`0.0`, `+∞`)
		- Multiplies the base fog distance in the Nether dimension when the camera is not submerged (not in water, lava, or powder snow).
	- `base_end_distance_multiplier`
		- Type: `float`
		- Allowed values: [`0.0`, `+∞`)
		- Multiplies the base fog distance in the End dimension when the camera is not submerged (not in water, lava, or powder snow).
	- `water_distance_multiplier`
		- Type: `float`
		- Allowed values: [`0.0`, `+∞`)
		- Multiplies the fog distance when the camera is submerged in water.
	- `lava_distance_multiplier`
		- Type: `float`
		- Allowed values: [`0.0`, `+∞`)
		- Multiplies the fog distance when the camera is submerged in lava.
	- `powder_snow_distance_multiplier`
		- Type: `float`
		- Allowed values: [`0.0`, `+∞`)
		- Multiplies the fog distance when the camera is submerged in powder snow.

---

#### `force_crafting_tab`
- Type: `object`
- Forces the crafting tab to always default to a configured index. This is only applicable to the inventory and the crafting table UIs. This feature is also advantageous because the cached tab index is not differentiable between different containers, and always (frustratingly) resets to the expanded view upon rejoining a game.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `crafting_table_show_all_recipes`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Controls the recipe filter for the crafting table UI. When enabled, all recipes are shown; when disabled, only currently craftable recipes are shown.
	- `crafting_table_tab_index`
		- Type: `int`
		- Allowed values: [`1`, `3`]
		- The tab index for the crafting table UI. A tab index of `1` is the minimized view that doesn't show recipes, `2` is the inventory + recipe view, and `3` is the creative menu, which is only applicable in the creative gamemode.
	- `inventory_show_all_recipes`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Controls the recipe filter for the inventory UI. When enabled, all recipes are shown; when disabled, only currently craftable recipes are shown.
	- `inventory_tab_index`
		- Type: `int`
		- Allowed values: [`1`, `3`]
		- The tab index for the inventory UI.

---

#### `force_time_of_day`
- Type: `int`
- Allowed values: [`0`, `23999`]
- Overrides the world's time of day. A tick value of 0 represents sunrise, 6000 for noon, 12000 for sunset, and 18000 for midnight. A total day in Minecraft is 24000 ticks, or 20 real-life minutes.

---

#### `freelook`
- Type: `object`
- Detaches the camera orbit from the local player's look direction. When `freelook.enabled` is `true`, holding down the configured `freelook.key` activates this feature.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `key`
		- Type: `int`
		- Allowed values: see [Key Codes](#key-codes) for a list of enumerated values.
		- The key code used to activate the feature. This feature is active only while the configured key is held.
	- `change_perspective`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- When `true`, the camera perspective switches to `freelook.perspective` while active, and restores the original perspective when deactivated.
	- `perspective`
		- Type: `int`
		- Allowed values: see [Camera Perspectives](#camera-perspectives) for a list of enumerated values.
		- Selects which camera perspective will be used when `freelook.change_perspective` is `true`.

---

#### `full_enchanting_tooltips`

- Type: `object`
- Lists every enchantment provided for an enchanting-table option instead of showing only the first enchantment. Applies to option tooltips and selected-option text. Enchantment names use fixed English text, and translation keys are not supported.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `level_format`
		- Type: `int`
		- Allowed values: see [Enchantment Level Formats](#enchantment-level-formats) for a list of enumerated values.
		- Selects how enchantment levels are displayed. Out-of-range integers are clamped to [`0`, `2`].
	- `include_single_level_tiers`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Includes the level for single-level enchantments such as `Mending`, using the selected `level_format` (e.g., `Mending 1` or `Mending I`). When `false`, these levels are omitted in every format mode.

---

#### `gui_scale`
- Type: `object`
- Overrides the vanilla `GUI Scale Modifier` setting, with added flexibility.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `disable_adaptive_scaling`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Disables the automatic GUI scaling mechanism when the MCBE window resizes. When this setting is off, any active GUI scale will be overwritten by the result of the vanilla adaptive scaling algorithm.
	- `scale_factor`
		- Type: `float`
		- Allowed values: [`1.0`, `8.0`]
		- The factor to scale the GUI by. Vanilla scale values are {`1.0`, `2.0`, `3.0`, `4.0`, `5.0`, `6.0`, `7.0`, `8.0`}. Any scale that isn't precisely one of these values is subject to 'pixel stepping', where some source pixels are mapped to one screen pixel while others are mapped to two or more, producing an uneven, jagged appearance. This occurs because MCBE's UI scaling is nearest-neighbor (no anti-aliasing), so non-integer scale factors cause irregular pixel sizes.

---

#### `inventory_hotkeys`
- Type: `object`
- Allows moving, swapping, and adding items within and between containers by hovering over a slot and pressing a single key. Additionally, this feature also applies when hovering over enchantment options. The inspiration for this feature comes from MCJE, in which hovering over a container slot and pressing one of the hotbar slot keys will swap the item stack in the hovered slot with the item stack in the respective hotbar slot. This implementation differs from MCJE in that item stacks of the same item type are added instead of swapped, where applicable. When enabled, it replaces the vanilla inventory behavior for hotbar slot keys while a container screen is open.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `drop_hotbar_selected_stack_key`
		- Type: `int`
		- Allowed values: see [Key Codes](#key-codes) for a list of enumerated values.
		- The key code used to drop the entire hovered item stack while in HUD. This provides a more accessible alternative to the vanilla control + `Drop Item` key combination by allowing the action to be performed with a single key press.
	- `drop_hovered_stack_key`
		- Type: `int`
		- Allowed values: see [Key Codes](#key-codes) for a list of enumerated values.
		- The key code used to drop the entire hovered item stack while in a container screen. This is also beneficial for the same reasons as `inventory_hotkeys.drop_hotbar_selected_stack_key`.
	- `flying_inventory_item_anim`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the 'flying item' animation when an item stack is being swapped. This is the same animation that plays in vanilla MCBE when an item stack is shift-clicked into another slot. Disabling this animation means that the swap appears 'instant'. This setting has no effect while `ui_options.disable_flying_inventory_item_anim` is enabled.

---

#### `item_display`
- Type: `object`
- Displays the local player's equipped items in the HUD.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `armor`
		- Type: `object`
		- Controls the display for items equipped the local player's armor slots.
		- Fields:
			- `enabled`
				- Type: `bool`
				- Allowed values: {`true`, `false`}
				- Toggles the parent object.
			- `screen_anchor`
				- Type: `int`
				- Allowed values: see [Anchor Points](#anchor-points) for a list of enumerated values.
				- Selects which screen anchor point the armor display will be aligned to.
			- `screen_anchor_offset`
				- Type: `vec2`
				- Allowed values: (`-∞`, `+∞`) for each component
				- Adjusts the position of the armor display relative to the chosen `item_display.armor.screen_anchor`, measured in raw screen pixels. Positive X moves right, negative X moves left; positive Y moves down, negative Y moves up.
			- `content_anchor`
				- Type: `int`
				- Allowed values: see [Anchor Points](#anchor-points) for a list of enumerated values.
				- Defines which anchor point on the armor display's bounding box is aligned to `item_display.armor.screen_anchor`.
			- `render_outside_hud`
				- Type: `bool`
				- Allowed values: {`true`, `false`}
				- When `true`, the armor display renders even when the active UI screen is not the HUD screen. When `false`, the armor display only renders when the active screen is the HUD screen.
			- `always_render_topmost`
				- Type: `bool`
				- Allowed values: {`true`, `false`}
				- When `true`, the armor display is always rendered on top of the vanilla UI. When `false`, the armor display may render behind the vanilla UI in some game states.
			- `item_scale`
				- Type: `float`
				- Allowed values: [`0.0`, `+∞`)
				- Sets the scale of each rendered armor item. A scale of `1.0` corresponds to the vanilla 16 * 16 pixel item icon size.
			- `item_spacing`
				- Type: `float`
				- Allowed values: (`-∞`, `+∞`)
				- Sets the spacing, in raw screen pixels, between each rendered armor item.
			- `align_vertically`
				- Type: `bool`
				- Allowed values: {`true`, `false`}
				- When `true`, armor items are arranged vertically. When `false`, armor items are arranged horizontally.
			- `durability`
				- Type: `object`
				- Controls armor durability indicators.
				- Fields:
					- `enabled`
						- Type: `bool`
						- Allowed values: {`true`, `false`}
						- Toggles the parent object.
					- `text`
						- Type: `object`
						- Controls the armor durability text.
						- Fields:
							- `enabled`
								- Type: `bool`
								- Allowed values: {`true`, `false`}
								- Toggles the parent object.
							- `item_anchor`
								- Type: `int`
								- Allowed values: see [Anchor Points](#anchor-points) for a list of enumerated values.
								- Selects which anchor point on the armor item the durability text will be positioned relative to.
							- `text_anchor`
								- Type: `int`
								- Allowed values: see [Anchor Points](#anchor-points) for a list of enumerated values.
								- Defines which anchor point on the durability text's bounding box is aligned to `item_display.armor.durability.text.item_anchor`.
							- `offset`
								- Type: `vec2`
								- Allowed values: (`-∞`, `+∞`) for each component
								- Adjusts the position of the durability text relative to the chosen `item_display.armor.durability.text.item_anchor`, measured in raw screen pixels. Positive X moves right, negative X moves left; positive Y moves down, negative Y moves up.
							- `size`
								- Type: `float`
								- Allowed values: [`0.0`, `+∞`)
								- Sets the size, in raw screen pixels, of the durability text.
							- `show_total`
								- Type: `bool`
								- Allowed values: {`true`, `false`}
								- When `true`, durability is displayed as `current / max`. When `false`, only the current durability value is displayed.
							- `low_color`
							  - Type: `RGBA HTML color`
							  - Allowed values: [`#00000000`, `#FFFFFFFF`]
							  - Sets the durability text color used at 0% durability. The final text color is interpolated between `item_display.armor.durability.text.low_color` and `item_display.armor.durability.text.high_color` by durability percentage, using HSV hue interpolation.
						  - `high_color`
							  - Type: `RGBA HTML color`
							  - Allowed values: [`#00000000`, `#FFFFFFFF`]
							  - Sets the durability text color used at 100% durability.
							- `shadow`
								- Type: `bool`
								- Allowed values: {`true`, `false`}
								- Enables a shadow effect for the durability text.
							- `shadow_offset`
								- Type: `vec2`
								- Allowed values: (`-∞`, `+∞`) for each component
								- Sets the offset of the durability text shadow relative to the text positioning. Positive X moves right, negative X moves left; positive Y moves down, negative Y moves up. This setting is only applicable if `item_display.armor.durability.text.shadow` is enabled.
							- `shadow_color`
								- Type: `RGBA HTML color`
								- Allowed values: [`#00000000`, `#FFFFFFFF`]
								- Sets the color for the durability text shadow. This setting is only applicable if `item_display.armor.durability.text.shadow` is enabled.
					- `bar`
						- Type: `object`
						- Controls the armor durability bar.
						- Fields:
							- `enabled`
								- Type: `bool`
								- Allowed values: {`true`, `false`}
								- Toggles the parent object.
							- `item_anchor`
								- Type: `int`
								- Allowed values: see [Anchor Points](#anchor-points) for a list of enumerated values.
								- Selects which anchor point on the armor item the durability bar will be positioned relative to.
							- `bar_anchor`
								- Type: `int`
								- Allowed values: see [Anchor Points](#anchor-points) for a list of enumerated values.
								- Defines which anchor point on the durability bar's bounding box is aligned to `item_display.armor.durability.bar.item_anchor`.
							- `offset`
								- Type: `vec2`
								- Allowed values: (`-∞`, `+∞`) for each component
								- Adjusts the position of the durability bar relative to the chosen `item_display.armor.durability.bar.item_anchor`, measured in raw screen pixels. Positive X moves right, negative X moves left; positive Y moves down, negative Y moves up.
							- `size`
								- Type: `vec2`
								- Allowed values: [`0.0`, `+∞`) for each component
								- Sets the width and height, in raw screen pixels, of the durability bar fill.
							- `background_extra_height`
								- Type: `float`
								- Allowed values: [`0.0`, `+∞`)
								- Adds extra height to the durability bar background below the bar fill.
							- `background_color`
								- Type: `RGBA HTML color`
								- Allowed values: [`#00000000`, `#FFFFFFFF`]
								- Sets the color for the durability bar background.
						  	- `low_color`
						  		- Type: `RGBA HTML color`
						  		- Allowed values: [`#00000000`, `#FFFFFFFF`]
						  		- Sets the durability bar color used at 0% durability. The final bar color is interpolated between `item_display.armor.durability.bar.low_color` and `item_display.armor.durability.bar.high_color` by durability percentage, using HSV hue interpolation.
						  	- `high_color`
						  		- Type: `RGBA HTML color`
						  		- Allowed values: [`#00000000`, `#FFFFFFFF`]
						  		- Sets the durability bar color used at 100% durability.

---

#### `legacy_ui`
- Type: `object`
- Overrides specific Ore UI screens with their legacy, JSON UI equivalents. Legacy screens generally load faster and are configurable via resource packs.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `settings_screen`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Overrides the Ore UI settings screens (accessibility, audio, and video settings) with their legacy JSON-based equivalents.
	- `disconnect_screen`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Overrides the Ore UI disconnect screen with the legacy JSON-based screen.
	- `play_and_create_world_screens`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Overrides the Ore UI play and create world screens with the legacy JSON-based screens.

---

#### `lighting_options`
- Type: `object`
- Various options to change terrain lighting.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `brightness`
		- Type: `float`
		- Allowed values: [`0.0`, `+∞`)
		- Sets the brightness applied to the terrain texture. This setting binds diectly to the vanilla `Brightness` slider setting, but is uncapped. Setting arbitrarily high values, e.g. `100.0` can mimic a traditional 'full-bright' mode.
	- `night_vision`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles whether the `lighting_options.night_vision_scale` setting applies.
	- `night_vision_scale`
		- Type: `bool`
		- Allowed values: [`0.0`, `1.0`]
		- The normalized scale by which the terrain texture should apply the visibility boost used by the night vision effect. This differs from the `lighting_options.brightness` setting in that it more closely respects the shading of the current environment.
	- `overworld_sunrise_color`
		- Type: `RGBA HTML color`
		- Allowed values: [`#00000000`, `#FFFFFFFF`]
		- Sets the color of the overworld sunrise on the terrain light texture. This color is less pronounced when higher brightness/night vision values are set.

---

#### `mention_sound`
- Type: `object`
- Plays a configurable sound when an incoming chat message mentions the signed-in player's display name or one of the configured additional triggers. Chat formatting codes are ignored when checking for mentions.
- Fields:
	- `enabled`
    	- Type: `bool`
    	- Allowed values: {`true`, `false`}
    	- Toggles the parent object.
	- `sound_identifier`
    	- Type: `string`
		- Allowed values: *any sound event identifier defined by an active resource pack*
    	- Sets the sound to play when a mention is detected. This should be the name of a sound event defined in `.\sounds\sound_definitions.json` of an active resource pack (such as the vanilla one). The same sound identifier can also be tested via the vanilla `/playsound` command.
	- `volume`
    	- Type: `float`
		- Allowed values: [`0.0`, `+∞`)
    	- Sets the mention sound volume.
	- `pitch`
    	- Type: `float`
		- Allowed values: [`0.0`, `+∞`)
    	- Sets the mention sound pitch.
	- `require_at_symbol`
    	- Type: `bool`
    	- Allowed values: {`true`, `false`}
		- When `true`, the player's display name only triggers the sound when mentioned with an `@` prefix, such as `@username`. Names consisting entirely of digits, or containing characters other than ASCII letters, digits, or `()-.:?_`, require double quotes after `@`, such as `@"Player Name"` or `@"1234"`. Mentions can appear anywhere in the message and must end at the end of the message or before a character other than an ASCII letter or digit, so `"@username"`, `@username,`, and `(@username)` are recognized. Matching is case-insensitive. When `false`, the player's display name may also trigger the sound as a standalone space-delimited word.
	- `additional_triggers`
		- Type: `array` of `string`
		- Allowed values: *any non-empty string*
		- Adds extra case-insensitive mention triggers. Triggers beginning with `@`, such as `@here`, use the same boundary rule as player mentions. Other triggers match as standalone space-delimited words. Empty triggers are ignored.

---

#### `movement_options`
- Type: `object`
- Various options to control player movement.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `toggle_sprint`
		- Type: `object`
		- Automatically enables the sprint state without the end user having to press the sprint key.
		- Fields:
			- `enabled`
				- Type: `bool`
				- Allowed values: {`true`, `false`}
				- Toggles the parent object.
			- `key`
				- Type: `int`
				- Allowed values: see [Key Codes](#key-codes) for a list of enumerated values.
				- The key code used to activate the feature. Pressing the configured key toggles this feature on or off.
			- `is_default_active`
				- Type: `bool`
				- Allowed values: {`true`, `false`}
				- When `true`, the sprint state is active by default (without requiring a key press). When `false`, it starts disabled by default.

---

#### `name_tag_options`
- Type: `object`
- A highly customizable from-scratch reimplementation of entity name tag rendering.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `background_color`
		- Type: `RGBA HTML color`
		- Allowed values: [`#00000000`, `#FFFFFFFF`]
		- Sets the color for the nameplate.
	- `background_darken_color`
		- Type: `RGBA HTML color`
		- Allowed values: [`#00000000`, `#FFFFFFFF`]
		- Sets the color for the 'darkened' nameplate. 'Darken' in the context of name tags refers to when the entity is sneaking, as the vanilla name tag is visually darkened in this scenario.
	- `billboard_rotation_fix`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Fixes billboarding calculations so name tags properly face the camera. In vanilla MCBE, name tags can appear skewed near the edges of the view frustum because their camera-facing rotation is affected by view-dependent distortion from effects such as FOV changes and view bobbing.
	- `render_for_local_player`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Enables name tag rendering for the local player.
	- `local_pos_offset`
		- Type: `vec2`
		- Allowed values: (`-∞`, `+∞`) for each component
		- Applies a local offset to the name tag in *screen-space* relative to the camera orientation. Positive X moves the tag right (perpendicular to the camera's view direction), and positive Y moves it upward in the camera's local space.
	- `scale`
		- Type: `float`
		- Allowed values: [`0.0`, `4.0`]
		- Applies a uniform scale factor to the name tag.
	- `text_color`
		- Type: `RGBA HTML color`
		- Allowed values: [`#00000000`, `#FFFFFFFF`]
		- Sets the color for the name tag text. Only the alpha channel of this setting is applied when the text is color coded via `§`. Inversely, the RGB component of the text color is always superceded by whatever the active color code is, if applicable.
	- `text_darken_color`
		- Type: `RGBA HTML color`
		- Allowed values: [`#00000000`, `#FFFFFFFF`]
		- Sets the color for the darkened name tag text. The same preconditions as `name_tag_options.text_color` apply for this setting.
	- `text_shadow`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Enables a shadow effect for the name tag text.
	- `text_shadow_color`
		- Type: `RGBA HTML color`
		- Allowed values: [`#00000000`, `#FFFFFFFF`]
		- Sets the color for the text shadow. This color is always applied, regardless of color format specifiers (e.g. `§a`). This setting is only applicable if `name_tag_options.text_shadow` is enabled.
	- `text_shadow_darken_color`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Sets the color for the text shadow when the name tag is darkened. This color is always applied, regardless of color format specifiers (e.g. `§a`). This setting is only applicable if `name_tag_options.text_shadow` is enabled.
	- `text_shadow_offset`
		- Type: `vec2`
		- Allowed values: (`-∞`, `+∞`) for each component
		- Offsets the text shadow relative to the text positioning. Positive X moves right, negative X moves left; positive Y moves down, negative Y moves up. This setting is only applicable if `name_tag_options.text_shadow` is enabled.
	- `world_pos_offset_y`
		- Type: `float`
		- Allowed values: (`-∞`, `+∞`)
		- Offsets the name tag world position along the Y axis. Positive Y moves up, negative Y moves down.

---

#### `override_game_sensitivity`
- Type: `object`
- Overrides MCBE's in-game sensitivity, allowing finer-grained control beyond the vanilla `Camera Sensitivity` slider setting.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `scale_to_window_size_x`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Scales the in-game sensitivity in linear proportion to the x dimension of the MCBE window size. The 'default' window size is fullscreen, i.e. the monitor size. For example, if you have both `override_game_sensitivity.scale_to_window_size_x` and `override_game_sensitivity.scale_to_window_size_y` enabled, and are playing on a 1920 x 1080 monitor, shrinking your window dimensions to 1920/2 x 1080/2 = 960 x 540 will halve your in-game sensitivity.
	- `scale_to_window_size_y`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Scales the in-game sensitivity in linear proportion to the y dimension of the MCBE window size. The same logic as `override_game_sensitivity.scale_to_window_size_x` applies, but for the y dimension.
	- `value`
		- Type: `float`
		- Allowed values: [`0.0`, `+∞`)
		- The raw in-game sensitivity value to be overridden. This value has the same units as the vanilla sensitivity slider. This field and the vanilla slider write to the same value-last write wins. If you adjust the vanilla slider, it overwrites this field (the override stops applying) until you set value again, either by re-injecting, or executing `.config reload`.
	- `weighted_scale_multiplier`
		- Type: `Vec2`
		- Allowed values: (`-∞`, `+∞`) for each component
		- The relative weighting of the raw camera turn delta per axis. Increasing one component biases the turn toward that axis and can make the other axis feel proportionally slower.

---

#### `particle_options`
- Type: `object`
- Controls particle rendering globally and on a per-particle basis. Particle emitters can be prevented from rendering beyond a configured distance from the camera, or disabled entirely.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `base_emitter_block_render_distance`
		- Type: `int`
		- Allowed values: [`0`, `+∞`)
		- Sets the default maximum render distance, in blocks, between the camera and a particle emitter's world position. This value is used for particles that do not define `particle_options.particles.<particle identifier>.emitter_block_render_distance`.
	- `disable_all_rendering`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Disables all particle rendering. When enabled, this setting overrides all entries in `particle_options.particles`.
	- `particles`
		- Type: `object`
		- Configures rendering overrides for individual particle identifiers. Entries may be added or removed as needed; particles without an entry use the settings inherited from the parent object. Particle identifiers can be found in the particle JSON files within the `.\particles\` folder of the an active resource pack (such as the vanilla one). Most particles can be previewed with the vanilla `/particle` command, although some require context-dependent data that the command does not provide.
		- Fields:
			- `<particle identifier>`
				- Type: `object`
				- Presence: optional
				- Fallback when omitted: Subject to `particle_options.disable_all_rendering`, the particle uses `particle_options.base_emitter_block_render_distance` and is not individually disabled.
				- Configures rendering overrides for the specified particle. Its two fields are independently optional; an empty override object has no effect.
				- Fields:
					- `emitter_block_render_distance`
						- Type: `int`
						- Presence: optional
						- Allowed values: [`0`, `+∞`)
						- Fallback when omitted: Uses `particle_options.base_emitter_block_render_distance`.
						- Overrides `particle_options.base_emitter_block_render_distance` for this particle.
					- `disable_rendering`
						- Type: `bool`
						- Presence: optional
						- Allowed values: {`true`, `false`}
						- Fallback when omitted: `false`.
						- Disables rendering for this particle.
	- Below is an example config that limits critical-hit particles and block destruction particles to 32 blocks, while completely disabling the mob spell particle:
	```json
	{
		// ...
		"particle_options": {
			"base_emitter_block_render_distance": 64,
			"disable_all_rendering": false,
			"enabled": true,
			"particles": {
				"minecraft:basic_crit_particle": {
					"emitter_block_render_distance": 32
				},
				"minecraft:block_destruct": {
					"emitter_block_render_distance": 32
				},
				"minecraft:mobspell_emitter": {
					"disable_rendering": true
				}
			}
		}
		// ...
	}
	```

---

#### `perspective_fov`
- Type: `object`
- Controls the camera field of view (FOV) independently for each perspective. This allows fine-tuning the perceived zoom or spatial distortion when switching between first-person and third-person views. The valid range matches the vanilla `FOV` slider setting, typically `30.0` - `110.0` degrees.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `first_person`
		- Type: `float`
		- Allowed values: *dynamic*; see object description.
		- Sets the FOV used while in first-person view.
	- `third_person_back`
		- Type: `float`
		- Allowed values: *dynamic*; see object description.
		- Sets the FOV used while in third-person back view.
	- `third_person_front`
		- Type: `float`
		- Allowed values: *dynamic*; see object description.
		- Sets the FOV used while in third-person front view.

---

#### `saturation_display`
- Type: `object`
- Displays the local player's saturation attribute value in the HUD. The display text has precision up to 2 decimal places.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `render_outside_hud`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- When `true`, the display renders even when the active UI screen is not the HUD screen (for example, while a container screen is open). When `false`, the display only renders when the active screen is the HUD screen.
	- `always_render_topmost`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- When `true`, the display is always rendered on top of the vanilla UI. When `false`, the display may render behind the vanilla UI in some game states.
	- `screen_anchor`
		- Type: `int`
		- Allowed values: see [Anchor Points](#anchor-points) for a list of enumerated values.
		- Selects which screen anchor point the display will be aligned to.
	- `screen_anchor_offset`
		- Type: `vec2`
		- Allowed values: (`-∞`, `+∞`) for each component
		- Adjusts the position of the display relative to the chosen `saturation_display.screen_anchor`, measured in raw screen pixels. Positive X moves right, negative X moves left; positive Y moves down, negative Y moves up.
	- `content_anchor`
		- Type: `int`
		- Allowed values: see [Anchor Points](#anchor-points) for a list of enumerated values.
		- Defines which anchor point on the display's bounding box is aligned to `saturation_display.screen_anchor`. By default, the display is rendered from its top-left corner.
	- `text_color`
		- Type: `RGBA HTML color`
		- Allowed values: [`#00000000`, `#FFFFFFFF`]
		- Sets the color for the display text.
	- `text_shadow`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Enables a shadow effect for the display text.
	- `text_shadow_color`
		- Type: `RGBA HTML color`
		- Allowed values: [`#00000000`, `#FFFFFFFF`]
		- Sets the color for the text shadow. This setting is only applicable if `saturation_display.text_shadow` is enabled.
	- `text_shadow_offset`
		- Type: `vec2`
		- Allowed values: (`-∞`, `+∞`) for each component
		- Sets offset of the text shadow relative to the text positioning. Positive X moves right, negative X moves left; positive Y moves down, negative Y moves up. This setting is only applicable if `saturation_display.text_shadow` is enabled.
	- `text_size`
		- Type: `float`
		- Allowed values: [`0.0`, `+∞`)
		- Sets the size, in raw screen pixels, of the display text.

---

#### `screen_anims_fix`
- Type: `bool`
- Allowed values: {`true`, `false`}
- Changes the behavior of the main menu panorama and splash text to keep animating even when the vanilla `Screen Animations` setting is off.

---

#### `shader_material_sideloader`

- Type: `bool`
- Allowed values: {`true`, `false`}
- Loads custom `*.material.bin` shader material files from the `.\shader_materials\` folder. When enabled, this folder is created automatically if it does not already exist. Files in this folder override the corresponding shader materials loaded by MCBE.

---

#### `skin_sideloader`
- Type: `object`
- Overrides the skin texture, player model, and cape sent to the server on login. Custom assets are loaded from the `.\skin_assets\` folder in the mod directory. When enabled, this folder is created automatically if it does not already exist. Sideloading through the in-game skin selection interface is unsupported.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `cape_file_name`
		- Type: `string`
		- Allowed values: *any valid `.png` file name*
		- Specifies the cape texture file name within the `.\skin_assets\` folder. The standard supported texture dimension is `64x32`. Higher-resolution `2:1` textures are also accepted, including `128x64`, `256x128`, `512x256`, `1024x512`, and `2048x1024`, although these extended dimensions may not be accepted by all servers. Example: `my_cape.png`.
	- `custom_geometry`
		- Type: `object`
		- Uses a Bedrock geometry file with the sideloaded skin PNG when `load_skin` is enabled. If either asset cannot be loaded or the player model cannot be selected, the equipped skin is kept for that login. The cape loads independently.
		- Fields:
			- `enabled`
				- Type: `bool`
				- Allowed values: {`true`, `false`}
				- Toggles the parent object.
			- `file_name`
				- Type: `string`
				- Allowed values: *a path to a file containing Bedrock geometry JSON*
				- Relative paths such as `player.geo.json` are resolved from `.\skin_assets\`. Supports modern `minecraft:geometry` arrays and legacy files with top-level `geometry.*` definitions. See Microsoft Learn's [modern geometry schema (v1.12.0)](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/visualreference/geometry.v1.12.0?view=minecraft-bedrock-stable) and [legacy geometry schema (v1.8.0)](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/visualreference/geometry.v1.8.0?view=minecraft-bedrock-stable).
			- `identifier`
				- Type: `string`
				- Allowed values: *a `geometry.<name>` identifier declared exactly once in the file*
				- When custom geometry is enabled, set this to the player model's exact identifier, such as `geometry.my_player`.
	- `is_slim_arm`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Selects the built-in slim (Alex) model with 3-pixel-wide arms (`true`) or the classic (Steve) model with 4-pixel-wide arms (`false`). When `custom_geometry` is enabled, this setting is ignored and selected model instead defines the arm style.
	- `load_cape`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Enables loading and applying the custom cape file on login.
	- `load_skin`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Enables loading and applying the custom skin file on login.
	- `show_cape_texture_on_elytra`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Controls whether the cape texture is displayed on the elytra when equipped. When disabled, the dedicated elytra texture is shown instead. This setting should be disabled if the cape texture does not include an elytra part.
	- `skin_file_name`
		- Type: `string`
		- Allowed values: *any valid `.png` file name*
		- Specifies the skin texture file name within the `.\skin_assets\` folder. Standard supported texture dimensions are `64x32`, `64x64`, and `128x128`. Higher-resolution square textures are also accepted, including `256x256`, `512x512`, `1024x1024`, and `2048x2048`, although these extended dimensions may not be accepted by all servers. Example: `my_skin.png`.

---

#### `sky_color`
- Type: `object`
- Overrides the sky color for different dimensions.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `nether`
		- Type: `RGBA HTML color`
		- Allowed values: [`#00000000`, `#FFFFFFFF`]
		- Sets the sky color for the Nether dimension.
	- `overworld`
		- Type: `RGBA HTML color`
		- Allowed values: [`#00000000`, `#FFFFFFFF`]
		- Sets the sky color for the Overworld dimension.
	- `overworld_is_brightness_dependent`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- When enabled, `sky_color.overworld` is modulated by the time of day: darker at night, brighter during the day. This matches vanilla behavior.
	- `the_end`
		- Type: `RGBA HTML color`
		- Allowed values: [`#00000000`, `#FFFFFFFF`]
		- Sets the sky color for The End dimension.

---

#### `snaplook`
- Type: `object`
- Temporarily switches the camera to a configured perspective. If freelook is active, freelook takes precedence over snaplook.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `key`
		- Type: `int`
		- Allowed values: see [Key Codes](#key-codes) for a list of enumerated values.
		- The key code used to activate the feature. This feature is active only while the configured key is held.
	- `perspective`
		- Type: `int`
		- Allowed values: see [Camera Perspectives](#camera-perspectives) for a list of enumerated values.
		- Selects which camera perspective will be used.

---

#### `theme_accent_color`
- Type: `RGBA HTML color`
- Allowed values: [`#00000000`, `#FFFFFFFF`]
- Sets the accent color used by VT in chat messages. Currently, a translucent alpha channel is not supported. This color is also accessible via the formatting code `§x`.

---

#### `ui_options`
- Type: `object`
- Configures UI visuals and rendering behavior.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `disable_item_pickup_anim`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Disables the item pickup animation applied to inventory slot icons when their stack counts change. This is a strictly visual change and does not affect the item stack itself.
	- `disable_flying_inventory_item_anim`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Disables the 'flying item' animation when item stacks are moved between container slots, such as when shift-clicking an item stack or using an inventory hotkey. Destination slot icons appear immediately instead of waiting for the animation to finish. This is a strictly visual change and does not affect how or when the item stack is moved.
	- `disable_hud_vignette`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Disables the vignette rendered around the edges of the HUD.
	- `disable_hotbar_item_cooldown_overlay`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Disables the visual cooldown overlay rendered on relevant hotbar items, such as ender pearls or chorus fruit. This is a strictly visual change and does not remove the item cooldown itself.
	- `paper_doll`
		- Type: `object`
		- Configures the HUD paper doll.
		- Fields:
			- `enabled`
				- Type: `bool`
				- Allowed values: {`true`, `false`}
				- Toggles the parent object.
			- `always_show`
				- Type: `bool`
				- Allowed values: {`true`, `false`}
				- Forces the paper doll to remain visible, provided that the vanilla `Hide Paper Doll` setting is disabled. In vanilla MCBE, the paper doll may appear only under certain conditions, such as while sneaking or for 1 second after the player stops sneaking; this setting bypasses those temporary visibility rules.
			- `screen_anchor`
				- Type: `int`
				- Allowed values: see [Anchor Points](#anchor-points) for a list of enumerated values.
				- Selects which screen anchor point the paper doll will be aligned to.
			- `screen_anchor_offset`
				- Type: `vec2`
				- Allowed values: (`-∞`, `+∞`) for each component
				- Adjusts the position of the paper doll relative to the chosen `ui_options.paper_doll.screen_anchor`, measured in raw screen pixels. Positive X moves right, negative X moves left; positive Y moves down, negative Y moves up.
			- `content_anchor`
				- Type: `int`
				- Allowed values: see [Anchor Points](#anchor-points) for a list of enumerated values.
				- Defines which anchor point on the paper doll's bounding box is aligned to `ui_options.paper_doll.screen_anchor`.
			- `scale`
				- Type: `float`
				- Allowed values: (`-∞`, `+∞`)
				- Applies a uniform scale factor to the paper doll. A scale of `1.0` preserves its vanilla size.
			- `y_rotation`
				- Type: `float`
				- Allowed values: [`-180.0`, `180.0`)
				- Sets the paper doll's rotation, in degrees, about its vertical axis. The vanilla rotation is `-22.5` degrees.

---

#### `use_xbox_profile_pictures`
- Type: `bool`
- Allowed values: {`true`, `false`}
- Uses Xbox Live profile pictures ('gamerpics') in place of the default Marketplace/Persona-generated headshots. Images are fetched in batches, downloaded at the game's 64×64 profile-picture size, and saved in `%LOCALAPPDATA%\Temp\Minecraft Bedrock\minecraftpe\XblProfileCache\`. Existing cache files are reused across DLL reloads. World player list images are refreshed when downloaded files become available in both JSON UI and Ore UI screens. Fetching requires an available signed-in Xbox user. Requests are paced and retried after Xbox rate limits; the feature can therefore take time to fill images in the world player list when many players join at once.

---

#### `world_interact_options`
- Type: `object`
- Sets independent minimum intervals between attack and interact presses while the player has input control in the world. These intervals do not apply when that control is released (such as when a container screen is open). Presses received too soon are ignored until released and do not extend the interval. Continuous actions from an accepted hold retain their normal behavior.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `min_attack_interval_ms`
		- Type: `int`
		- Allowed values: [`0`, `+∞`)
		- Sets the minimum time in milliseconds between accepted attack presses.
	- `min_interact_interval_ms`
		- Type: `int`
		- Allowed values: [`0`, `+∞`)
		- Sets the minimum time in milliseconds between accepted interact presses, including using items and interacting with blocks or entities.

---

#### `zoom`
- Type: `object`
- Dynamically sets the camera FOV to zoom in farther-away objects.
- Fields:
	- `enabled`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles the parent object.
	- `key`
		- Type: `int`
		- Allowed values: see [Key Codes](#key-codes) for a list of enumerated values.
		- The key code used to activate the feature. This feature is active only while the configured key is held.
	- `hide_first_person_objects`
		- Type: `bool`
		- Allowed values: {`true`, `false`}
		- Toggles whether first-person objects are hidden while this feature is enabled.
	- `inverse_easing_multiplier`
		- Type: `float`
		- Allowed values: (`-∞`, `+∞`)
		- Controls how quickly the zoom transitions to a new level after scrolling. The transition uses an [ease-in-out cubic](https://easings.net/#easeInOutCubic) curve, meaning it starts slowly, speeds up near the middle, and slows down again as it reaches the target zoom level. A value of `1.0` uses the default transition speed. Lower values make the transition slower, higher values make it faster, and `0.0` disables the easing animation.
	- `inverse_fov_multiplier`
		- Type: `float`
		- Allowed values: (`-∞`, `+∞`)
		- Sets the initial FOV amount the moment you start zooming (before any scroll). Effective FOV = `<base fov>` / `zoom.inverse_fov_multiplier`. A multiplier of `1.0` is the baseline, indicating that the initial zoom amount is equal to: `1.0` * the current FOV (identical).
	- `inverse_sensitivity_multiplier`
		- Type: `float`
		- Allowed values: (`-∞`, `+∞`)
		- Scales mouse sensitivity while zooming. Effective sensitivity = `<base sensitivity>` / `zoom.inverse_sensitivity_multiplier`. A multiplier of `1.0` is the baseline, indicating that the sensitivity is equal to: `1.0` * the current sensitivity (identical).
	- `scroll_delta`
		- Type: `float`
		- Allowed values: (`-∞`, `+∞`)
		- The step size for scroll-based zoom changes. Smaller values equate to finer control (smaller jumps). Larger values equate to coarser control (bigger jumps). Scrolling up on the mouse adds the delta (zooms in if positive), scrolling down subtracts the delta (zooms out if positive).

---
---

### Enumerations

---

#### Key Codes

Keybinds use Windows virtual-key codes, with `0` representing an unassigned key.

| Enumeration        | Value |
| ------------------ | ----: |
| Unassigned         |     0 |
| Left Click         |     1 |
| Right Click        |     2 |
| Middle Click       |     4 |
| Back Button        |     5 |
| Forward Button     |     6 |
| Backspace          |     8 |
| Tab                |     9 |
| Enter              |    13 |
| Shift              |    16 |
| Control            |    17 |
| Alt                |    18 |
| Pause              |    19 |
| Caps Lock          |    20 |
| Escape             |    27 |
| Space              |    32 |
| Page Up            |    33 |
| Page Down          |    34 |
| End                |    35 |
| Home               |    36 |
| Left Arrow         |    37 |
| Up Arrow           |    38 |
| Right Arrow        |    39 |
| Down Arrow         |    40 |
| Insert             |    45 |
| Delete             |    46 |
| Zero               |    48 |
| One                |    49 |
| Two                |    50 |
| Three              |    51 |
| Four               |    52 |
| Five               |    53 |
| Six                |    54 |
| Seven              |    55 |
| Eight              |    56 |
| Nine               |    57 |
| A                  |    65 |
| B                  |    66 |
| C                  |    67 |
| D                  |    68 |
| E                  |    69 |
| F                  |    70 |
| G                  |    71 |
| H                  |    72 |
| I                  |    73 |
| J                  |    74 |
| K                  |    75 |
| L                  |    76 |
| M                  |    77 |
| N                  |    78 |
| O                  |    79 |
| P                  |    80 |
| Q                  |    81 |
| R                  |    82 |
| S                  |    83 |
| T                  |    84 |
| U                  |    85 |
| V                  |    86 |
| W                  |    87 |
| X                  |    88 |
| Y                  |    89 |
| Z                  |    90 |
| Numpad 0           |    96 |
| Numpad 1           |    97 |
| Numpad 2           |    98 |
| Numpad 3           |    99 |
| Numpad 4           |   100 |
| Numpad 5           |   101 |
| Numpad 6           |   102 |
| Numpad 7           |   103 |
| Numpad 8           |   104 |
| Numpad 9           |   105 |
| Multiply           |   106 |
| Add                |   107 |
| Subtract           |   109 |
| Decimal            |   110 |
| Divide             |   111 |
| F1                 |   112 |
| F2                 |   113 |
| F3                 |   114 |
| F4                 |   115 |
| F5                 |   116 |
| F6                 |   117 |
| F7                 |   118 |
| F8                 |   119 |
| F9                 |   120 |
| F10                |   121 |
| F11                |   122 |
| F12                |   123 |
| F13                |   124 |
| Num Lock           |   144 |
| Scroll Lock        |   145 |
| Semicolon          |   186 |
| Equal              |   187 |
| Comma              |   188 |
| Minus              |   189 |
| Period             |   190 |
| Forward Slash      |   191 |
| Back Tick          |   192 |
| Left Hard Bracket  |   219 |
| Backward Slash     |   220 |
| Right Hard Bracket |   221 |
| Apostrophe         |   222 |

---

#### Anchor Points

| Enumeration        | Value |
| ------------------ | ----: |
| Top Left           |     0 |
| Top Center         |     1 |
| Top Right          |     2 |
| Center Left        |     3 |
| Center             |     4 |
| Center Right       |     5 |
| Bottom Left        |     6 |
| Bottom Center      |     7 |
| Bottom Right       |     8 |

---

#### Camera Perspectives

| Enumeration        | Value |
| ------------------ | ----: |
| First Person       |     0 |
| Third Person Back  |     1 |
| Third Person Front |     2 |

---

#### Enchantment Level Formats

| Enumeration | Value | Description |
| ----------- | ----: | ----------- |
| Vanilla     |     0 | Roman numerals I–X for levels 1–10; decimal numbers for other levels. |
| Decimal     |     1 | Raw numeric levels (e.g., `Sharpness 3`). |
| Roman       |     2 | Uppercase Roman numerals for positive levels, including levels above 10 (e.g., `Sharpness XI`). Zero and negative levels remain decimal. |
