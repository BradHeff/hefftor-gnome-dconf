# hefftor-gnome-dconf

GNOME settings for the HefftorLinux GNOME edition, as plain dconf keyfiles.

- `etc/dconf/db/hefftor.d/00-hefftor`: desktop defaults for every user (theme, icons, cursor, fonts, wallpaper, extensions, shortcuts). Users can still change them.
- `etc/dconf/db/gdm.d/00-hefftor`: the GDM login screen look.
- `etc/dconf/profile/user` and `etc/dconf/profile/gdm`: tell dconf to read the `hefftor` and `gdm` databases.

After changing a file on an installed system, run `sudo dconf update`. The package does that for you on install and upgrade.

Shortcuts: Super+Enter or Super+T terminal, Super+F files, Super+Q close window, Super opens the overview.
