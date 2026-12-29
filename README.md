# aw320m-logo

Switch the logo light of an Alienware AW320M mouse off, or set its colour, from
Linux. Dell only supports this through Alienware Command Center on Windows.

Unofficial, and not affiliated with Dell or Alienware. The protocol is
undocumented for this model and has been tried on a single AW320M (USB ID
`413c:302a`). Use it at your own risk.

## Requirements

- Linux with Python 3 at `/usr/bin/python3` (no other packages)
- `sudo`, because the mouse's control interface is only writable by root

Check that you have the right mouse:

```bash
lsusb -d 413c:302a
```

## Usage

```bash
./mouse-logo off
./mouse-logo on              # white
./mouse-logo on blue
./mouse-logo on 12ab34       # any RRGGBB code
./mouse-logo --dry-run off   # show the command without sending it
```

Named colours: white, red, green, blue, yellow, orange, purple, gray. Gray is
deliberately very dim. The script asks for your `sudo` password when it needs it.

## Install

```bash
sudo install -m 755 mouse-logo /usr/local/bin/mouse-logo
```

### Apply it whenever the mouse connects

The included udev rule sets the logo to gray each time the mouse is connected,
including at boot. For another setting, change `on gray` at the end of
`99-mouse-logo.rules` first, for example to `off`.

```bash
sudo install -m 644 99-mouse-logo.rules /etc/udev/rules.d/99-mouse-logo.rules
sudo udevadm control --reload
```

Then unplug the mouse and plug it back in. The rule runs as root, so it uses the
root-owned copy in `/usr/local/bin`.

## Uninstall

```bash
sudo rm /etc/udev/rules.d/99-mouse-logo.rules /usr/local/bin/mouse-logo
sudo udevadm control --reload
```

## How it works

The mouse has a vendor-specific HID interface that takes 64-byte messages. The
script finds it through `/sys/class/hidraw` and writes one "static colour"
message to it:

| Bytes            | Meaning                                    |
| ---------------- | ------------------------------------------ |
| `40 10 0c 00 01` | Header and static colour mode              |
| `64`             | Brightness (`00` to `64`; `00` when off)   |
| `00`             | Light number (the logo)                    |
| `RR GG BB`       | Colour                                     |

The rest of the message is zeros.

## Credits

The message format comes from
[alienfx-tools](https://github.com/T-Troll/alienfx-tools) (MIT), which uses it
for the Alienware AW610M.

## License

[MIT](LICENSE)
