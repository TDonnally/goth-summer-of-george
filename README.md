## Setup / Restore

### 1) Clone the repo
```bash
git clone https://github.com/TDonnally/goth-summer-of-george.git ~/kde-rice
cd ~/kde-rice
```

### 2) Copy
```bash
cp -a config/* ~/.config/
cp -a local-share/* ~/.local/share/ 2>/dev/null || true
```
### 2) Restart
```bash
systemctl --user restart plasma-plasmashell 2>/dev/null || true
```
