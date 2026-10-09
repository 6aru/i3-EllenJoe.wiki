<html><head></head><body><h1>Overview</h1>
<h2>Theme</h2>
<p>Mixed on purpose: <strong>i3's own colors (borders, workspace bar) use the
Catppuccin Frappé palette</strong>, while <strong>ranger is set to the Dracula
colorscheme</strong> by default — a Catppuccin Frappé ranger colorscheme
(<code>catppuccin_frappe.py</code>) is also included in <code>ranger/colorschemes/</code> if
you'd rather switch ranger to match i3 exactly; change the
<code>colorscheme</code> line in <code>ranger/rc.conf</code>.</p>
<p>picom runs with blur and fading enabled — unlike a fully opaque/flat
setup, this one leans into transparency as part of the look.</p>
<h2>Keybinds</h2>
<p><code>$mod</code> is Super by default — change it at the top of <code>i3/config</code> if
you'd rather use something else.</p>

Keybind | Action
-- | --
$mod + Return | Terminal (lxterminal)
$mod + d | App launcher (dmenu_run)
$mod + q | Lock screen (xtrlock)
$mod + Shift + e | Exit i3 (asks for confirmation via i3-nagbar)
System mode → p | Power off (wmpoweroff — external tool, see Installation)
Resize mode | Standard i3 resize — check i3/config for the exact entry key, it follows i3's usual pattern


<p>For the full list (focus/move/workspace binds, layout toggles), read
<code>i3/config</code> directly — it's a single file and the binds follow i3's
normal <code>$mod+hjkl</code>-style conventions throughout, nothing unusual beyond
what's listed above.</p>
<h2>What's included but not active by default</h2>
<p>A few files in this repo are present as options/backups rather than
things that are actually wired up — worth knowing so you're not
looking for something that isn't running:</p>
<ul>
<li><strong><code>i3/i3status.conf</code></strong> — i3status is configured but not launched;
polybar is the bar that actually runs (see
<a>Installation, step 5</a>)</li>
<li><strong><code>neofetch/bmo.txt</code></strong> — a custom ASCII logo sitting in the neofetch
folder, but <code>neofetch/config.conf</code> is set to the built-in
<code>arch_small</code> ascii art, not this file. Point <code>ascii_distro</code> at
<code>~/.config/neofetch/bmo.txt</code> if you want it instead.</li>
<li><strong><code>assets/Saves/</code></strong> — backup/reference copies of several configs
(Starship, colors, Ranger icons, a Catppuccin GTK theme zip, an
AutoTiling script, Ble). None of these are required for setup — the
real, active versions are the top-level files copied in
<a>Installation</a>. Browse this folder only if you want an
alternate version of something.</li>
<li><strong>Two wallpapers</strong> — <code>Wallpaper.jpg</code> at the repo root and a
<em>different</em> <code>Wallpaper.jpg</code> inside <code>assets/</code> (confirmed not
duplicates — different files, same name). Pick whichever you prefer.</li>
</ul></body></html>