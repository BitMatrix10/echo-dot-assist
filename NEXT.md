# NEXT (Stand 2026-12-04)

## Do this now
Echo-Satellit installieren: Echo ohne Taste ans Netzteil, USB an Jarvis, dann Claude: "echo weitermachen".

## Next steps
- [ ] [physical] Echo (Strom, USB an Jarvis) anstecken; `adb shell id -u` muss 0 sein
- [ ] Auf Jarvis: Repo-Stand pruefen, `export PREBUILT=1`, `scripts/probe.sh`
- [ ] Installation (`scripts/setup.sh donut`, Anleitung `devices/donut/README.md` ab Schritt 2)
- [ ] Erst danach WLAN / Home Assistant einrichten

## Open questions
- Gibt es fuer den Commit des Forks einen fertigen CI-Build (PREBUILT=1)? Sonst NDK noetig, Jarvis hat nur 1,4 GB frei.

## Log
- 2026-12-04: USB-Pads geloetet/angeschlossen, Unlock und boot-root von Hand nach XDA-Thread, Fire OS 6574.1 in beiden Slots, Root bestaetigt.
