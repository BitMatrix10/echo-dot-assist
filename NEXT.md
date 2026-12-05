# NEXT (Stand 2026-12-05)

## Do this now
Sprachpipeline in Home Assistant: STT und TTS fehlen (Pipeline "Home Assistant" ist nur Englisch, ohne beides).

## Next steps
- [x] Satellit installiert (`scripts/setup.sh donut`, PREBUILT=1), in HA per ESPHome hinzugefuegt
- [ ] STT/TTS waehlen, deutsche Assist-Pipeline anlegen, Wake-Word "Alexa" am Geraet setzen, testen
- [ ] Danach optional Jarvis (jarvis-voice/docs/ECHO.md, Installationstag ab Schritt 4)

## Open questions
- Gibt es fuer den Commit des Forks einen fertigen CI-Build (PREBUILT=1)? Sonst NDK noetig, Jarvis hat nur 1,4 GB frei.

## Log
- 2026-12-04: USB-Pads geloetet/angeschlossen, Unlock und boot-root von Hand nach XDA-Thread, Fire OS 6574.1 in beiden Slots, Root bestaetigt.
- 2026-12-05: Release-Build installiert, WLAN, Home Assistant verbunden (Satellit idle).
