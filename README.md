# PocketDevDesk demo mod

A minimal PocketDevDesk mod: it shows how full the machine's root disk is, on the mod's page,
as a line on the home screen and as a home-screen widget. It needs Python 3 and nothing else.

Add it at the machine:

```bash
~/.pocket-herdr/bin/pocketd-* mod add https://github.com/vtinev/pocketdevdesk-demo-mod
```

or from the app: Settings → Mods → Add mods → Add from a git URL. Read `collect.py` before you
switch it on: a mod is a program that runs as you.

To make your own, start from this repository: the folder is the mod, with `mod.json` at the top.
