# AirPods, iPhone and Nothing on Omarchy

Check each AirPod’s battery, dismiss an iPhone notification or change the EQ on a pair of Nothing headphones. Each package works independently of Dwerg and FormalShell.

<img src="https://raw.githubusercontent.com/FormalStudio/omarchy-pods/bed4b892f6af2d7d9a206eec14351dad81671f45/preview.png" width="360" alt="AirPods Pro 3 in the Omarchy bar showing battery levels and listening modes">

## Install on Arch

Start with Bluetooth running. Use a regular account for makepkg. Each recipe pins its sources by commit and SHA-256.

```sh
sudo pacman -S --needed base-devel git
git clone https://github.com/FormalStudio/omarchy-packages.git
cd omarchy-packages
```

Run the sections you want from that directory. The widgets need an Omarchy release with `omarchy plugin`. If you already have a widget with the same ID, keep your existing copy or remove it through Omarchy before linking the packaged one. Check for older user services and local installs first. Only one daemon should control a headset at a time.

## AirPods

```sh
(cd formal-airpods && makepkg -si)
systemctl --user enable --now librepods.service
mkdir -p ~/.config/omarchy/plugins
ln -sT /usr/share/formal-airpods/io.github.thisisgm.omapods ~/.config/omarchy/plugins/io.github.thisisgm.omapods
omarchy plugin enable io.github.thisisgm.omapods --section right
```

Pair your AirPods in Bluetooth settings. Run `librepods-ctl status` for JSON or `librepods-ctl noise:anc` to turn on noise cancellation on supported models. The widget follows changes to `$XDG_STATE_HOME/librepods/status.json` (normally under `~/.local/state`). The daemon comes from the [FormalShell branch of omarchy-pods](https://github.com/FormalStudio/omarchy-pods/tree/formalshell).

## iPhone

The two system services handle Bluetooth notifications. Members of the ancs4linux group can interact with them. Add only the account that should receive phone notifications.

```sh
(cd formal-iphone && makepkg -si)
sudo usermod -aG ancs4linux "$USER"
```

Reboot for the new group and D-Bus policy to take effect. The widget copies login codes to the clipboard by default. You can turn off **Auto-copy login codes** in its settings.

```sh
sudo systemctl enable --now ancs4linux-observer.service ancs4linux-advertising.service
mkdir -p ~/.config/omarchy/plugins
ln -sT /usr/share/formal-iphone/io.github.kbbahapro.iphone ~/.config/omarchy/plugins/io.github.kbbahapro.iphone
omarchy plugin enable io.github.kbbahapro.iphone --section right
```

Open the iPhone panel and press **P**. Select the computer in the phone’s Bluetooth settings, confirm the pairing code and allow notification sharing. The package includes the bridge and its services, so skip the plugin’s separate installer.

For a custom bar, `omarchy-iphone-bridge listen` streams notification events and `omarchy-iphone-ams listen` streams media updates. Keep the output private.

## Nothing and CMF

```sh
(cd nothingctl && makepkg -si)
nothingctl status --json
```

Connect the headset first. For a live bar, start one `nothingctl watch` process with stdin kept open and read one JSON object per line. Restart it when the headset reconnects. Use [nothingctl](https://github.com/FormalStudio/nothingctl) for the available settings and commands.
