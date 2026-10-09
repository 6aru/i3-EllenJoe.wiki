# Installation

## 1. Packages available via apt (Debian/Ubuntu)

```bash
sudo apt install -y \
  i3 polybar picom ranger lxterminal vim \
  neofetch eza \
  libx11-dev
```

`libx11-dev` is there for building `xtrlock` below, not needed otherwise.

## 2. Tools not in apt — install separately

**starship** (the prompt):
```bash
curl -sS https://starship.rs/install.sh | sh
```

**ble.sh** (bash line editor — autosuggestions/highlighting in bash, sourced at the top of `.bashrc`):
```bash
git clone --recursive --depth 1 https://github.com/akinomyoga/ble.sh.git /tmp/ble.sh
make -C /tmp/ble.sh install PREFIX=~/.local
```

**atuin** (shell history, replaces `Ctrl+R`):
```bash
curl --proto '=https' --tlsv1.2 -sSf https://setup.atuin.sh | bash
```

**xtrlock** — the config binds `$mod+q` to this specifically (a minimal screen locker, separate from the automatic `i3lock` that runs on suspend). Not in every distro's default repos:
```bash
sudo apt install xtrlock
```
If unavailable, either build from source or rebind `$mod+q` in `i3/config` to plain `i3lock` instead.

**wmpoweroff** — bound to `p` inside the power/system mode (`i3/config`). This is an external utility, not bundled in this repo — if it's not already on your system, either install it separately or replace that line with a direct command (`systemctl poweroff`).

## 3. Copy the configs

```bash
git clone https://github.com/6aru/i3-EllenJoe.git
cd i3-EllenJoe
cp -r i3 polybar ranger neofetch ~/.config/
cp picom.conf starship.toml lxterminal.conf ~/.config/
cp .bashrc .vimrc ~/
cp Wallpaper.jpg ~/Pictures/
```

Back up anything already at those paths first if you have existing configs — none of this merges, it overwrites.

## 4. Permissions

```bash
chmod +x ~/.config/polybar/launch.sh ~/.config/ranger/scope.sh
```

## 5. First login

Log out and back in. i3 launches polybar directly via
`~/.config/i3/scripts polybar/launch.sh` on startup — the bar block in
`i3/config` (which would use `i3status` instead) is present but
commented out, so `i3status.conf` in this repo isn't actually used by
default.

Set `$mod` to your liking in `i3/config` if you want something other
than the default Super key.
