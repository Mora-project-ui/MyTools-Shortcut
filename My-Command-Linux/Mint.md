# 1. buat bersih-bersih sistem & file sampah di Linux Mint

### - Hapus paket sisa, bersihkan cache APT, buang runtime Flatpak tak terpakai, dan pangkas log sistem:

```bash
sudo apt autoremove -y && sudo apt clean && flatpak uninstall --unused -y && sudo journalctl --vacuum-size=100M
```

# 2 
