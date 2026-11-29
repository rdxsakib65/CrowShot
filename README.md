# CrowShot

WPS Pixie Dust + Online Brute Force tool.  
Works on **rooted Android (Termux)** and **Linux** without monitor mode.

## Features

- Pixie Dust attack (offline)
- Online WPS PIN brute force
- Network scanner with signal sorting
- No monitor mode required
- Results export (JSON)

## Requirements

- Root access
- `iw`, `wpa_supplicant` / `wpa_cli`
- Optional: `pixiewps` binary for full offline solve

## Install (Termux)

```bash
pkg update && pkg upgrade -y
pkg install root-repo tsu python git -y
git clone https://github.com/rdxsakib65/CrowShot.git
cd CrowShot
unzip CrowShot.zip
cd CrowShot
pkg install root-repo tsu python iw wpa_supplicant -y
sudo python3 crowshot.py -i wlan0 -s
```

## Usage

```bash
# Scan + Pixie Dust
sudo python3 crowshot.py -i wlan0 -K

# Specific target
sudo python3 crowshot.py -i wlan0 -b AA:BB:CC:DD:EE:FF -K

# Online brute
sudo python3 crowshot.py -i wlan0 -b AA:BB:CC:DD:EE:FF -B

# Save results
sudo python3 crowshot.py -i wlan0 -K -w
```

## Notes

- Only use on networks you own or have permission to test.
- Many modern routers have WPS disabled or locked after failed attempts.
- For full offline Pixie Dust power, install `pixiewps`.

## License

MIT
