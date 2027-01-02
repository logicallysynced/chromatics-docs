---
metaLinks:
  alternates:
    - https://app.gitbook.com/s/DpGqSy4CPpGNrMRyhQGc/using-chromatics/settings
---

# Settings

<figure><img src="../.gitbook/assets/Chromatics4_SettingsLight.png" alt=""><figcaption></figcaption></figure>

The **Settings** tab is where you tune how Chromatics behaves, what devices it talks to, and how the app looks. Chromatics saves your changes automatically.

Settings are grouped into four sections.

* [General](#general) - day-to-day behaviour.
* [Appearance & Language](#appearance-and-language) - theme, language, keyboard layout, global brightness.
* [Device Providers](#device-providers) - which RGB vendors Chromatics connects to.
* [Advanced](#advanced) - beta channel, crash reporting, reset, admin behaviour.

## General

### Start Chromatics when Windows starts

Automatically launches Chromatics when you sign in to Windows. Pair this with **Start Chromatics minimised to the tray** below for a silent boot.

**Default:** Disabled.

### Minimise to system tray on close

When on, clicking the window's red **X** hides Chromatics to the system tray instead of closing it. You can still exit fully by right-clicking the tray icon and choosing **Close**.

**Default:** Disabled.

### Start Chromatics minimised to the tray

When on, launching Chromatics sends it straight to the system tray without ever showing the main window.

**Default:** Disabled.

### Check for updates on startup

Lets Chromatics check for new releases automatically when it starts. If there is a new version, it asks before it installs it. See [Updating Chromatics](../getting-started/running-chromatics.md#updating-chromatics).

**Default:** Enabled.

### Close Chromatics when FFXIV closes

When on, Chromatics will exit automatically a few seconds after Final Fantasy XIV closes. Handy if you launch Chromatics alongside the game and don't want it lingering after you quit.

**Default:** Disabled.

### Lower the RGB refresh rate while FFXIV is not running

While Chromatics is waiting for the game, it drops your devices to an idle refresh rate to save a little CPU and network traffic. The moment Chromatics attaches to FFXIV, your configured refresh rate takes over again. Turn this off if you want your configured rate running at all times, for example when you use Chromatics lighting outside the game.

**Default:** Enabled.

### Let other lighting apps control your devices while FFXIV is not running

When on, Chromatics releases your devices as soon as FFXIV closes, or right after it starts if FFXIV is not running. Your vendor apps and Windows can then light them as if Chromatics were closed. Chromatics takes the devices back when you start FFXIV or turn this setting off.

While your devices are with their own apps:

* The startup animation does not play on them.
* Opening the **Mappings** tab takes them back, so you can see, preview and edit your layers. Chromatics releases them again when you leave the tab, minimise the window or close it to the tray.
* Some devices keep the last colour Chromatics sent until their own app changes it.

**Default:** Disabled.

## Appearance and Language

### Theme

Pick **Light**, **Dark**, or **System** (follows your Windows theme). The change applies instantly.

### Language

Chromatics is localised into several languages. Choose yours from the drop-down - the interface text updates immediately.

Chromatics does not work with the Chinese or Korean version of FFXIV. You can use Chromatics in either language with the international version of the game.

### Keyboard Layout

Tells Chromatics which physical layout your keyboard uses so key positions are correct. Options are **QWERTY**, **QWERTZ**, and **AZERTY**.

If **Highlight** or **Keybinds** layers use letters that move, Chromatics asks if it should update them so the same letters stay lit. Other layers stay on the same keys. The virtual keyboard in the Mappings tab also re-renders to match.

**Default:** QWERTY.

### Keyboard Shape

Sets the shape of the keyboard drawn in the Mappings tab. This doesn't change your layers.

* **Automatic** uses the shape your keyboard reports. If it doesn't report one, QWERTZ and AZERTY keyboards are drawn as European (ISO) and QWERTY keyboards as US (ANSI).
* **US (ANSI)** has a wide Enter key.
* **European (ISO)** has a tall Enter key, an extra key beside it and another next to the left Shift.

If you have a UK keyboard and it's drawn in the US shape, choose **European (ISO)**.

**Default:** Automatic.

### Global Brightness

A master brightness slider that scales every device's output from 0% (off) to 100% (full brightness). Use this to keep Chromatics subtle without editing every palette colour.

**Default:** 100%.

## Device Providers

This section shows a tile for every supported RGB provider. Click a tile to toggle that provider on or off.

Turning a provider off means Chromatics won't try to connect to that vendor's lighting software at all. Handy for troubleshooting: if one vendor's app is misbehaving, you can disable it and keep the others working.

Supported providers:

* Razer
* Logitech
* Corsair
* Cooler Master
* SteelSeries
* Asus
* MSI
* Wooting
* Novation
* OpenRGB
* Philips Hue - searches your network for bridges, pairs, then asks which bulbs to control.
* PlayStation - DualShock 4 and DualSense controllers.
* LIFX - runs a network discovery and asks you which devices to control.
* QMK (Beta) - custom keyboards running QMK firmware with Raw HID enabled.
* Yeelight (Beta) - Yeelight bulbs, light strips, and lamps over the local LAN.
* Nanoleaf (Beta) - Nanoleaf panel controllers, paired one at a time.
* Alienware (Beta) - AlienFX hardware on Alienware and Dell G-series machines.
* Dynamic Lighting (Beta) - any Razer / Logitech G LIGHTSYNC / ASUS ROG / HyperX / MSI / SteelSeries / HP / Omen device Windows exposes via the Dynamic Lighting standard.
* Redragon (Beta) - Redragon RGB mice on the OpenRGB HID protocol family.
* EVision (Beta) - Glorious, Redragon, and other keyboards on the Sonix VS11K28A firmware family.

You don't need to restart Chromatics after turning a provider on or off.

{% hint style="info" %}
If the vendor's app isn't running yet, leave the tile on. Chromatics connects by itself when you start iCUE, G HUB, the OpenRGB server or another vendor app.
{% endhint %}

### Philips Hue pairing and adoption

Enabling **Philips Hue** runs a three-step setup: pick a bridge, pair with it, and choose which bulbs Chromatics should control.

**Step 1 - Pick your bridge.**

Chromatics scans your network and lists every Hue bridge it finds. Click **Use this bridge** next to the one you want. Don't see your bridge? Type its IP into the **Bridge IP** box instead.

**Step 2 - Pair.**

1. Press the big round button on top of the Hue bridge.
2. Click **Submit** in the dialog within about 30 seconds.

**Step 3 - Pick your bulbs.**

After pairing, the **Choose Hue lights** dialog lists every bulb on the bridge. Tick the ones you want Chromatics to control, then click **Save**.

Chromatics remembers your bridge and adoption choices, so you won't be asked again unless your bridge's network details change. To change which bulbs are controlled, toggle Hue off and on in this section to re-open the picker. You only pair again if the bridge no longer accepts Chromatics. To switch to a different bridge, click **Use another bridge** in the picker.

**Upgrading from an earlier build:** the first time you launch a Chromatics build with the picker, every bulb your bridge exposes is adopted automatically so your existing setup keeps working. From there you can deselect any bulb you don't want from the same dialog.

When Chromatics releases control - you disable Hue in Settings, disable a bulb on the Mappings tab, or close the app - each bulb returns to the colour and on/off state it had before Chromatics took over. Same behaviour as LIFX.

Hue motion is also smoothed for fast-changing effects (Vegas mode, cutscenes, certain weather animations). Chromatics asks the bridge to interpolate between colour frames so bulbs without the Hue Play's hardware fade still get smoother transitions. A bridge accepts about 10 changes a second for all of its bulbs together, so each bulb changes less often when you add more of them.

Dark colours dim the bulb. White-only bulbs can't show colours, so they only follow the brightness.

### PlayStation controllers

Enabling **PlayStation** lets Chromatics drive the lightbar and the five player-indicator LEDs on **DualShock 4** and **DualSense** controllers. Both **USB** and **Bluetooth** connections are supported, and your controller's input still works normally in games while Chromatics is driving the lights - Chromatics only writes to the lighting, not the input pipeline.

Once enabled, your connected controllers show up on the Mappings tab as standard devices, where you can assign layers to the lightbar and the player LEDs just like any other device.

{% hint style="warning" %}
If your controller is connected but Chromatics says it can't open it, another tool is probably holding it in **exclusive mode**. The usual culprits are **Steam Input**, **DS4Windows**, and **reWASD**. Close that tool (or disable its exclusive mode) before launching Chromatics.
{% endhint %}

### LIFX devices

Enabling **LIFX** runs a discovery sweep across your local network and opens a picker dialog so you can choose which devices Chromatics should control.

Chromatics talks to LIFX devices using the **Local LAN protocol**. There's no LIFX cloud account, no internet round-trip, and no LIFX login. Your bulbs need to be on the same network as your PC.

The picker shows every LIFX device it found:

* Tick the ones you want Chromatics to control, then click **Save**.
* Click **Search again** if you've just powered on a new device and want it picked up.
* Click **Cancel** to back out without enabling LIFX.

If no devices are discovered, or you save without picking any, the LIFX toggle automatically switches itself back off so you don't end up with an enabled-but-empty provider.

You can re-open the picker any time by toggling LIFX off and on again from this section.

**How LIFX devices appear in Chromatics:**

* **Standard bulbs** - single zone, lit as one colour.
* **Multi-zone strips** (Z, Beam, String, Neon) - addressable per zone, so effects like the HP bar or weather gradients spread across the strip.
* **Matrix devices** (Tile, Candle Color) - mapped as a grid, so 2D effects like the Audio Visualizer and the Reactive Weather animations work on them too.

When Chromatics releases control - you disable LIFX in Settings, or close the app - every device is restored to the colour and on/off state it was in before Chromatics took over. Your bedroom won't be left mid-strobe if you close Chromatics during Vegas mode.

### Yeelight devices (Beta)

Enabling **Yeelight** runs an SSDP discovery sweep and opens a picker dialog so you can choose which bulbs Chromatics should control. Same UX as the LIFX picker.

Chromatics talks to Yeelight devices over the **Yeelight LAN protocol** - no Yeelight cloud account, no third-party DLLs, no proxy software. The protocol is open and documented by Yeelight directly.

{% hint style="warning" %}
Each bulb you want Chromatics to control needs **LAN Control** enabled in the **Yeelight** or **Mi Home** app. Open the app, tap a bulb, and switch on **LAN Control** in its settings. Bulbs without LAN Control enabled won't appear in the picker.
{% endhint %}

The picker shows every Yeelight device it found:

* Tick the ones you want Chromatics to control, then click **Save**.
* Click **Search again** if you've just powered on a new device and want it picked up.
* Click **Cancel** to back out without enabling Yeelight.

If no devices are discovered, or you save without picking any, the Yeelight toggle automatically switches itself back off.

**How Yeelight devices appear in Chromatics:**

* **Bulbs and lamps** - lit as one colour. Includes Color, White, and tunable-white bulb families.
* **Bedside Lamp 2** and other dual-element lamps - exposed as two LEDs (main and background) so you can map them independently.
* **Light strips** (Lightstrip Plus and similar) - lit as one colour. The Yeelight LAN protocol doesn't expose per-zone addressing on its strips, even on hardware that physically supports it.

**Music Mode** is enabled automatically on every bulb that supports it. Music Mode opens a TCP connection from the bulb back to Chromatics, which removes the bulb's normal cap of 60 commands per minute and lets fast-changing effects (Vegas mode, weather animations) track in real time. If your firewall blocks inbound TCP from the bulb, Chromatics falls back to the slower outbound channel automatically.

When you disable Yeelight or close the app, every light goes back to the colour and on/off state it had before Chromatics took over.

### Nanoleaf (Beta)

Enabling **Nanoleaf** opens a pairing dialog. Chromatics talks to Nanoleaf controllers over the **Nanoleaf OpenAPI** on your LAN - no Nanoleaf cloud account and no extra software. It supports the panel family (Shapes, Canvas, Elements, Lines, and the original Light Panels / Aurora) and other controllers that speak the OpenAPI. Essentials bulbs and lightstrips are not supported - they use a different protocol.

**Pairing a controller** needs a physical button press, the same as adding a controller to the Nanoleaf app:

1. The dialog lists controllers found on your network. If yours isn't listed, type its IP address in the field at the bottom and click **Add by IP**.
2. Click **Pair** next to a controller. When the dialog tells you to, hold the controller's power button until the lights flash, then wait.
3. Once paired, the controller shows its panel count and a **Remove** button. Repeat for each controller you own.
4. Click **Save** to finish. Controllers stay paired across restarts.

{% hint style="info" %}
Each controller is one device in Chromatics, with one light per panel placed at its real position. A wall of Shapes lights up as its actual arrangement, so effects like Fire and ripples move across the panels the way they move across a keyboard.
{% endhint %}

When Chromatics takes over, it captures whatever scene or plain colour the controller was showing and restores it when you disable Nanoleaf or close Chromatics.

### Alienware AlienFX (Beta)

Enabling **Alienware** discovers AlienFX hardware on the HID bus and adopts every device it finds. Covers three families:

* **Zone-based chassis** - Aurora R7-R14 desktops, m15 / m17 / x15 / x17 zone laptops, Dell G7 / G5 / G5SE.
* **Per-key notebook keyboards** - Area51m-R2, x17R2, m15R3 onwards, m17R3, and other m-series notebooks.
* **Per-key external keyboards** - AW510K, AW920K, AW768, AW410K.

Chromatics talks to AlienFX hardware directly via HID. There's no Dell driver to install, no Alienware Command Center dependency, and no precompiled bridge DLL.

{% hint style="warning" %}
**Quit Alienware Command Center first.** AWCC holds the AlienFX HID interface exclusively. While it's running, Chromatics can't open your AlienFX hardware. Right-click the AWCC icon in the system tray and choose **Exit** before enabling the Chromatics provider. The Console will tell you specifically when AWCC is the blocker.
{% endhint %}

**Per-key keymaps:** Chromatics knows the keys of the AW510K, the AW410K and these laptops: Area-51m, m15 R3 / R4, m16, m17 R3 / R4 / R5, m18, x15, x17 and Dell G16 7630. On other keyboards, such as the AW920K and AW768, it has to guess. If the wrong keys light up, drag them into position in the [Mappings](mappings.md) tab. Chromatics remembers them.

### Windows Dynamic Lighting (Beta)

Enabling **Dynamic Lighting** picks up any device Windows lists in **Settings → Personalization → Dynamic Lighting**. Microsoft's Dynamic Lighting standard is a cross-vendor HID protocol that's gradually replacing per-vendor RGB SDKs, with confirmed support from Razer (BlackWidow / Huntsman / DeathAdder families), Logitech G LIGHTSYNC, ASUS ROG, HyperX, MSI, SteelSeries, and HP / Omen.

There's no setup dialog or adoption picker. Windows already enumerates compatible devices for you, so Chromatics adopts whatever is showing up under the Dynamic Lighting page in Windows Settings. Each Dynamic Lighting device shows in the Mappings tab tagged "**(Dynamic Lighting)**" and prefixed with its vendor (e.g. "Logitech G512 (Dynamic Lighting)") so it's distinct from the same physical device's entry under its vendor SDK provider.

{% hint style="info" %}
On first enable, Chromatics shows a setup walkthrough explaining how to make Chromatics the priority controller in **Settings → Personalization → Dynamic Lighting**. Follow those steps for best results during gameplay.
{% endhint %}

{% hint style="warning" %}
**Turn on Use Dynamic Lighting on my devices** at the top of **Settings → Personalization → Dynamic Lighting**. This is the master switch for the whole Windows Dynamic Lighting system - background control stays off without it, regardless of what's in the Background controllers list below.
{% endhint %}

{% hint style="info" %}
**After resetting Chromatics** (Settings → Reset), background Dynamic Lighting needs two launches to come back. The first launch after a reset re-registers Chromatics with Windows but the running process can't pick up the new identity, so background lighting stays off and only foreground writes work. Background control activates on the second launch. Foreground lighting is unaffected on either launch.
{% endhint %}

**Conflict handling.** If you have a Razer keyboard that's already controlled by the Chromatics Razer provider AND it shows up under Dynamic Lighting, both providers would otherwise race for the device every frame and the lighting could flicker. By default, Dynamic Lighting skips devices whose vendor provider (Razer, Logitech, ASUS, MSI, SteelSeries or Alienware) is enabled, and takes them over as soon as you turn that provider off. To let Dynamic Lighting control them anyway, go to **Settings → Advanced** and turn on **Dynamic Lighting: Allow control of devices already covered by another Chromatics provider**.

If Windows enumerates zero Dynamic Lighting devices on enable (no compatible hardware, or every device is hidden by the conservative conflict-handling above), Chromatics flips the toggle back off and surfaces a dialog explaining what to check.

### QMK (Beta)

Enabling **QMK** scans the USB bus for keyboards running QMK firmware with Raw HID enabled and adopts every compatible board it finds. Covers custom keyboards from NovelKeys, KBDFans, Drop, GMMK, Glorious, and any other brand running QMK.

Chromatics drives QMK boards through one of two protocols, picked per board:

* **OpenRGB-QMK firmware module** - if your firmware has the OpenRGB-QMK module compiled in, Chromatics gets full per-key control via direct mode.
* **VIA** - the universal fallback. Chromatics controls the firmware's built-in RGB matrix base colour and effect mode through VIA's configuration commands.

On boards with the OpenRGB-QMK firmware module, Chromatics asks the keyboard which key each light belongs to, so per-key layers (Highlight, Keybinds) light the correct keys. Lights without a standard key show up as Custom1, Custom2 and so on. VIA can't address individual LEDs, so Chromatics drives those boards as a single zone.

{% hint style="warning" %}
**Close VIA, Vial, or OpenRGB before enabling.** All three open the Raw HID interface exclusively while they're running. Chromatics can't share the interface with them.
{% endhint %}

{% hint style="info" %}
**Per-LED control needs custom firmware.** Stock QMK firmware (including Keychron vendor builds) lands on the VIA protocol path, which only exposes one RGB matrix base colour for the whole device. The device acts as a single zone - every LED glows the same colour at any moment, even when Chromatics layers paint per-LED. Per-LED control needs the **OpenRGB-QMK firmware module** compiled into your QMK build. It's a third-party add-on, not part of stock QMK; you compile it into a custom QMK firmware image and flash that onto your device yourself. Once flashed, Chromatics's handshake detects the module on the next launch and switches the device to per-LED direct mode.

Chromatics does not provide instructions, support, or pre-built firmware images for the OpenRGB-QMK firmware module. Building and flashing custom firmware is between you, your device's QMK keymap, and the OpenRGB-QMK project. A bad flash can brick a device - only attempt this if you can recover from one. See [Troubleshooting → My QMK keyboard shows one colour at a time instead of per-key](../support/troubleshooting.md#my-qmk-keyboard-shows-one-colour-at-a-time-instead-of-per-key) for the build flags and source files involved.
{% endhint %}

### Redragon (Beta)

Enabling **Redragon** scans the USB bus for Redragon RGB mice on the same HID feature-report protocol OpenRGB drives. Covers 13 mice - M711 Cobra, M715 Dagger, M716 Inquisitor, M602 Griffin, M801 Sniper, M808 Storm, M810 Taipan, M908 Impact, M987 Reaping, M719 Invader, M990 Legend, M709 Tiger, and M721-Pro Lonewolf 2.

Chromatics talks to these mice directly over HID feature reports. There's no Redragon utility to install, no OpenRGB server to run, and no third-party DLL.

Every detected mouse adopts at toggle-on. Per-device disable lives on the Mappings tab.

{% hint style="warning" %}
**Close OpenRGB, Razer Synapse, or the Redragon utility before enabling.** All three open the same HID interface in exclusive mode while they're running. Chromatics can't share the interface with them.
{% endhint %}

{% hint style="info" %}
**Single-zone hardware.** Every Redragon mouse on this protocol exposes one addressable colour zone - the logo and DPI underglow share one register. Chromatics paints them as a single LED on the Mappings tab.

**Profiles.** Chromatics switches the mouse to its first profile. If you use another one, pick it again in the Redragon utility after you close Chromatics.
{% endhint %}

### EVision (Beta)

Enabling **EVision** scans the USB bus for keyboards on the Sonix VS11K28A firmware family and adopts every compatible board it finds. Covers 13 keyboards across multiple OEMs:

* **Glorious GMMK TKL**
* **Redragon K550 Yama, K552 Kumara, K552 V2 / K552-2, K556 Devarajas**
* **Tecware Phantom Elite, Womier K66 and K87, Mars Gaming MKMini, Skillkorp K5, DEXP Blaze, Warrior Kane TC235, Gamepower Ogre RGB**

Chromatics talks to these keyboards directly over HID output reports. There's no Glorious Core to install, no OpenRGB server to run, and no third-party DLL.

Every detected keyboard adopts at toggle-on. Per-device disable lives on the Mappings tab.

{% hint style="info" %}
**First-enable dialog.** Chromatics shows a one-time dialog the first time the EVision provider successfully picks up a keyboard. The dialog explains how the protocol affects the keyboard over time (see the warning below).
{% endhint %}

{% hint style="warning" %}
**The protocol writes to the keyboard's storage chip on every colour change.** Static colours and slow effects cost nothing. Continuous fast-changing effects (spectrum cycle, audio visualizer, raid animations) write the chip hundreds of times per minute. Over years of continuous use, that wear could shorten the chip lifespan. OpenRGB has used the same protocol for years and the community has not reported widespread storage-chip failures. If you mostly run static colours or slow effects, you do not need to do anything. If you plan to run fast-changing effects continuously for hours every day, switch the keyboard off on the Mappings tab when you do not need it.
{% endhint %}

{% hint style="info" %}
**Default update rate is 10 frames per second**, slower than the 30 FPS Chromatics uses for other providers, to cut storage-chip wear. Power users can override the rate via the `eVisionUpdateRateHz` hidden setting (see the table at the bottom of this page).
{% endhint %}

**Key layout.** Each detected keyboard exposes 126 LED slots regardless of physical key count - TKL and full-size boards alike use the same firmware buffer. The firmware's slot ordering does not match the physical scan order on any specific keyboard, so Chromatics exposes each slot as a Custom LedId. Drag keys into their correct physical position via the [Mappings](mappings.md) tab. The mapping persists across restarts.

**Keyboards NOT in scope:**

* **Redragon K530 Draconic Pro** and **K568 Dark Avenger** - not in OpenRGB's detection table. The same USB vendor ID is reused for non-EVision firmware on other boards, so we cannot safely add their PIDs without confirmed hardware.
* **Glorious GMMK Pro** and **GMMK 2** - different chip family, no community driver.

## Advanced

### Opt in to beta releases

When on, Chromatics also checks the beta update feed and installs beta builds if they're newer than the current stable release. See [Beta Releases](../getting-started/beta-releases.md).

**Default:** Disabled.

### Always relaunch Chromatics as Administrator

Chromatics needs admin privileges to read FFXIV memory. When on, Chromatics will silently relaunch itself with admin rights instead of showing the usual relaunch prompt.

**Default:** Disabled.

### Send anonymous performance and error telemetry

Lets Chromatics send anonymous crash reports to help us catch and fix bugs faster. **Chromatics never sends any personally identifying information** - just the crash itself, the app version, and basic environment info. If Chromatics crashes, a small dialog appears where you can add a comment describing what you were doing and choose whether to send the report. This dialog always appears whether you've opted in or out, and sending is always your choice.

**Default:** Enabled.

### Check for Updates

Runs an update check immediately. If a new version is available, Chromatics will download and install it.

### Match devices

Saved layers belong to a device. If you change a device and Chromatics can't tell which one the old layers belong to, it opens the **Match your devices** window once and lets you choose. Click **Match devices** to open that window again. It tells you when there is nothing to match.

### Reset Chromatics

Resets Chromatics back to defaults. All of your config files in `%AppData%\Chromatics\` are removed. You'll need to restart Chromatics afterwards and go through the First Run wizard again. Consider [exporting your layers and palettes](mappings.md) first if you'd like to keep them.

### Collect Logs

Bundles your diagnostic data into a single ZIP at a location of your choosing. Attach this ZIP when asking for support on Discord or GitHub - it gives us everything we need to help.

The ZIP contains:

* The current Console tab as `console.log`, plus the rotating `verbose.log` from `%AppData%\Chromatics\`.
* `system-info.txt` - Chromatics version, OS, .NET runtime, architecture, install kind and install / config folder paths.
* A `config/` folder with copies of your `layers`, `palette`, `effects`, `settings`, and `devices` `.chromatics4` files (plus any legacy `.chromatics3` files).

Chromatics removes your Hue bridge key, Nanoleaf keys, device serial numbers and Windows user folder before it saves the ZIP. The `settings.chromatics4` file still includes your Hue bridge IP and your adopted smart lights. Chromatics never sends this ZIP automatically; you choose where to save it and who to share it with. See the [Privacy Policy](../privacy.md#diagnostic-log-bundles-you-choose-to-share) for the full breakdown.

## Where are the old "Advanced Settings"?

A handful of deeper options that used to require editing `settings.chromatics3` by hand are now exposed in the UI (keyboard layout, global brightness, beta opt-in, admin elevation, device provider toggles). The only settings that still live in the file are very niche tuning values and can be changed by editing `settings.chromatics4` in `%AppData%\Chromatics\` while Chromatics is closed.

<table><thead><tr><th width="320">Setting</th><th>Description</th></tr></thead><tbody>
<tr><td><code>rgbRefreshRate</code></td><td>Refresh rate (in seconds) of the RGB rendering surface. Default <code>0.05</code>. Lower values are smoother but use more CPU. Values below <code>0.05</code> are not recommended.<br><em>Takes effect on restart.</em></td></tr>
<tr><td><code>criticalHpPercentage</code></td><td>The HP percentage at which the HP Tracker switches to its critical colour. Default <code>20.0</code>.</td></tr>
<tr><td><code>deviceHueBridgeIP</code></td><td>The Hue bridge address. Normally set automatically during pairing, but can be filled in by hand if you're restoring a backup.</td></tr>
<tr><td><code>openRgbServerIp</code></td><td>IP address of the OpenRGB SDK server Chromatics connects to when the OpenRGB provider is enabled. Default <code>127.0.0.1</code> (local machine). Set this to another machine's IP on your LAN to drive lighting from a remote OpenRGB instance. Port is fixed at 6742.<br><em>Takes effect on restart, or when the OpenRGB provider toggle is flipped off then back on.</em></td></tr>
<tr><td><code>eVisionUpdateRateHz</code></td><td>Update rate (frames per second) for the EVision keyboard provider. Default <code>10</code>. Raise it for smoother dynamic effects at the cost of more frequent writes to the keyboard's storage chip; lower it to cut wear from continuous use. Clamped to <code>1</code>-<code>30</code> at provider start - out-of-range or non-numeric values fall back to the default.<br><em>Takes effect on restart, or when the EVision provider toggle is flipped off then back on.</em></td></tr>
<tr><td><code>redragonUpdateRateHz</code></td><td>Update rate (frames per second) for the Redragon mouse provider. Default <code>15</code>. Each frame is two HID feature reports (colour write plus apply commit) and the firmware briefly dips PWM output on every commit, which reads as flicker at high rates on the M908 Impact and similar boards. Lower the value to cut flicker further; raise it for smoother dynamic effects if your specific mouse does not show flicker. Clamped to <code>1</code>-<code>30</code> at provider start - out-of-range or non-numeric values fall back to the default.<br><em>Takes effect on restart, or when the Redragon provider toggle is flipped off then back on.</em></td></tr>
<tr><td><code>nanoleafUpdateRateHz</code></td><td>Streaming frame rate (frames per second) for the Nanoleaf provider. Default <code>20</code>. Panels accept higher rates, but 20 matches the fidelity Chromatics uses elsewhere while staying gentle on Wi-Fi. Raise it for smoother motion on a strong network; lower it if you see stutter over a congested link. Clamped to <code>1</code>-<code>60</code> at provider start - out-of-range or non-numeric values fall back to the default.<br><em>Takes effect on restart, or when the Nanoleaf provider toggle is flipped off then back on.</em></td></tr>
</tbody></table>

{% hint style="warning" %}
Close Chromatics before editing <code>settings.chromatics4</code> by hand, or Chromatics will overwrite your changes the next time it saves.
{% endhint %}
