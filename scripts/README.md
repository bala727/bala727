# Scripts

Handy Bash scripts for Linux (tested on Ubuntu): media conversion, networking checks,
Docker housekeeping, disk/USB tools and small utilities.

## How to use

```bash
git clone https://github.com/bala727/bala727.git
cd bala727/scripts/bash
./media/bmptopng.sh ~/Pictures        # run any script directly
```

Several scripts have settings (IP address, container name, paths) as variables at the
top of the file. **Open the script and edit those first.**

## Index

### 🎞️ Media — [`bash/media`](bash/media)

| Script | What it does | Needs |
|---|---|---|
| [`bmptopng.sh`](bash/media/bmptopng.sh) | Recursively converts every `.bmp` under a folder to `.png` (next to the original). Usage: `bmptopng.sh [dir]` | `imagemagick` |
| [`convert_to_jpeg.sh`](bash/media/convert_to_jpeg.sh) | Converts all images of one type in the current folder to JPEG, into `./jpeg/`. Usage: `convert_to_jpeg.sh png` | `imagemagick` |
| [`compress_images.sh`](bash/media/compress_images.sh) | Packs an image sequence into a video (x264 / x265 / VP9, 1-pass or 2-pass) to save space, and can extract frames back. Configure the variables at the top. | `ffmpeg` |
| [`compress_to_mp4.sh`](bash/media/compress_to_mp4.sh) | Minimal example: numbered JPEGs → H.265 MP4. Work in progress. | `ffmpeg` |
| [`imtovid.sh`](bash/media/imtovid.sh) | GUI tool: images → near-lossless video and back, restoring the original file names and verifying the result. | `ffmpeg`, `yad`, `bc` |

### 🌐 Network — [`bash/network`](bash/network)

| Script | What it does | Needs |
|---|---|---|
| [`ip_conflict.sh`](bash/network/ip_conflict.sh) | Scans the LAN with `arp-scan` and shows a desktop notification if a duplicate IP is found. Change the interface name (`wlp1s0`). | `arp-scan`, `libnotify-bin`, sudo |
| [`ip_conflict_v2.sh`](bash/network/ip_conflict_v2.sh) | Pings every address in a /24 subnet and lists the ones in use. Set `subnet`. | `ping` |
| [`ping_logger.sh`](bash/network/ping_logger.sh) | Pings an IP every second and logs the latency (or timeout) with a timestamp. | `ping` |
| [`ping_the_IP_Address.sh`](bash/network/ping_the_IP_Address.sh) | Same idea, writing the full ping output to a log file. Set `ip_address` and `log_file`. | `ping` |

### 🐳 Docker — [`bash/docker`](bash/docker)

| Script | What it does | Needs |
|---|---|---|
| [`continuous_docker_container_monitor.sh`](bash/docker/continuous_docker_container_monitor.sh) | Restarts a container if it has been stopped for more than 5 minutes and logs the restart. Meant to run from cron. | `docker` |
| [`docker_container_restart.sh`](bash/docker/docker_container_restart.sh) | Stops (if running) and starts a container. Set `CONTAINER_NAME`. | `docker` |

### 💽 System, disk & USB — [`bash/system`](bash/system)

| Script | What it does | Needs |
|---|---|---|
| [`check_disk_usage.sh`](bash/system/check_disk_usage.sh) | Shows what uses disk space, optionally installing and running [gdu](https://github.com/dundee/gdu). | `curl` (for install) |
| [`fast_usb_file_transfer.sh`](bash/system/fast_usb_file_transfer.sh) | GUI tool to copy files to a USB drive quickly with `rsync`, with progress, resume support and a filesystem check. | `zenity`, `rsync`, `udisks2`, `dosfstools`, `xclip` |
| [`usb_port_bind_unbind.sh`](bash/system/usb_port_bind_unbind.sh) | Power-cycles a USB port (unbind + bind) to reset a stuck device. Run as root. | root |
| [`disk_maintenance/`](bash/system/disk_maintenance) | Scheduled disk cleanup: deletes old files/folders by age when free space is low, driven by a JSON config and installed as a cron job. See its [install instructions](bash/system/disk_maintenance/install_instructions.md). **Superseded by [disk-janitor](https://github.com/bala727/disk-janitor)**, a general-purpose rewrite with no hardcoded paths. | `jq`, `sysstat`, `cron` |

### 🧰 Utilities — [`bash/utils`](bash/utils)

| Script | What it does | Needs |
|---|---|---|
| [`password.sh`](bash/utils/password.sh) | Generates 3 random passwords of a chosen length and can save them GPG-encrypted (AES-256). | `openssl`, `gpg` |
| [`grep_string.sh`](bash/utils/grep_string.sh) | Searches every `.log` file in the current folder for a string. | — |
| [`grep_string_for_5Seconds_whileloop.sh`](bash/utils/grep_string_for_5Seconds_whileloop.sh) | Template: run a command every 5 seconds and print any match. | — |

### 🔘 API triggers — [`bash/api_trigger`](bash/api_trigger)

| Script | What it does |
|---|---|
| `Start_Button_Pressed.sh`, `Stop_Button_Pressed.sh`, `Reset_Button_Pressed.sh` | Open a local API URL (`localhost:3001`) in Chrome to simulate a button press, then close Chrome after a random 30–120 s. Useful for soak-testing a web app. |

## Installing all dependencies (Ubuntu/Debian)

```bash
sudo apt install -y imagemagick ffmpeg yad bc zenity rsync udisks2 dosfstools xclip \
                    arp-scan libnotify-bin jq sysstat cron openssl gnupg
```
