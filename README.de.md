# NextData

[English](README.md) · [Deutsch](README.de.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md)

> Dieses private Repository wurde anhand der Framework-Spezifikation eingerichtet. Implementierung, Veröffentlichung und Betriebsreife erfordern eine gesonderte Prüfung. Originalmaterial und Historie bleiben im Framework erhalten.
>
> [Quellspezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextData/README.de.md) · [Planung und Analyse](https://github.com/human-centered-computing/nextroadmap/tree/main/NextData)

> **Lokalisierungsstandard:** Englisch ist die maßgebliche Standard- und Ausweichsprache; Deutsch, Türkisch und Arabisch sind obligatorische auswählbare Übersetzungen. Bestehende zusätzliche Sprachen können beibehalten werden. Siehe [HCC-Richtlinie](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design).

## Repository und Modulabhängigkeiten

- **Eigenständiges Produkt-Repository:** [NextData](https://github.com/human-centered-computing/nextdata)
- [Framework-Repository-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.de.md)

**Verbundene Module und Repositories (Entwurfsreferenzen, kein Nachweis laufender Integrationen):**

- [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextIntegration/README.de.md)
- [NextRole](https://github.com/human-centered-computing/nextrole) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.de.md)
- [NextAudit](https://github.com/human-centered-computing/nextaudit) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextAudit/README.de.md)

## Zweck

NextData ist der NextLife-Anwendungsarbeitsbereich für Datenzugriff, strukturierte Datenintegration, Metadaten und Daten-Governance.

## Entwurfs- und Abnahmekriterien (vorgeschlagen)

Definieren Sie Datenverantwortung, Schemata, Qualitätskontrollen, Herkunft und berechtigungsbewussten Austausch. Sensible Daten sind zu minimieren und die Aufbewahrung zu dokumentieren.

## Architektur

Anwendungsspezifische Konfiguration, Schnittstellen und Integrationen gehören hierher. Gemeinsame Open-Source-Core-Komponenten bleiben unabhängig versioniert und werden über den zentralen [Core-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md) referenziert, statt in dieses Modul kopiert zu werden.

## Bestehende Arbeiten

Das persönliche NextLife-Repository enthält einen [bestehenden NextData-Anwendungsarbeitsbereich](https://github.com/muratdelen/NextLife/tree/main/apps/NextData). Er dient als Referenz für spätere Bewertung und Migration; **sein Quellcode und seine Konfiguration wurden noch nicht hierher kopiert**. Prüfen Sie Abhängigkeiten, Lizenzen, Datenschutz und Geheimnisse vor jeder Migration.

**Status:** Nur Dokumentationsgerüst; dieses Repository enthält noch keine migrierte Anwendungsimplementierung.
