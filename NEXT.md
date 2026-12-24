# NEXT (Stand 2026-12-05)

## Do this now
Echo entstummen (Mikrofontaste, in HA steht `mute` auf an) und mit echter Stimme testen: "Alexa, was steht heute an".

## Next steps
- [x] Satellit installiert (`scripts/setup.sh donut`, PREBUILT=1), in HA per ESPHome hinzugefuegt
- [x] Deutsche Assist-Pipeline "Alexa kurz" (STT jarvis-stt, TTS Piper `de_DE-thorsten-medium`), Wake-Word "Alexa"; per API getestet (2026-12-24)
- [x] Jarvis als zweites Wake-Word "Echo" (jarvis-voice/docs/ECHO.md)
- [ ] [physical] Test mit echtem Mikrofon

## Open questions
- Gibt es fuer den Commit des Forks einen fertigen CI-Build (PREBUILT=1)? Sonst NDK noetig, Jarvis hat nur 1,4 GB frei.

## Log
- 2026-12-04: USB-Pads geloetet/angeschlossen, Unlock und boot-root von Hand nach XDA-Thread, Fire OS 6574.1 in beiden Slots, Root bestaetigt.
- 2026-12-05: Release-Build installiert, WLAN, Home Assistant verbunden (Satellit idle).
