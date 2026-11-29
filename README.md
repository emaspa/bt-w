<p align="center"><img src="assets/banner.svg" alt="bt-w" width="100%"></p>

# bt-w

bt-w is a command-line tool and tray icon for the Creative BT-W5 and BT-W6 Bluetooth audio dongles. It sets them up from Linux, where Creative's own app doesn't run.

It can:

- switch aptX Adaptive between low latency and high quality, which runs as aptX Lossless on a BT-W6 with a headset that supports it
- turn HFP, the profile that carries the headset mic, on and off
- pair new headsets, list the paired ones and switch between them
- on a BT-W6, choose between LE Audio and Bluetooth Classic, toggle GMAP and run an LE Audio broadcast

bt-w goes through the OS HID driver, hidraw on Linux, so the dongle's media keys keep working. The original Python script detaches that driver instead. The protocol comes from the USB capture in [RaphaelWimmer/btw5-switch](https://github.com/RaphaelWimmer/btw5-switch), and the BT-W6 settings from a USB capture of Creative's app. Every command has run on a BT-W5. On a BT-W6 I've run status, scan, connect, mode, the tray and the W6-only commands.

## Supported dongles

| Dongle | USB ID | Status |
|---|---|---|
| BT-W5 | `041e:3130` | Tested, firmware 1.2.230511.1220 |
| BT-W6 | `041e:3132` | Tested, firmware 1.1.260429.0814 |

## Install

