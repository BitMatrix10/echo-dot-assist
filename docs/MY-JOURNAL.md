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
