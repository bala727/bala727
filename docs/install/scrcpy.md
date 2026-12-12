# scrcpy — mirror and control an Android phone from Linux

[scrcpy](https://github.com/Genymobile/scrcpy) shows your Android screen on the desktop and
lets you control it with mouse and keyboard, over USB or Wi-Fi. No app is needed on the phone.

## 1. Prepare the phone

1. **Settings → About phone →** tap **Build number** 7 times to enable Developer options.
2. **Settings → Developer options →** turn on **USB debugging**.
3. Connect via USB and accept the "Allow USB debugging?" prompt.

## 2. Install

### Option A — Snap (easiest, up to date)

```bash
sudo apt remove -y scrcpy          # remove the older apt version if present
sudo apt install -y ffmpeg adb
sudo snap install scrcpy
```

### Option B — Official prebuilt release

Download `scrcpy-linux-x86_64-vX.Y.Z.tar.gz` from the
[releases page](https://github.com/Genymobile/scrcpy/releases/latest), then:

```bash
tar xf scrcpy-linux-x86_64-v*.tar.gz
cd scrcpy-linux-x86_64-v*/
./scrcpy
```

The archive already includes `adb` and `scrcpy-server`.

## 3. Use

```bash
adb devices                         # the phone should be listed as "device"
scrcpy                              # mirror the phone screen
scrcpy --new-display=1920x1080/300  # open a separate 1080p virtual display (desktop-like mode)
```

If the snap's `scrcpy` is not on your PATH, run `/snap/bin/scrcpy`.

### Useful options

| Command | Effect |
|---|---|
| `scrcpy --max-size=1024` | Lower resolution for a smoother stream |
| `scrcpy --turn-screen-off` | Keep mirroring with the phone screen off |
| `scrcpy --record=file.mp4` | Record the screen |
| `scrcpy --no-audio` | Disable audio forwarding |

### Wireless

```bash
adb tcpip 5555
adb connect <phone-ip>:5555
scrcpy
```

## References

- Video walkthrough: <https://www.youtube.com/watch?v=ehy8lpDeQNQ>
- Virtual display discussion: <https://github.com/Genymobile/scrcpy/issues/5689>
