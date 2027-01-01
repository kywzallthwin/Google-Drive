# Google Drive with rclone

This repository records my working rclone Google Drive setup, developed and tested on Fedora 45 with KDE Plasma. The services are desktop-independent; KDE/Dolphin is not required.

- **My Drive** is mounted at `~/GoogleDrive`
- **Computers → My Laptop** is mounted at `~/GoogleDrive-Laptop`
- Both mounts start automatically at login through systemd user services

> Never commit `~/.config/rclone/rclone.conf`. It contains OAuth tokens and client secrets.

## Compatibility

- **Tested:** Fedora 45, KDE Plasma 6.8.4 on Wayland, systemd 262, rclone 1.76.1.
- **Expected to work:** other systemd-based Linux distributions with rclone installed at `/usr/bin/rclone`, including Fedora, Arch Linux, openSUSE, Debian, and Ubuntu.
- **Desktop environments:** desktop-independent. KDE Plasma, GNOME, XFCE, Cinnamon, MATE, LXQt, and others should work; KDE/Dolphin is not required.
- **Not supported as-is:** non-systemd distributions, macOS/BSD, and NixOS/Guix or custom rclone paths unless the unit files are adjusted.

Only Fedora 45 KDE Plasma 6.8.4 Wayland has been tested; other distributions and desktops are expected to work where the requirements are met.

## Prerequisites

- rclone installed at `/usr/bin/rclone`
- A Google Drive remote configured as `gdrive:` in `~/.config/rclone/rclone.conf`
- Remote scope set to `drive`

A normal `gdrive:` remote only shows **My Drive**. The **Computers** backup section is outside the default root.

## Finding the laptop folder ID

Google Drive does not expose the "Computers" root through a normal rclone path. The folder ID must be copied from the browser URL:

1. Open Google Drive in a browser.
2. Go to **Computers → My Laptop**.
3. Open a folder and copy the ID from:
   `https://drive.google.com/drive/folders/<FOLDER_ID>`

Replace `YOUR_LAPTOP_FOLDER_ID` below with that ID.

Test it before mounting:

```bash
rclone lsd gdrive: --drive-root-folder-id YOUR_LAPTOP_FOLDER_ID
```

## My Drive mount

Install `systemd/rclone-gdrive.service`:

```bash
mkdir -p ~/.config/systemd/user
cp systemd/rclone-gdrive.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now rclone-gdrive.service
```

Mounted at `~/GoogleDrive`.

## Laptop backup mount

Before installing it, replace `YOUR_LAPTOP_FOLDER_ID` in
`systemd/rclone-gdrive-laptop.service` with your own folder ID.

```bash
cp systemd/rclone-gdrive-laptop.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now rclone-gdrive-laptop.service
```

Mounted at `~/GoogleDrive-Laptop`.

The laptop service uses its own cache directory (`~/.cache/rclone-laptop`) so its VFS cache stays separate from the My Drive mount.

## Verify

```bash
systemctl --user status rclone-gdrive.service --no-pager
systemctl --user status rclone-gdrive-laptop.service --no-pager
findmnt -t fuse.rclone
ls ~/GoogleDrive
ls ~/GoogleDrive-Laptop
```

## Useful commands

```bash
systemctl --user restart rclone-gdrive.service
systemctl --user restart rclone-gdrive-laptop.service
systemctl --user stop rclone-gdrive-laptop.service
journalctl --user -u rclone-gdrive-laptop.service -n 50 --no-pager
```

Optional — mount even before graphical login:

```bash
loginctl enable-linger "$USER"
```

## Notes

- The top-level "My Laptop" folder may be read-only; subfolders can be read normally through rclone.
- Google Drive's **Backups** tab is not supported by this method.
- Running `rclone mount` manually keeps the process in the foreground. Use the systemd user services for permanent background mounts.

## License

MIT — see [LICENSE](LICENSE).
