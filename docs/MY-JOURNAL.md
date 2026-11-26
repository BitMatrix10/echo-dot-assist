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
