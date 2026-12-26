---
title: Datenschutzerklärung für SANmount
---

# Datenschutzerklärung für SANmount

[English version](privacy.md) · Stand: 26. Dezember 2026

**Kurz gesagt:** SANmount sammelt keine Daten über dich. Es gibt kein Konto, keine Werbung, keine Nutzungsauswertung und kein Tracking. SANmount verbindet sich nur mit den Speicherservern, die du selbst einträgst.

## Was SANmount auf deinem Mac speichert

| Was | Wo |
|---|---|
| Deine Liste der Volumes: Name, Typ, Serveradresse, Port, Name des Volumes, Benutzernamen für die Anmeldung, Optionen | `~/Library/Containers/com.nvme-macos.NVMeoFInstaller/Data/Library/Application Support/SANmount/volumes.json` |
| Geheimnisse für die Anmeldung (CHAP) | Im Schlüsselbund von macOS, nie in der Einstellungsdatei |
| Die iSCSI- und NVMe-Namen dieses Macs und die Version des installierten Treibers | In den Einstellungen von SANmount auf diesem Mac |
| Übungslaufwerke, falls du eines anlegst, samt den Dateien darauf | `~/Library/Containers/com.nvme-macos.NVMeoFInstaller/Data/Library/Application Support/SANmount/Practice` |

Nichts davon wird an den Entwickler gesendet.

## Was SANmount an deinen Speicherserver sendet

Wenn du nach Volumes suchst oder dich verbindest, sendet SANmount an den eingetragenen Server:

- **Den iSCSI- oder NVMe-Namen dieses Macs.** Server entscheiden danach, wer Zugriff bekommt. Der von SANmount erzeugte iSCSI-Name enthält bis zu 16 Buchstaben und Ziffern deines Computernamens und einen zufälligen Teil. Der NVMe-Name ist zufällig. Beide kannst du in den Einstellungen von SANmount ändern.
- **Angaben zur Anmeldung,** falls du sie eingeschaltet hast. Das Geheimnis selbst wird nicht übertragen, nur eine daraus berechnete Antwort.
- **Den Inhalt des Volumes,** den du oder deine Apps lesen und schreiben.

Meldet der Server für ein Volume eine andere Adresse, verbindet sich SANmount mit dieser Adresse.

Was der Server aufzeichnet, bestimmt dessen Betreiber.

**Nicht verschlüsselt:** iSCSI und NVMe over TCP, wie SANmount sie verwendet, verschlüsseln die Verbindung nicht. Nutze SANmount in einem Netzwerk, dem du vertraust, oder über ein VPN.

## Übungslaufwerke

Ein Übungslaufwerk stellt SANmount selbst bereit. Es ist nur von demselben Mac aus erreichbar, seine Daten verlassen deinen Mac nicht.

## Berechtigungen

- **Treiber:** Damit zeigt macOS Netzwerk-Volumes wie gewöhnliche Festplatten an. Du erlaubst ihn einmalig in den Systemeinstellungen.
- **Lokales Netzwerk:** Damit erreicht SANmount die Speicherserver in deinem Netzwerk.

## Protokollmeldungen

SANmount und der Treiber schreiben technische Meldungen, zum Beispiel zur Installation des Treibers, in das Systemprotokoll von macOS auf deinem Mac. SANmount sendet sie an niemanden.

## Apple und GitHub

Lädst du SANmount aus dem App Store, verarbeitet Apple den Download nach der [Datenschutzrichtlinie von Apple](https://www.apple.com/de/legal/privacy/). Hast du in macOS zugestimmt, Absturz- und Nutzungsdaten mit App-Entwicklern zu teilen, kann Apple solche Berichte weitergeben.

Diese Seite liegt bei GitHub. GitHub verarbeitet Daten über Besuche nach den eigenen [Datenschutzhinweisen](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Daten löschen

- **Ein Volume in SANmount entfernen:** löscht seine Einstellungen und Geheimnisse, bei einem Übungslaufwerk auch dessen Dateien. Daten auf einem Server bleiben unberührt.
- **Alles entfernen:** in SANmount alle Volumes entfernen, in den Einstellungen den Treiber entfernen, SANmount beenden, dann die App und den Ordner `~/Library/Containers/com.nvme-macos.NVMeoFInstaller` löschen.

## Änderungen und Fragen

Ändert sich der Umgang mit Daten in SANmount, wird auch diese Seite angepasst. Frühere Fassungen bleiben im Verlauf des Repositorys sichtbar.

Fragen: [Issue auf GitHub öffnen](https://github.com/ingolfteetz/SANmount/issues). Issues sind öffentlich, bitte keine Geheimnisse oder persönlichen Daten hineinschreiben.
