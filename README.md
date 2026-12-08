# iPad as a Second Screen on CachyOS / Hyprland

Turn an old iPad running **iOS 9.3.5** into an extra monitor for a Linux PC, using a Hyprland headless output and [WayVNC](https://github.com/any1/wayvnc). Connect over your local network or over a USB cable.



## Contents

- [Requirements](#requirements)
- [How it works](#how-it-works)
- [Setup (both modes)](#setup-both-modes)
- [Wi-Fi / LAN mode](#wi-fi--lan-mode)
- [USB mode](#usb-mode)
- [Stopping and switching modes](#stopping-and-switching-modes)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Contributing](#contributing)

## Requirements

**PC**

- CachyOS (or another Arch-based distribution)
- Hyprland
- VNC Viewer (which you may or may not find the ipa of at the internet archive specificaly version 2.0.1.75365)

**iPad**

- Tested on an iPad mini 1 with iOS 9.3.5
- A VNC viewer that still runs on iOS 9
- For USB mode: a jailbreak, OpenSSH and a Lightning to USB cable

Package names and command-line options change between versions. If a command behaves differently on your system, check its man page.

## How it works

Hyprland creates a virtual (headless) monitor, WayVNC streams it, and the iPad displays it. USB mode changes only the path the VNC connection takes.

**Wi-Fi / LAN**

```text
Hyprland "ipad" output ──► WayVNC (PC_LAN_IP:5900) ◄── local network ── iPad VNC viewer
```

**USB**

```text
PC                                              iPad
──                                              ────
Hyprland "ipad" output
        │
        ▼
WayVNC (127.0.0.1:5900) ◄── SSH reverse tunnel ──► sshd (127.0.0.1:5901) ◄── VNC viewer
                            over USB
                            (iproxy + usbmuxd)
```

`iproxy` forwards PC port `2222` to the iPad's SSH port over USB. The SSH connection made through it then forwards iPad port `5901` back to WayVNC on the PC.

## Setup (both modes)

### 1. Install WayVNC

```bash
sudo pacman -S --needed wayvnc
```

### 2. Create the virtual monitor

```bash
hyprctl output create headless ipad
hyprctl eval 'hl.monitor({ output = "ipad", mode = "1024x768@30", position = "auto", scale = 1 })'
```

`1024x768` is the native resolution of the iPad mini 1. Adjust it for other models.

`hyprctl eval` needs a Lua configuration (Hyprland 0.55 or newer). If you still use `hyprland.conf`, set the mode with this instead:

```bash
hyprctl keyword monitor ipad,1024x768@30,auto,1
```

Run `hyprctl monitors` to confirm that `ipad` exists.

### 3. Configure WayVNC

Create `~/.config/wayvnc/ipad.conf`:

```ini
enable_auth=true
password=CHANGE_ME
relax_encryption=true
allow_broken_crypto=true
```

Replace `CHANGE_ME`, then restrict access to the file:

```bash
chmod 600 ~/.config/wayvnc/ipad.conf
```

> [!WARNING]
> The last two lines allow legacy authentication for old VNC clients. DES password authentication uses only the first 8 characters and **does not encrypt the session**. Use it only on a network you trust, and don't reuse an important password.

## Wi-Fi / LAN mode

The iPad and PC must be able to reach each other on the same local network.

1. Find the PC's LAN IP address (for example `192.168.1.50`):

  
   ip -brief address
   

2. Start WayVNC, replacing `PC_LAN_IP` with that address:

   ```bash
   wayvnc -C ~/.config/wayvnc/ipad.conf -o ipad PC_LAN_IP 5900
   ```

   `-C` loads the config file above and `-o ipad` streams the virtual monitor rather than your main screen.

3. If a firewall is active, allow port `5900` from your local network only. With `ufw`, adjusting the subnet to match yours:

   ```bash
   sudo ufw allow from LOCAL ADRESS/24 to any port 5900 proto tcp
   ```

4. In the iPad's VNC viewer, connect to `PC_LAN_IP`, port `5900`, with your password.

## USB mode

### One-time preparation

**On the PC**, install the extra tools:

```bash
sudo pacman -S --needed openssh usbmuxd libusbmuxd libimobiledevice
```

**On the iPad**, install **OpenSSH** from a trusted Cydia source, then immediately change both default passwords:

```bash
passwd          # root
passwd mobile   # mobile user
```

**Pair the devices.** Plug in the iPad (`usbmuxd` starts automatically), accept the trust prompt if it appears, and run:

```bash
idevice_id -l          # should print the iPad's ID
idevicepair pair
idevicepair validate
```

### Connecting

Complete [Setup](#setup-both-modes) first, then run each command in its own terminal and leave it running.

**Terminal 1: forward SSH over USB**

```bash
iproxy 2222:22
```

**Terminal 2: start WayVNC on localhost**

```bash
wayvnc -C ~/.config/wayvnc/ipad.conf -o ipad 127.0.0.1 5900
```

**Terminal 3: open the reverse tunnel**

```bash
ssh -p 2222 -N \
  -R 5901:127.0.0.1:5900 \
  -o ExitOnForwardFailure=yes \
  -o HostKeyAlgorithms=+ssh-rsa \
  -o KexAlgorithms=+diffie-hellman-group14-sha1 \
  root@127.0.0.1
```

Enter the iPad's root password. No further output is expected.

**On the iPad**, connect the VNC viewer to `127.0.0.1`, port `5901`. Do not use the PC's LAN address in this mode.

> [!NOTE]
> The iOS 9 SSH server only supports legacy algorithms, which is why the two `+` options are there. Keep them limited to this connection; do not add them globally to `/etc/ssh/ssh_config`.

You can use `mobile@127.0.0.1` instead of `root` once you have confirmed that it can log in and forward ports.

## Stopping and switching modes

Press <kbd>Ctrl</kbd>+<kbd>C</kbd> in each running terminal. To remove the virtual monitor:

```bash
hyprctl output remove ipad
```

To switch modes, stop WayVNC (and, when leaving USB mode, the SSH tunnel and `iproxy`), then follow the steps for the other mode. Only one WayVNC instance can use the same address and port.

## Security

Treat a VNC connection as access to your logged-in desktop. Anyone who can control it can use your applications, including opening a terminal.

- **Never expose VNC to the internet.** Do not forward port `5900` on your router.
- **Bind narrowly.** Use your LAN address or `127.0.0.1`, not `0.0.0.0`.
- **Prefer USB on untrusted networks.** The SSH tunnel encrypts the traffic; the Wi-Fi configuration above does not.
- **Disable input if you only need a display.** Add `-d` to the `wayvnc` command.
- **Lock down the iPad.** Change the default passwords, disable SSH when you are not using it, and avoid unnecessary apps and jailbreak packages. iOS 9 no longer receives regular updates.
- **Protect pairing records,** and don't pair the iPad with computers you don't trust.
- **Keep the PC updated,** especially WayVNC, OpenSSH, `usbmuxd` and `libimobiledevice`.

## Troubleshooting

<details>
<summary><b>The iPad shows my main screen instead of a new one</b></summary>

Check that `hyprctl monitors` lists `ipad` and that WayVNC was started with `-o ipad`.

</details>

<details>
<summary><b>The password is rejected or not requested</b></summary>

Check that WayVNC was started with `-C ~/.config/wayvnc/ipad.conf`. With legacy authentication, only the first 8 characters of the password count.
If it still doesnt work disable the password entierly and try again (as was the case with my ipad mini 1)
</details>

<details>
<summary><b>The iPad is not detected over USB</b></summary>

```bash
sudo systemctl restart usbmuxd
idevice_id -l
```

Try another cable or USB port, then pair again.

</details>

<details>
<summary><b>SSH says <code>Connection refused</code></b></summary>

Make sure `iproxy` is still running and listening:

```bash
ss -ltnp | grep 2222
```

Also confirm that OpenSSH is installed and running on the iPad.

</details>

<details>
<summary><b>SSH says <code>no matching host key type found</code> or fails at key exchange</b></summary>

Include both legacy options:

```bash
-o HostKeyAlgorithms=+ssh-rsa
-o KexAlgorithms=+diffie-hellman-group14-sha1
```

</details>

<details>
<summary><b>SSH says <code>remote port forwarding failed</code></b></summary>

Check that port `5901` is free on the iPad and that its SSH server permits forwarding (`AllowTcpForwarding`). Keep the reverse listener on loopback.

</details>

<details>
<summary><b>The VNC viewer cannot connect in USB mode</b></summary>

Check each part of the chain on the PC:

```bash
ss -ltnp | grep 5900     # WayVNC is listening on 127.0.0.1
ss -ltnp | grep 2222     # iproxy is listening
```

Then add `-v` to the tunnel command and look for `remote forward success` in the output. The viewer must connect to `127.0.0.1:5901`.


</details>

## Limitations

- The virtual monitor does not persist: recreate it after restarting Hyprland or rebooting.
- Performance depends on the PC, the connection, VNC settings and the old iPad hardware.


## Contributing

Issues and pull requests are welcome, especially reports about other iPad models, VNC viewers or distributions.
