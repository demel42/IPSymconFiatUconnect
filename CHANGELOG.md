# Versions-Historie

- 1.11 @ 07.12.2026 12:42
  - Fix: bei IPS-Neustart wird der Aktualisierungs-Timer für deaktivierte Instanzen nicht mehr gesetzt
  - Fix: ein per Aktion überschriebenes Aktualisierungsintervall bleibt über einen IPS-Neustart und das Speichern der Konfiguration erhalten
  - Fix: Fehler bei fehlgeschlagener Anmeldung bzw. fehlerhafter PIN-Authentifizierung
  - Fix: „Token löschen“ meldet sich bei deaktivierter Instanz nicht mehr an
  - Neu: Zugangsdaten, Token und Cookies werden im Debug maskiert; Schalter „Geheimnisse im Debug anzeigen“ unter „Information“
  - Änderung: Versions-Historie aus dem README in CHANGELOG.md verschoben
  - README ergänzt (PIN, Aktionen, Experten-Bereich)
  - Fix: Schreibfehler in der Übersetzung der Aktion "Aktualisierungs-Intervall auf Standardwert zurücksetzen"
  - interne Änderungen
    - GitHub-Action (Style-Check) entfernt
    - Code-Bereinigung
  - update submodule CommonStubs
    - Neu: MaskSecrets() zum Ausblenden von Geheimnissen im Debug
    - Neu: GetOAuthState(), CheckOAuthState(), ClearOAuthState()
    - Fix: UnregisterHook(); Tippfehler im Funktionsnamen UnregisterOAuth()
    - GitHub-Action und Submodul .style entfernt

- 1.10 @ 09.05.2026 11:36
  - Fix: Änderung von deprecated php code
  - update submodule CommonStubs

- 1.9 @ 27.03.2026 09:23
  - Fix: Anpassung für IPS 9
  - interne Änderung
  - update submodule CommonStubs

- 1.8 @ 02.01.2025 14:28
  - Fix: Schreibfehler korrigiert
  - Fix: Link zur Dokumentation korrigiert
  - update submodule CommonStubs

- 1.7 @ 21.09.2024 15:37
  - Änderung: manuelle Auslösung des sogenannten "Deep Refresh" (erzwungene Aktualisierung der Daten des EV-Systems)
  - update submodule CommonStubs

- 1.6 @ 29.01.2024 10:21
  - Änderung: Medien-Objekte haben zur eindeutigen Identifizierung jetzt ebenfalls ein Ident
  - Neu: Schalter, um Daten zu API-Aufrufen zu sammeln
    Die API-Aufruf-Daten stehen nun in einem Medienobjekt zur Verfügung
  - update submodule CommonStubs

- 1.5 @ 08.12.2023 13:49
  - Fix: API-Calls entfernt, die nicht ausgewertet wurden und Fehler verursacht haben
  - Fix: automatisches Rücksetzen des Instanz-Status bei geglückten API-Call

- 1.4 @ 05.07.2023 11:56
  - Vorbereitung auf IPS 7 / PHP 8.2
  - update submodule CommonStubs
    - Absicherung bei Zugriff auf Objekte und Inhalte

- 1.3 @ 20.01.2023 17:08
  - Fix: Zeitstempel sind in der API in Millisekunden

- 1.2 @ 18.01.2023 14:02
  - Neu: automatisches Relogin, wenn HTTP-Error 403(unauthorized)

- 1.1 @ 16.12.2022 09:43
  - Neu: Führen einer Statistik der API-Calls im IO-Modul, Anzeige als Popup im Experten-Bereich
  - update submodule CommonStubs

- 1.0 @ 01.11.2022 09:28
  - Initiale Version