On Arch Linux, install [bt-w from the AUR](https://aur.archlinux.org/packages/bt-w), for example with `yay -S bt-w`. The package installs the udev rule, so replug the dongle once afterwards. The PKGBUILD lives in [`aur/`](aur/).

Elsewhere, build it from a checkout of this repository:

```sh
cargo install --path .
```

On Linux, let your user open the device without root:

```sh
sudo install -m644 70-creative-bt-w.rules /etc/udev/rules.d/
sudo udevadm control --reload
sudo udevadm trigger --subsystem-match=hidraw --action=change
```

The tray is Linux only, while the CLI also builds on macOS and Windows.

## Usage

`bt-w` with no arguments prints the dongle's status. `bt-w status` does the same.

```
$ bt-w
Model:       Creative BT-W6
Firmware:    1.1.260429.0814
Serial:      YDSA0180000000000A
Address:     04:3C:21:AA:BB:CC
Headset:     Aurvana Ace 2 (02:00:55:66:77:88)
Protocol:    A2DP, aptX Lossless
aptX mode:   high quality
HFP:         allowed
Auto HFP:    off
Bluetooth:   Classic preferred
GMAP:        off
Broadcast:   off, name "BT-W6 00", unencrypted
Paired:      2 of 4 slots
  [0] 02:00:11:22:33:44 Aurvana Ace
  [1] 02:00:55:66:77:88 Aurvana Ace 2
```

A BT-W5 prints the same report without the `Bluetooth`, `GMAP` and `Broadcast` lines.

### Commands

| Command | What it does |
|---|---|
| `bt-w mode ll` / `bt-w mode hq` | aptX Adaptive mode. The LED turns cyan for low latency and purple for high quality. On a BT-W6 with a headset that supports it, high quality runs as aptX Lossless and the LED turns yellow. Needs a connected headset. |
| `bt-w hfp on` / `off` | Hands-free profile, which enables the headset mic. The dongle restarts. |
| `bt-w auto-hfp on` / `off` | Switch to HFP when an app opens the mic. |
| `bt-w paired` | List paired headsets. |
| `bt-w scan [--secs 30] [--connect NAME\|ADDR]` | Disconnect, enter pairing mode and list headsets in range. `--connect` pairs with one as soon as it shows up. |
| `bt-w connect ADDR` | Connect to a headset. |
| `bt-w disconnect` | Drop the headset; the dongle enters pairing mode. |
| `bt-w forget-all --yes` | Erase all pairings. The dongle restarts. There is no known command to forget a single headset. |
| `bt-w tray` | Run the tray icon. |
| `bt-w monitor` | Print every message the dongle sends. |
| `bt-w raw 6b 09 08` | Send a raw frame and print the replies. |

Add `-v` to any command to see the frames on the wire.

Headset volume is plain USB Audio, so use your system mixer for it.

`bt-w mode` refuses to run with no headset connected, because the dongle acks the write and then falls back to high quality.

### BT-W6 commands

| Command | What it does |
|---|---|
| `bt-w le-audio on` / `off` | Prefer LE Audio (LC3) over Bluetooth Classic for headsets that do both. The headset reconnects. aptX needs Classic. |
| `bt-w gmap on` / `off` | Gaming Audio Profile, low latency over LE Audio. |
| `bt-w broadcast on` / `off` | LE Audio broadcast to any number of headsets. Starting it drops the connected headset. |
| `bt-w broadcast name NAME` | Name listeners see, `BT-W6 00` by default. |
| `bt-w broadcast encrypt on` / `off`, `bt-w broadcast code CODE` | Require a 4 to 16 character code to listen. The default code is `000000`. |

Stopping a broadcast went badly when I tried it. The headset didn't reconnect until it had been back in its charging case, and the Bluetooth mode had returned to Classic. The details are under [BT-W6 differences](#bt-w6-differences).

### Pairing a headset

Put the headset in pairing mode, then:

```sh
bt-w scan                            # list headsets in range for 30 seconds
bt-w connect 02:00:55:66:77:88       # connect to one of them
bt-w scan --connect "Aurvana Ace 2"  # or do both at once, by name or address
```

### Using the headset mic

The headset mic only carries sound in call mode (HFP, red LED). In music mode the BT-W5 mic input records digital silence. You enter call mode by double-pressing the dongle's button, or automatically with `auto-hfp on`, which switches when an app starts recording.

Auto HFP reacts only to the moment recording starts. If a program keeps the mic open all the time, such as a mixer with a permanent input channel, the switch never happens.

## LED colours

Creative's colour code for the dongle's LED:

| LED | Link |
|---|---|
| Blue | SBC |
| Green | aptX |
| Orange | aptX HD |
| Cyan | aptX Adaptive, low latency |
| Purple | aptX Adaptive, high quality |
| Yellow | aptX Lossless |
| White | LE Audio, LC3 |
| Magenta | LE Audio with GMAP |
| Red | Call mode, HFP |

On the BT-W5, blinking white means the dongle is searching for its paired headsets.

## Tray icon

`bt-w tray` puts a headphones icon in the system tray. Its colour follows the dongle's LED: cyan for low latency, purple for high quality, yellow for aptX Lossless, red in call mode, blue while pairing, grey with no headset connected. On any other link the icon is off-white, whatever the LED shows.

Click the icon for a menu with the aptX mode, the HFP switches, your paired headsets, "Pair new headset…", Disconnect and "Forget all headsets". "Forget all headsets" opens a submenu and erases nothing until you click the item in it. Click a paired headset to switch to it. On a BT-W6 the menu also has LE Audio, GMAP and broadcast switches.

The icon updates as soon as the dongle reports a change, including presses of its own button and headsets turning off. It needs a panel that supports StatusNotifierItem, which covers KDE Plasma and most others. GNOME needs the AppIndicator extension.

To start it with your desktop, copy the menu entry the AUR package installs:

```sh
cp /usr/share/applications/bt-w-tray.desktop ~/.config/autostart/
```

With a `cargo install` build, point the entry at `~/.cargo/bin` instead:

```sh
sed "s|^Exec=bt-w|Exec=$HOME/.cargo/bin/bt-w|" bt-w-tray.desktop > ~/.config/autostart/bt-w-tray.desktop
```

## Protocol

### Frames

All traffic uses HID report ID 3 on interface 0, usage page `0xff01`, with 64 bytes each way.

```
03 5a <cmd> <len> <payload[len]>   zero padded
```

The firmware reuses its transmit buffer, so bytes after `len` can be left over from earlier messages. Addresses go least significant byte first.

### Requests

| Request | Reply | Meaning |
|---|---|---|
| `09 01 02` | `09 12 02 <n> <string>` | firmware version |
| `09 01 03` | `09 13 03 <string>` | serial number |
| `09 02 01 00` | `09 08 01 00 <addr>` | dongle's Bluetooth address |
| `6b 02 09 <id>` | `6b 03 09 <id> <value>` | read a setting |
| `6b 03 0a <id> <value>` | ack `02 0a 6b 00 ...` | write a setting |
| `6b 02 02 <slot>` | `6b 2d 02 <slot> 80 <addr> 1f <name[31]>` | paired-device slot |
| `6b 01 06` | `6b 29 06 <state> <addr> 20 <name[32]>` | connection state, also sent unprompted |
| `6b 02 04 01` | ack, then `6b 0d 05 <addr> <n> <name> <rssi i16>` per device found | disconnect and scan |
| `6b 08 04 02 <addr>` | ack, then connection events | connect |
| `6b 02 07 ff` | ack | forget all pairings |
| `6b 02 07 <x>` | `6b 09 07 00 <x>` | does nothing for a slot number or a headset address, even after a restart |

Acks look like `02 0a <cmd> <status> <echo>`. Status `00` means success and `80` or `81` means rejected.

### Settings

Each setting has a write ID, and its read ID is the write ID plus 5.

| Setting | Write ID | Read ID | Values |
|---|---|---|---|
| HFP | `01` | `06` | 1 on, 2 off |
| Auto HFP | `02` | `07` | 1 on, 0 off |
| aptX Adaptive mode | `03` | `08` | `20` low latency, `40` high quality |
| BT-W6: Bluetooth mode | `06` | `0d` | `00` Classic, `02` LE Audio |
| BT-W6: GMAP | `07` | `0f` | 1 on, 0 off |
| BT-W6: broadcast encryption | `08` | `10` | 1 on, 0 off |
| BT-W6: broadcast name | `04` | `09` | counted string |
| BT-W6: broadcast code | `05` | `0a` | counted string |

The BT-W6 rows come from a USB capture of Creative's app. The Bluetooth mode, GMAP and broadcast encryption IDs don't follow the plus-5 rule.

Read ID `01` returns the number of pairing slots, 4 on this unit, and `6b 01` returns how many are in use. Read ID `03` returns the aptX mode running on the current link, and the dongle rejects it when nothing is connected. I don't know what `00`, `02`, `04` and `05` mean.

### Connection states

| State | Meaning |
|---|---|
| `06` | Paging. The dongle cycles through its paired headsets trying to reconnect, and the LED blinks white. |
| `07` | A headset disconnected. |
| `08` | A headset connected. |
| `0a` | The dongle starts pairing mode. |
| `0b` | Music mode, A2DP. |
| `0c` | Call mode, HFP. The LED is red. |
| `0e` | BT-W6: connected over LE Audio. |
| `10` | BT-W6: broadcasting, with no headset. |

A headset that connects produces `08`, followed by `0b`, `0c` or `0e`. A disconnect produces `07`, then `0a`.

### Codec detection

The dongle has no codec query. `Protocol:` is derived from the connection state and the active mode. Call mode means HFP, and state `0e` means LE Audio with LC3, which is what Creative's app shows for it. In music mode, an active mode means aptX Adaptive, or aptX Lossless for `80`. Without one, the codec is aptX HD, aptX or SBC, and the tool can't tell which.

### BT-W6 differences

The W6 speaks the same protocol as the W5 with these differences:

- It rejects read ID `03` even with a headset connected. Read ID `0c` holds the active mode instead (`20 00 00 00` or `40 00 00 00`, `80 00 00 00` when high quality runs as aptX Lossless, and `00 02 00 00` over LE Audio), and the dongle sends it unprompted after a connect. bt-w tries `03` first, then `0c`.
- An unused pairing slot gets a `80` rejection rather than an empty slot.
- The idle connection state carries an all-zero address.
- The broadcast name and code writes get no ack. bt-w reads them back to confirm.
- The GMAP write sometimes gets no reply, or a reply with the old value, and the change lands up to a second later. Writing `01` while GMAP is already on turns it off. bt-w only writes when the value differs and then polls.
- `6b 0a 01 08` starts the LE Audio broadcast, and the same frame stops it. The app sends it for both. While broadcasting, the connection state is `10` with no headset.
- After I stopped a broadcast, the dongle sat in connection state `03` and didn't page the Ace 2, and `bt-w connect` failed too. The headset only came back after a trip to its charging case. The Bluetooth mode also read Classic again afterwards, although it was LE Audio before the broadcast.
- Read ID `0e` reads `07 40 00 00` whenever a headset is connected, over Classic or LE Audio, and is rejected when idle. `0b` reads `f5 03 00 00`. I don't know what either means.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
