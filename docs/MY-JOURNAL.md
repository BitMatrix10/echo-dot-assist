# Mein Journal

Chronologisch, was wir gemacht und gelernt haben. Neueste unten.

## 2026-11-26
- Fork `BitMatrix10/echo-dot-assist` war schon da und im Workspace Sync; auf upstream-Stand gebracht (42 Commits), Remote `upstream` angelegt.
- `AGENTS.md`, `docs/MY-ECHOS.md`, `private/` (git-ignoriert) angelegt.
- Zwei Echo Dot 3 (D9N29T) zu Hause, weitere bestellt. Noch nichts angefasst.
- Zustand der 2 Echos: Vorgeschichte unbekannt (koennten schon Updates gezogen haben). USB-Zugang: Pogo-Jig drucken (kein Loeten).
- Issue #112 gelesen (offen, 2026-11-09): Unlock endet bei einigen Dots mit gesperrtem fastboot; Upstream vermutet kaputten eMMC. Kein Vorab-Test bekannt. Folge: erst mit dem unwichtigsten Echo anfangen, nie online gehen lassen.
- Entsperrt wird laut Upstream nur von Hand nach dem XDA-Thread von R0rt1z2 (kamakiri-donut), nicht per Skript.
- Entscheidung: WSL ist keine Alternative (USB-Durchreichung unsicher). Unlock/Build laufen auf Jarvis (Linux-Server); Echo per USB dort anschliessen. Offen: Ist Jarvis physisch erreichbar, hat er freie USB-A-Ports, git/adb/udev/NDK-Platz?
- Jarvis: Workspace-Sync hat Repos geklont, Platte (nur 57,6 GB NVMe) lief voll. Aufgeraeumt: apt-Cache, alte Snap-Revisionen, pip/uv-Cache, upgrade-backups (Hermes-Backup vom 2.10.; aktuelles liegt auf Unraid), frischer Klon bmw-ecode-quiz. Frei: 1,3 GB -> 9,8 GB. Journal blieb gross (vacuum gab 0 B frei).
- Lehre: Auf Jarvis vor dem Sync Platz pruefen; echo-dot-assist braucht dort ca. 5-8 GB (NDK, Firmware, Build). Offen: git-lfs auf Jarvis installieren (LFS MISSING).
- Dateien kamakiri-donut-v1.1.0.zip und boot-root.zip (Hash passt zu #112) auf Jarvis in ~/echo-dot-assist/firmware/donut/ (git-ignoriert). Jarvis vorbereitet: adb, fastboot, git-lfs, udev (plugdev).

## 2026-12-04
- Verkabelung: schwarz TM3, weiss TM4 (D-), gruen TM5 (D+), rot offen. Vertauscht meldet der PC "low-speed / unable to enumerate"; richtig: 0e8d:2000 MT65xx Preloader.
- Dell sah ohne Netzteil nichts (USB liefert keinen Strom). Test und Unlock liefen auf Jarvis.
- Unlock von Hand nach XDA-Thread: `sudo ./bootrom-step.sh` (Action-Taste beim Netzteil-Einstecken, "short"-Meldung: nichts angebracht, Enter), `sudo ./fastboot-step.sh`, TWRP 3.7.0.
- Firmware 6574.1 (sha256 passt zur README) zweimal geflasht: Slot B, dann A. Nicht von Hand den Slot wechseln.
- boot-root von Hand nach Thread: `adb shell id -u` = 0, donut_puffin. Noch kein WLAN, noch kein hassmic.

## 2026-12-05
- Setup mit `PREBUILT=1 scripts/setup.sh donut` auf dem Linux-Host durchgelaufen (rooted: Unlock/Flash uebersprungen), kein NDK noetig.
- In Home Assistant als ESPHome-Geraet entdeckt und hinzugefuegt. Offen: STT/TTS, Wake-Word.
