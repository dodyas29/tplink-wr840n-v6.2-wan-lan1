# TP-Link TL-WR840N v6.2 — OpenWrt r14731 (WAN via LAN1)

Arsip firmware dan profil konfigurasi untuk TP-Link TL-WR840N v6.2 dengan
OpenWrt SNAPSHOT `r14731-b90a4a8e08` (kernel 5.4.72, musl 1.1.24) yang
menggunakan **LAN1 / switch port 1 sebagai jalur WAN** (VLAN trunk
101/102/300). Varian ini untuk unit yang port WAN normalnya bermasalah atau
tidak dipakai.

## Firmware

- File: `firmware/openwrt-ramips-mt76x8-tplink_tl-wr840n-v6.2-squashfs-sysupgrade.bin`
- Versi: OpenWrt SNAPSHOT `r14731-b90a4a8e08`
- Kernel: `5.4.72`, libc: musl `1.1.24`, arsitektur: `mipsel_24kc`
- Flash: 4MB; image sudah termasuk LuCI.
- Perbaikan firmware: default network/wireless di-bake dengan benar, IPv6/ULA
  dimatikan, generator ULA dinonaktifkan, dan override MAC WAN invalid
  (`macaddr ':'`) dihapus.
- LED WAN: default firmware membawa `orange:wan` kedip 500ms saat port WAN 0
  tanpa link (`/etc/init.d/wan-led`); untuk varian WAN-via-LAN1, gunakan
  template `config/wan-lan1/system` dan `config/wan-lan1/wan-led` (port 1).
- Checksum: lihat `firmware/sha256sums.txt`.

## Peta Port dan VLAN

| Switch port | Peran |
|---|---|
| 0 | tidak dipakai (WAN fisik lama) |
| 1 | WAN trunk (LAN1): VLAN 101/102/300 tagged |
| 2, 3, 4 | LAN (VLAN 1 untagged) |
| 6t | CPU `eth0` |

- VLAN 1: `6t 2 3 4` -> `eth0.1` / `br-lan`
- VLAN 101: `6t 1t` -> `eth0.101` (PPPoE)
- VLAN 102: `6t 1t` -> `eth0.102` (TR-069)
- VLAN 300: `6t 1t` (Hotspot)
- LED: WAN hijau `green:power` mask `0x02`, LAN `green:lan` mask `0x1c`,
  orange `orange:wan` dikedipkan oleh `/etc/init.d/wan-led` saat port 1 down.

## Konfigurasi

Template ada di `config/wan-lan1/`:

- `network`, `dhcp`, `firewall`, `system`, `wireless`
- `tr069.template` (salin ke `/etc/config/tr069`, ganti `CHANGE_ME`)
- `wan-led` (salin ke `/etc/init.d/wan-led`, lalu enable)

Semua password/kredensial di repo ini adalah placeholder `CHANGE_ME`.
Konfigurasi jaringan, VLAN, LED, dan WiFi tidak otomatis diterapkan oleh
firmware; sesuaikan manual.

## Flash

1. Backup konfigurasi stock router lewat web UI TP-Link.
2. Login web UI stock, buka Firmware Upgrade, upload file di `firmware/`.
3. Tunggu reboot; akses OpenWrt di `192.168.1.1` (DHCP LAN atau static
   `192.168.1.2/24`).
4. Backup flash OpenWrt segera setelah boot:

```sh
cat /proc/mtd
dd if=/dev/mtd0ro of=/tmp/mtd0.bin 2>/dev/null || dd if=/dev/mtd0 of=/tmp/mtd0.bin
# sesuaikan nama partisi factory/ART dari /proc/mtd
```

## Paket TR-069

Gunakan kit dari repo `dodyas29/openwrt-tr069`:
`contrib/wr840n-r14731/` (binary HTTP-only `easycwmpd`, data model, init,
hotplug, LuCI app, template konfigurasi). Kredensial ACS diisi langsung di
router, bukan di repo ini.
