Most már minden szükséges adat rendelkezésre áll a CachyOS rendszeredről:

UFW: aktív, automatikusan indul.
iptables: v1.8.13 (nf_tables).
nftables: v1.1.7.
KDE Connect: a meglévő szabályokat megőrizzük.
Végleges megoldás: éjszakai internettiltás

Az UFW mellé külön nftables-szabályt telepítünk, amely a rendszerórát figyeli.

Időszak	Internet
06:00–23:00	✅ Engedélyezett
23:00–06:00	🔴 Tiltott
Éjszakai újraindítás	🔴 Tiltott a szabály betöltésétől

A megoldás nem használ percenként futó időzítőt.

1. Telepítés

Nyiss egy terminált, és másold be az alábbi teljes parancsblokkot:

sudo mkdir -p /etc/nftables.d

sudo tee /etc/nftables.d/internet-night.nft > /dev/null <<'EOF'
table inet internet_night {
    chain output {
        type filter hook output priority -10; policy accept;

        oifname "lo" accept

        meta hour >= "23:00" drop
        meta hour < "06:00" drop
    }
}
EOF

sudo nft -c -f /etc/nftables.d/internet-night.nft || exit 1

sudo tee /etc/systemd/system/internet-night.service > /dev/null <<'EOF'
[Unit]
Description=Night internet restriction
DefaultDependencies=no
After=local-fs.target
Before=network-pre.target NetworkManager.service
Wants=network-pre.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStartPre=-/usr/bin/nft delete table inet internet_night
ExecStart=/usr/bin/nft -f /etc/nftables.d/internet-night.nft
ExecStop=/usr/bin/nft delete table inet internet_night

[Install]
WantedBy=sysinit.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now internet-night.service


Ez külön táblát hoz létre, nem törli az UFW szabályait.

Fontos: az időalapú szűrés a kimenő IP-forgalmat tiltja, beleértve a helyi hálózatot is. A KDE Connect UFW-szabályai megmaradnak, de éjszaka a KDE Connect kommunikációja is korlátozott lesz.

2. Ellenőrzés

Futtasd:

sudo systemctl status internet-night.service


A kívánt eredmény:

Active: active (exited)


Ezután:

sudo nft list table inet internet_night


Itt látnod kell a két időalapú drop szabályt.

3. Korábbi időzítés kikapcsolása

Ha a korábban javasolt NetworkManager-időzítést már telepítetted:

sudo systemctl disable --now internet-schedule.timer internet-schedule.service
sudo nmcli networking on


Így az internetkapcsolatot már nem a NetworkManager kapcsolgatja.

4. Visszaállítás

Ha később meg szeretnéd szüntetni az éjszakai tiltást:

sudo systemctl disable --now internet-night.service


Ez eltávolítja az éjszakai tiltás aktív szabályait, az UFW beállításait viszont érintetlenül hagyja.

Egy fontos biztonsági megjegyzés

Ez a megoldás a tűzfalszabály betöltésétől kezdve érvényesíti a tiltást. Nem garantálja, hogy a rendszerindítás legelső pillanataiban sem juthat ki hálózati csomag.

A rendszerórának is helyesnek kell lennie.

A következő lépés: a telepítés után futtasd:

sudo systemctl status internet-night.service


Ha bemásolod az eredményt, ellenőrizhetjük, hogy a szolgáltatás megfelelően elindult-e.
