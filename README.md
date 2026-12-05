[![IPS-Version](https://img.shields.io/badge/Symcon_Version-6.0+-red.svg)](https://www.symcon.de/service/dokumentation/entwicklerbereich/sdk-tools/sdk-php/)
![Code](https://img.shields.io/badge/Code-PHP-blue.svg)
[![License](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-green.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## Dokumentation

**Inhaltsverzeichnis**

1. [Funktionsumfang](#1-funktionsumfang)
2. [Voraussetzungen](#2-voraussetzungen)
3. [Installation](#3-installation)
4. [Funktionsreferenz](#4-funktionsreferenz)
5. [Konfiguration](#5-konfiguration)
6. [Anhang](#6-anhang)
7. [Versions-Historie](#7-versions-historie)

## 1. Funktionsumfang

Anbindung and das Uconnect-Portal von _Fiat Chrysler Automobiles_ (FCA) zum Auslesen von Daten der Fiat-Modelle. 
Das Modul beschränkt sich auf das Auslesen der Daten, Kommandos zur Steuerung werden nicht unterstützt; bisher nur mit einem Fiat 500E getestet

## 2. Voraussetzungen

- IP-Symcon ab Version 6.0<br>
- Fiat-Modell mit eingerichtetem Zugang zum Uconnect-Portal

## 3. Installation

### a. Installation des Moduls

Im [Module Store](https://www.symcon.de/service/dokumentation/komponenten/verwaltungskonsole/module-store/) ist das Modul unter dem Suchbegriff *FiatUconnect* zu finden.<br>
Alternativ kann das Modul über [Module Control](https://www.symcon.de/service/dokumentation/modulreferenz/module-control/) unter Angabe der URL `https://github.com/demel42/FiatUconnect.git` installiert werden.

### b. Einrichtung in IPS

In IP-Symcon die Funktion _Instanz hinzufügen_ auswählen und als Hersteller _Fiat_ angeben.
Benutzerkennung und Passwort des Uconnect-Portal sowie die Fahrgestellnummer angeben.

## 4. Funktionsreferenz

`Fiat_OverwriteUpdateInterval(integer $InstanceID, ?int $Minutes)`<br>
ändert das Aktualisierungsintervall; eine Angabe von **null** setzt auf den in der Konfiguration vorgegebenen Wert zurück.
Das geänderte Intervall bleibt auch über das Speichern der Konfiguration und einen Neustart von IP-Symcon erhalten.
Es gibt hierzu auch zwei Aktionen (Setzen und Zurücksetzen).

`Fiat_DeepRefresh(integer $InstanceID)`<br>
manuelle Auslösung des sogenannten "Deep Refresh" (erzwungene Aktualisierung der Daten des EV-Systems).

## 5. Konfiguration

### Fiat uconnect

#### Properties

| Eigenschaft               | Typ      | Standardwert | Beschreibung |
| :------------------------ | :------  | :----------- | :----------- |
| Instanz deaktivieren      | boolean  | false        | Instanz temporär deaktivieren |
|                           |          |              | |
| Benutzer                  | string   |              | Benutzerkennung (EMail) des Uconnect-Portals |
| Passwort                  | string   |              | Passwort des Uconnect-Portals |
|                           |          |              | |
| PIN                       | string   |              | 4-stellige PIN (nur für _Deep refresh_ erforderlich) |
| VIN                       | string   |              | Fahrgestellnummer |
|                           |          |              | |
| Aktualisierungsintervall  | integer  | 5            | Intervall in Minuten |
|                           |          |              | |
| Daten von API-Aufrufen sammeln | boolean | true    | Statistik der API-Aufrufe als Medienobjekt |

#### Aktionen

| Bezeichnung                | Beschreibung |
| :------------------------- | :----------- |
| Aktualisiere Status        | Daten abrufen |
| Deep refresh               | Aktualisierung der Daten des EV-Systems erzwingen (erfordert die PIN) |
| Experten-Bereich           | Variablenprofile neu installieren, Token löschen (Login erzwingen), API-Statistik |
| Information                | u. a. _Geheimnisse im Debug anzeigen_: Zugangsdaten, Token und Cookies erscheinen im Debug normalerweise maskiert (`***`), von den Cookies nur die Namen; hiermit für eine wählbare Dauer im Klartext |

### Variablenprofile

Es werden folgende Variablenprofile angelegt:
* Integer<br>
Fiat.Mileage,
Fiat.PlugInStatus,

* Float<br>
Fiat.Altitude,
Fiat.BatteryCapacity,
Fiat.Location,
Fiat.StateOfCharge,
Fiat.Voltage,

* String<br>
Fiat.ChargingStatus,

Wichtiger Hinweis: das Profil _Fiat.ChargingStatus_ ist nicht vollständig und muss gemäß ergänzt werden. Bitte über zusätzliche Einträge den Autor informieren, damit es nachgepflegt werden kann.

## 6. Anhang

### GUIDs
- Modul: `{88C1B197-2E69-D887-D794-AA6B0037F2E3}`
- Instanzen:
  - FiatUconnect: `{A0D064E8-44E3-206A-9B5E-87F12B666EA7}`
- Nachrichten:

### Quellen
- [ioBroker.Fiat](https://github.com/TA2k/ioBroker.fiat.git)
- [FiatChamp](https://github.com/wubbl0rz/FiatChamp.git)

## 7. Versions-Historie

Siehe [CHANGELOG.md](CHANGELOG.md).
