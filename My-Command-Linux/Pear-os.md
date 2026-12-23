# 1. buat benerin seluruh panel biar balik ke settingan default

### - Salin file tata letak panel bawaan ke folder user kamu:

```bash
cp -f /etc/skel/.config/plasma-org.kde.plasma.desktop-appletsrc ~/.config/
```

### - Restart Plasma shell agar tata letak baru langsung termuat:

```bash
kquitapp6 plasmashell && kstart plasmashell
```
# 2. 
