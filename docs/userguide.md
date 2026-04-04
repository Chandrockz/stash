# Stash - Quick Operations Manual

## 1. Installation

```bash
mkdir -p ~/Applications/stash
cd ~/Applications/stash

wget https://github.com/stashapp/stash/releases/latest/download/stash-linux -O stash
chmod +x stash
```

---

## 2. Start Stash

```bash
cd ~/Applications/stash
./stash
```

Access UI:
http://localhost:9999

---

## 3. Verify Service

```bash
ss -tulnp | grep 9999
```

---

## 4. Stop Stash

CTRL + C (if running manually)

---

## 5. Run in Background

```bash
nohup ./stash > stash.log 2>&1 &
```

---

## 6. Logs

```bash
tail -f stash.log
```

---

## 7. Data Location

```bash
~/.stash/
```

---

## 8. Update Stash

```bash
cd ~/Applications/stash
wget https://github.com/stashapp/stash/releases/latest/download/stash-linux -O stash
chmod +x stash
```

---

## 9. Build from Source (optional)

```bash
cd ~/stash
go build -o stash ./cmd/stash
./stash
```

---

## 10. Common Issues

### Port already in use

```bash
lsof -i :9999
kill -9 <PID>
```

### FFmpeg missing

```bash
sudo pacman -S ffmpeg
```

---

## 11. Systemd (recommended)

```bash
nano ~/.config/systemd/user/stash.service
```

```ini
[Unit]
Description=Stash Server

[Service]
ExecStart=/home/$USER/Applications/stash/stash
Restart=always

[Install]
WantedBy=default.target
```

```bash
systemctl --user daemon-reload
systemctl --user enable stash
systemctl --user start stash
```
